# Лабораторная работа 06 — Docker Compose: многоконтейнерные приложения, сети и данные

## Структура проекта

```
docker-lab-06/
├── compose.yaml          # db (PostgreSQL), adminer, redis (вариант В)
├── .env.example          # имена переменных с демо-значениями (в Git)
├── .env                  # локальные значения (НЕ в Git)
├── .gitignore            # .env
├── README.md
├── backups/
├── incident/             # compose-файлы для задания 5
│   ├── compose.dns-broken.yaml
│   └── compose.dns-fixed.yaml
└── evidence/             # фактический вывод команд и отчёты
```

Окружение: Docker Engine 29.8.1, Docker Compose v5.5.1 (Docker Desktop, Windows).

Запуск:

```bash
docker compose config
docker compose up -d
docker compose ps
```

Adminer: `http://localhost:<ADMINER_PORT>` (сейчас 8085), System `PostgreSQL`, Server `db`, Username `app_user`, Password из `.env`, Database `app_db`.

## Практический разбор (шаги 1–6)

| Шаг | Результат | Evidence |
|---|---|---|
| `.env`, `.env.example`, `.gitignore`, `compose.yaml` | созданы | — |
| `docker compose config` / `up -d` / `ps` | db `healthy`, adminer `running`, у db только `5432/tcp` без публикации | `compose-config.txt`, `compose-ps.txt`, `logs.txt` |
| `curl -I http://localhost:8080` | `HTTP/1.1 200 OK` | `adminer-curl.txt` |
| network и DNS | `getent hosts db` → `172.19.0.2 db`, `pg_isready` → accepting connections | `network-dns-raw.txt` |
| persistent data | строка в `notes` сохранилась после `down`/`up` | `persistence.txt` |

Шаг 7 (`docker compose down -v`) **не выполнялся**: по заданию — только после проверки преподавателем.

## Задание 1. Service discovery

См. `evidence/network-dns.md`.

## Задание 2. Persistent database data

```sql
CREATE TABLE students (id SERIAL PRIMARY KEY, name TEXT NOT NULL, group_code TEXT NOT NULL);
INSERT INTO students(name, group_code) VALUES
  ('Иванов Иван','ИВТ-21'), ('Петрова Анна','ИВТ-21'), ('Сидоров Пётр','ИВТ-22');
```

Затем `docker compose down` (без `-v`) → `docker volume ls` (volume `database-lab_db-data` остался) → `docker compose up -d`.

Результат после пересоздания containers (`evidence/persistence.txt`):

```
 id |     name     | group_code
----+--------------+------------
  1 | Иванов Иван  | ИВТ-21
  2 | Петрова Анна | ИВТ-21
  3 | Сидоров Пётр | ИВТ-22
(3 rows)
```

**Роль named volume.** PostgreSQL хранит файлы базы в `/var/lib/postgresql/data`. Этот каталог смонтирован из named volume `db-data` (полное имя `database-lab_db-data`), которым управляет Docker отдельно от жизненного цикла container. `docker compose down` удаляет containers и network, но не volumes, поэтому новый container `db` подключает тот же volume и видит прежние данные. Удаляет volume только `docker compose down -v` или `docker volume rm`.

## Задание 3. Configuration variables

В `.env` изменено `ADMINER_PORT=8080` → `ADMINER_PORT=8085`, `compose.yaml` не менялся (там `"127.0.0.1:${ADMINER_PORT}:8080"`).

Результат (`evidence/env-port.txt`):

```
$ docker compose config | grep -A6 ports
        host_ip: 127.0.0.1
        target: 8080
        published: "8085"

$ docker compose ps
database-lab-adminer-1   127.0.0.1:8085->8080/tcp

$ curl -I http://localhost:8085   → HTTP/1.1 200 OK
$ curl -I http://localhost:8080   → exit code 7 (порт больше не используется)

$ git status --short              → .env.example, .gitignore, compose.yaml ... (.env отсутствует)
$ git check-ignore -v .env        → .gitignore:1:.env  .env
```

`.env` не попадает в Git, `.env.example` сохранён в project.

## Задание 4. Вариант В — Redis с named volume и healthcheck

**План:**
1. Добавить service `redis` (`redis:7.4.1-alpine`, конкретный tag) с `--appendonly yes`, чтобы данные писались на диск.
2. Подключить named volume `redis-data` к `/data`.
3. Добавить healthcheck `redis-cli ping`.
4. Не добавлять блок `ports`.

**Критерий проверки:**
- `docker compose ps` показывает redis `healthy` и `6379/tcp` без публикации;
- ключ, записанный в Redis, читается после `docker compose down` / `up`;
- с Docker host `localhost:6379` недоступен, а из другого container имя `redis` разрешается.

Фрагмент `compose.yaml`:

```yaml
  redis:
    image: redis:7.4.1-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

volumes:
  db-data:
  redis-data:
```

**Результат** (`evidence/variant-v-redis.txt`):

```
database-lab-redis-1   redis:7.4.1-alpine   Up 5 seconds (healthy)   6379/tcp
local     database-lab_redis-data

SET lab06 "redis persists" → OK
(down / up)
GET lab06 → redis persists

adminer: getent hosts redis → 172.19.0.2 redis
host: curl telnet://localhost:6379 → Failed to connect, exit code 7
```

Все критерии выполнены, topology описана только в `compose.yaml`, ручной `docker run` не использовался.

## Задание 5. Инцидент «DNS name не разрешается»

См. `evidence/incident.md`.

## Вопросы для осмысления

**1. Почему Compose project удобнее набора `docker run`?**
Вся topology (services, images с tags, networks, volumes, ports, переменные, healthcheck, порядок запуска) описана декларативно в одном файле, который хранится в Git. Project поднимается и удаляется одной командой, Compose сам создаёт network и DNS-имена, следит за `depends_on`. Набор `docker run` легко выполнить в неправильном порядке или с другими параметрами, его сложно воспроизвести на другой машине.

**2. Почему `db`, а не IP?**
IP выдаётся при каждом создании container и меняется — в работе после пересоздания адрес `172.19.0.2` перешёл от PostgreSQL к Redis. Имя service стабильно и разрешается встроенным DNS Docker в актуальный IP.

**3. Разница между named volume и bind mount?**
Named volume создаётся и управляется Docker (расположение выбирает Docker), переживает удаление container, подходит для данных database. Bind mount подключает конкретный каталог host OS, которым управляет пользователь; изменения сразу видны на host — удобно для исходников, конфигов, бэкапов (`./backups`), но зависит от путей и прав host.

**4. Почему database обычно не публикует port на host?**
Опубликованный port расширяет поверхность атаки: к базе можно подключиться снаружи container network и перебирать пароли. Приложениям, работающим в той же Compose network, публикация не нужна — они ходят по `db:5432`. Принцип минимальных привилегий: наружу открывается только то, что нужно пользователю (здесь Adminer, и только на `127.0.0.1`).

**5. `docker compose down` vs `docker compose down -v`?**
`down` останавливает и удаляет containers и network project, named volumes сохраняются — данные останутся. `down -v` дополнительно удаляет named volumes (`db-data`, `redis-data`) — данные базы будут потеряны безвозвратно.

**6. Почему `.env.example` можно хранить в Git, а `.env` — нет?**
`.env.example` содержит только имена переменных и демонстрационные значения — это документация, какие параметры нужны project. `.env` содержит реальные локальные пароли и настройки конкретной машины; попав в Git, они останутся в истории навсегда и станут доступны всем, у кого есть доступ к репозиторию.
