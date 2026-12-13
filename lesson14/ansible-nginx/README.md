# Занятие 14 — Nginx через Ansible

Екатерина Афанасьева, 24КНТ-7

На ВМ Docker публикует приложение на `127.0.0.1:80`. Хостовый Nginx слушает порт 80 на сетевом адресе ВМ и проксирует запросы к приложению. В cloud.ru публичный IP направляет трафик на этот сетевой адрес. При необходимости его можно явно задать переменной `nginx_listen_ip`.

## Подготовка ВМ

Используйте копию `lesson11/solution` с отдельным префиксом ресурсов. Замените в ней `cloud-init.yaml.tftpl` файлом из папки `lesson14`. В карте `templatefile` в `main.tf` добавьте публичный SSH-ключ для пользователя `student`:

```hcl
ssh_key = trimspace(file(pathexpand(var.ssh_public_key_path)))
```

Для уже созданной ВМ cloud-init применит этот шаблон после её пересоздания. По окончании работы удалите ресурсы из той же папки Terraform, где выполняли `apply`.

## Запуск Ansible

Скопируйте `inventory.ini` в `inventory.local.ini` и укажите публичный IP ВМ вместо учебного адреса. Запускайте команды из этой папки.

```bash
ansible -i inventory.local.ini web -m ping
ansible-playbook -i inventory.local.ini nginx.yml
ansible-playbook -i inventory.local.ini nginx.yml
```

При повторном запуске без изменений в `PLAY RECAP` ожидается `changed=0`.

## Проверки

Подставьте свой IP в `vm_ip`.

```bash
curl -i "http://$vm_ip/"
curl -i "http://$vm_ip/health"
ssh "student@$vm_ip" 'cd /opt/devops-lab/lesson09 && sudo docker compose logs --tail 10 backend'
```

Первый ответ приходит от приложения. Второй возвращает `200 OK` и тело `OK` из Nginx. В access log Gunicorn после первого запроса видно `student=Ekaterina Afanasyeva`.

Ansible проверяет новый сайт командой `nginx -t` до записи рабочего файла. Затем плейбук проверяет общую конфигурацию Nginx. Если любая проверка завершится ошибкой, handler перезапуска не выполнится.

## Результат локальной проверки

Проверка выполнена через SSH на временном Ubuntu-стенде Docker Desktop с тестовым Docker-бэкендом.

```text
web01 | SUCCESS => {"changed": false, "ping": "pong"}
Повторный запуск: ok=9 changed=0 unreachable=0 failed=0
GET /: {"backend":"docker","path":"/","student":"Ekaterina Afanasyeva"}
GET /health: OK
```

Для проверки защиты указала ошибочный порт в `listen`. Ansible получил `invalid port` от `nginx -t`. PID процесса Nginx сохранился и `/health` продолжил отдавать `OK`.
