# ДЗ к занятию 9 — Nginx, конфигурация и секреты

**ФИО** — Смуров Александр  
**Группа** — 24кнт-7

## 1. Docker secrets

Изменённые части `docker-compose.yml`:

```yaml
services:
  db:
    environment:
      POSTGRES_USER: ${POSTGRES_USER:?set POSTGRES_USER in .env}
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: ${POSTGRES_DB:-appdb}
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Файл с паролем покрывает уже существующая строка в `lesson09/.gitignore`:

```text
secrets/
```

Вывод `docker compose exec db ls -l /run/secrets/`:

```text
total 4
-rw-------    1 root     root            49 Dec 14 10:41 db_password
```

Ответ `/health` подтвердил подключение к PostgreSQL и Redis. Обе проверки вернули `ok`.

**Есть ли пароль в выводе `docker compose config`?** Да, в `backend.environment.DATABASE_URL` после подстановки переменных. У сервиса `db` в конфигурации виден путь к секрету. При проверке значение пароля скрыто.

Образ PostgreSQL умеет читать пароль из файла, заданного в `POSTGRES_PASSWORD_FILE`. Бэкенд читает готовую строку подключения из `DATABASE_URL`. Для передачи секрета файлом нужно, чтобы приложение или его скрипт запуска прочитали секрет и сформировали строку подключения.

## 2. Nginx

Выбран вариант **gzip для JSON**. В блок `server` добавлены директивы:

```nginx
    gzip on;
    gzip_types application/json;
    gzip_vary on;
```

Заголовки ответа на `GET /notes` с двумя значениями `Accept-Encoding`:

```text
Accept-Encoding: identity
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Accept-Encoding

Accept-Encoding: gzip
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Accept-Encoding
Content-Encoding: gzip
```

## 3. Вопросы

**Зачем в `upstream` параметр `resolve` и что будет без него после `--scale`?**

С `resolve` Nginx обновляет адреса реплик через DNS Docker при изменении состава сервиса. Без него Nginx продолжит использовать адреса, полученные при загрузке конфигурации. Новые реплики появятся в пуле после перезагрузки конфигурации, а адреса удалённых реплик до этого могут вызывать ошибки.

**Почему у бэкенда в Compose нет `ports`?**

Nginx обращается к бэкенду по внутренней сети Compose на порту 8000. На хосте опубликован порт Nginx. Каждая реплика использует порт 8000 в собственном контейнере, поэтому их можно масштабировать без конфликта портов на хосте.

**Секрет попал в публичный репозиторий. Каков правильный порядок действий?**

1. Отозвать скомпрометированный секрет или сменить пароль и обновить конфигурацию сервисов.
2. Проверить журналы и обращения к сервису на признаки использования секрета.
3. Удалить секрет из текущих файлов и истории репозитория, согласовав переписывание истории с участниками.
4. Проверить правила `.gitignore` и добавить проверку коммитов на секреты.

После проверки выполнил `docker compose down`. Контейнеры и обе сети учебного проекта удалены.
