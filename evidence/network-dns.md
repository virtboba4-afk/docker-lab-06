# Service discovery и network

Сырой вывод: `evidence/network-dns-raw.txt`, `evidence/ip-after-recreate.txt`.

## Какая network была создана

Compose создал user-defined bridge network `database-lab_default` (имя = `name` project + `_default`):

```
$ docker network ls
c3e2cecff432   database-lab_default        bridge    local

$ docker network inspect database-lab_default
Name=database-lab_default Driver=bridge Subnet=172.19.0.0/16
database-lab-adminer-1 172.19.0.3/16
database-lab-db-1 172.19.0.2/16
```

К ней подключены оба container project: `database-lab-db-1` и `database-lab-adminer-1`.

## Почему Adminer находит PostgreSQL по имени `db`

```
$ docker compose exec adminer getent hosts db
172.19.0.2      db

$ docker compose exec db pg_isready -U app_user -d app_db
/var/run/postgresql:5432 - accepting connections
```

В user-defined network Docker запускает встроенный DNS-сервер (127.0.0.11 внутри каждого container). Compose регистрирует в нём имя каждого service (`db`, `adminer`) как alias container. Поэтому запрос имени `db` из Adminer возвращает текущий IP container PostgreSQL, и в форме Adminer достаточно указать `Server: db`.

## Почему нельзя использовать IP container как постоянную настройку

IP выдаётся из пула network при каждом создании container и не закреплён за service. Это подтвердилось на практике: после добавления Redis и пересоздания project (`docker compose down` / `up`) адреса изменились:

| Container | До | После пересоздания |
|---|---|---|
| db | 172.19.0.2 | 172.19.0.3 |
| adminer | 172.19.0.3 | 172.19.0.4 |
| redis | — | 172.19.0.2 (бывший адрес db!) |

Если бы приложение было настроено на `172.19.0.2`, после пересоздания оно стало бы подключаться к Redis вместо PostgreSQL. DNS-имя `db` при этом осталось корректным.

## Почему PostgreSQL недоступен на `localhost:5432` Docker host

В `compose.yaml` у service `db` нет блока `ports`, поэтому port 5432 только открыт внутри network, но не опубликован на host:

```
$ docker compose ps
database-lab-db-1   postgres:16.6-alpine   ...   5432/tcp          ← нет "127.0.0.1:...->"
database-lab-adminer-1 ...                       127.0.0.1:8080->8080/tcp

$ curl -m 3 http://localhost:5432
curl: (7) Failed to connect to 127.0.0.1:5432 after 2048 ms: Could not connect to server
```

Это соответствует сценарию: database доступна только services внутри Compose network, а наружу (и только на loopback) опубликован один Adminer.
