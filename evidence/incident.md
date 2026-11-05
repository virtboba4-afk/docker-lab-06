# Инцидент: DNS name не разрешается

Сырой вывод: `evidence/incident-raw.txt`.
Файлы: `incident/compose.dns-broken.yaml` (воспроизведение), `incident/compose.dns-fixed.yaml` (исправление).

Для воспроизведения создан отдельный project `dns-incident`, чтобы не ломать основной `database-lab`: service PostgreSQL назван `database`, а client подключается к хосту `db`.

## Симптом

Client не находит `db`:

```
$ docker compose -f incident/compose.dns-broken.yaml logs client
client-1  | db:5432 - no response

$ docker compose -f incident/compose.dns-broken.yaml exec client pg_isready -h db -p 5432 -U app_user -d app_db
db:5432 - no response
exit code: 2
```

При этом сама database healthy.

## Гипотеза

Имя `db` не зарегистрировано в DNS network project: либо service называется иначе, либо client и database находятся в разных networks.

## Команды диагностики и фактический вывод

```
$ docker compose -f incident/compose.dns-broken.yaml exec client getent hosts db
exit code: 2                         ← имя не разрешается

$ docker compose -f incident/compose.dns-broken.yaml config --services
database
client                               ← service с именем db отсутствует

$ docker network inspect dns-incident_default
dns-incident-client-1   172.20.0.3/16
dns-incident-database-1 172.20.0.2/16   ← оба в одной network, т.е. network в порядке

$ docker compose -f incident/compose.dns-broken.yaml exec client getent hosts database
172.20.0.2        database  database    ← DNS работает, но по имени database
```

## Найденная причина

Service PostgreSQL называется `database`, а в строке подключения client указан `db`. Compose DNS регистрирует только имена services (и явные aliases), поэтому `db` не существует. Network membership в порядке.

## Исправление

Service переименован в `db` (и ссылка в `depends_on`) — `incident/compose.dns-fixed.yaml`:

```yaml
services:
  db:
    image: postgres:16.6-alpine
    ...
  client:
    command: ["sh", "-c", "pg_isready -h db -p 5432 -U app_user -d app_db; sleep 3600"]
    depends_on:
      db:
        condition: service_healthy
```

Альтернатива — оставить имя `database` и исправить адрес client, либо добавить `networks.default.aliases: [db]`.

## Проверка после исправления

```
$ docker compose -f incident/compose.dns-fixed.yaml exec client getent hosts db
172.20.0.2        db  db
$ docker compose -f incident/compose.dns-fixed.yaml logs client
client-1  | db:5432 - accepting connections
```

## Как предотвратить повторение

- Хост подключения брать из переменной (`DB_HOST=db` в `.env`), а не зашивать в разные места.
- После изменения `compose.yaml` выполнять `docker compose config --services` и сверять имена с настройками client.
- Добавлять в проверку запуска `getent hosts <service>` / healthcheck client-а.
- Не использовать IP-адреса container — только имена services.
