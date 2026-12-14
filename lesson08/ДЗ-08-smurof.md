# ДЗ к занятию 8 — Docker Compose

**ФИО** — Смуров Александр  
**Группа** — 24кнт-7

## 1. Healthcheck для бэкенда

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
      interval: 5s
      timeout: 3s
      retries: 5
```

Вывод `docker compose ps` через 50 секунд после остановки Redis:

```text
NAME                        IMAGE                     COMMAND                  SERVICE   CREATED              STATUS                        PORTS
lesson08-nok1qs-backend-1   lesson08-nok1qs-backend   "gunicorn --bind 0.0…"   backend   About a minute ago   Up 56 seconds (unhealthy)     127.0.0.1:53261->8000/tcp
lesson08-nok1qs-db-1        postgres:17-alpine        "docker-entrypoint.s…"   db        About a minute ago   Up About a minute (healthy)   5432/tcp
```

Вывод `curl -i http://127.0.0.1:53261/health`:

```text
HTTP/1.1 503 SERVICE UNAVAILABLE
Server: gunicorn
Date: Mon, 14 Dec 2026 10:36:39 GMT
Connection: close
Content-Type: application/json
Content-Length: 89

{"served_by":"bf7cce8fb738","status":{"postgres":"ok","redis":"error: ConnectionError"}}
```

При остановке Redis эндпоинт `/health` возвращает HTTP 503. Вызов `urllib.request.urlopen` завершается ошибкой, поэтому после пяти последовательных неудачных проверок Docker присваивает контейнеру статус `unhealthy`.

## 2. Тома

**Заметки после `down` и `up -d`** — сохранились все три. В ответе `GET /notes` вернулись «Заметка 3», «Заметка 2» и «Заметка 1».

**Заметки после `down -v` и `up -d`** — список пуст:

```json
{"notes":[],"served_by":"56d97ce8ff0c"}
```

Команда `down` оставляет именованный том `pgdata` с файлами PostgreSQL. Команда `down -v` удаляет том, и при следующем запуске PostgreSQL инициализирует новую базу.

## 3. IP-адреса копий

Внутренние IP контейнеров при `--scale backend=3`:

```text
lesson08-nok1qs-backend-3 172.24.0.5/16
lesson08-nok1qs-db-1 172.24.0.3/16
lesson08-nok1qs-backend-1 172.24.0.4/16
lesson08-nok1qs-backend-2 172.24.0.6/16
lesson08-nok1qs-cache-1 172.24.0.2/16
```

Вывод `socket.gethostbyname_ex('backend')`:

```text
('backend', [], ['172.24.0.5', '172.24.0.4', '172.24.0.6'])
```

Во внутренней сети Docker имя сервиса `backend` связано с тремя контейнерами. У каждого собственный IP, поэтому DNS может вернуть несколько адресов для одного имени.

## 4. Вопросы

**Почему внутри контейнера бэкенда нельзя подключиться к базе по `localhost`?**

`localhost` внутри бэкенда ведёт к самому контейнеру бэкенда. Для подключения к PostgreSQL в другом контейнере используется DNS-имя сервиса `db` и порт `5432`.

**Чем `depends_on: [db]` отличается от `condition: service_healthy`?**

Короткая форма задаёт порядок запуска. С `condition: service_healthy` Compose перед запуском бэкенда ждёт, пока проверка здоровья базы завершится успешно.

**Почему нельзя просто сделать `--scale db=3`?**

В этой конфигурации все копии PostgreSQL получили бы один том `pgdata`. Несколько независимых серверов PostgreSQL не могут одновременно использовать один каталог данных. Для нескольких экземпляров нужны отдельные тома и настроенная репликация.
