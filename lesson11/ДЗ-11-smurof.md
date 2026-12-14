# ДЗ к занятию 11 — Своё приложение в облаке

**ФИО** — Смуров Александр

**Группа** — 24кнт-7

**Префикс для ДЗ** — `smurof-hw`

## 1. Версия приложения

`variables.tf`

```hcl
variable "app_version" {
  description = "Версия приложения в переменной APP_VERSION"
  type        = string
  default     = "lesson-11"
}
```

`main.tf`

```hcl
  user_data = templatefile("${path.module}/cloud-init.yaml.tftpl", {
    name          = local.name
    repo_url      = var.repo_url
    registry      = var.registry
    db_password   = var.db_password
    backend_count = var.backend_count
    app_version   = var.app_version
  })
```

`cloud-init.yaml.tftpl`

```yaml
      APP_VERSION=${app_version}
```

Итог `terraform plan` с провайдером Cloud.ru:

```text
Plan: 7 to add, 0 to change, 0 to destroy.
```

## 2. Проверка SSH

```hcl
  validation {
    condition     = can(cidrhost(var.allowed_ssh_cidr, 0))
    error_message = "Укажите адрес SSH в формате CIDR, например 203.0.113.25/32."
  }
```

Ошибка `terraform plan` для `allowed_ssh_cidr = "мой-ip"`:

```text
Error: Invalid value for variable
    │ var.allowed_ssh_cidr is "мой-ip"

Укажите адрес SSH в формате CIDR, например 203.0.113.25/32.
```

Итог `terraform plan` для `allowed_ssh_cidr = "203.0.113.25/32"`:

```text
Plan: 7 to add, 0 to change, 0 to destroy.
```

## 3. Output notes_url

```hcl
output "notes_url" {
  value = "http://${sbercloud_vpc_eip.ip.address}/notes"
}
```

В плане видна строка `notes_url = (known after apply)`. URL зависит от публичного IP, который облако назначает при создании ресурса.

## 4. Вопросы

**Почему после `backend_count = 2` и `apply` копий бэкенда не прибавилось? Что сделал `-replace` и что при этом потерялось?**

Изменение `backend_count` обновило `user_data` существующей ВМ. Скрипт cloud-init в этой конфигурации запускается при первом старте ВМ, поэтому число контейнеров осталось прежним. `-replace` пересоздал ВМ, и новый запуск поднял две копии. Данные PostgreSQL с системного диска старой ВМ пропали. Отдельно управляемый публичный IP сохранился.

**Где хранится пароль базы и что защищает `sensitive = true`?**

В части 5 пароль хранится в Terraform state как значение output `db_password`, в `/opt/app.env` на ВМ и в `user_data`, доступном через сервис метаданных ВМ. `sensitive = true` скрывает значение в обычном выводе Terraform, но не шифрует state, файл или метаданные. Команда `terraform output -raw db_password` показывает значение явно.

**Почему после `docker compose stop backend` план пустой? Каким инструментом проверяют состояние внутри ВМ?**

Остановка контейнера изменила состояние Docker внутри ВМ. Terraform отслеживает созданные им облачные ресурсы, которые при этом остались в прежнем состоянии. Запущенные контейнеры можно проверить через `docker compose ps`, а за доступностью приложения можно следить через Prometheus и проверки `/health`.

**Зачем выбирать зону по хэшу имени? Зачем `ignore_changes = [availability_zone, image_id]`?**

Хэш стабильно распределяет разные имена ВМ по доступным зонам, уменьшая нагрузку на одну зону. `ignore_changes` не даёт Terraform планировать замену уже созданной ВМ при изменении вычисленной зоны или появлении более свежего образа.

## 5. Уборка

Вывод `terraform state list` в папке `hw`:

```text
No state file was found!
```

В `hw` нет файла состояния и адресов ресурсов. Выполнялось только планирование.
