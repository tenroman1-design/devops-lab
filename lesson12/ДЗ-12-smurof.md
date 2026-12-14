# ДЗ к занятию 12 — Terraform в повседневной работе

**ФИО** — Смуров Александр

**Группа** — 24кнт-7

**Префикс для ДЗ** — `smurof-hw12`

## 1. Порядок в коде

В копии `variables.tf` убрал выравнивание в блоках `region` и `ssh_enabled`. Вывод `terraform fmt -check -diff variables.tf`:

```diff
variables.tf
--- old/variables.tf
+++ new/variables.tf
@@ -1,7 +1,7 @@
 variable "region" {
   description = "Регион облака"
-  type= string
-  default= "ru-moscow-1"
+  type        = string
+  default     = "ru-moscow-1"
 }

 variable "prefix" {
@@ -98,6 +98,6 @@

 variable "ssh_enabled" {
   description = "Разрешить SSH-подключения"
-  type= bool
-  default= true
+  type        = bool
+  default     = true
 }
```

В копии `main.tf` заменил ссылку `sbercloud_networking_secgroup.web.id` на `sbercloud_networking_secgroup.missing.id`. Вывод `terraform validate`:

```text
Error: Reference to undeclared resource

  on main.tf line 91, in resource "sbercloud_compute_instance" "app":
  91:   security_group_ids = [sbercloud_networking_secgroup.missing.id]

A managed resource "sbercloud_networking_secgroup" "missing" has not been
declared in the root module.
```

Проверка рабочей конфигурации в `hw` прошла:

```text
Success! The configuration is valid.
```

## 2. Переезд в коде

Группа безопасности переименована из `app` в `web`. Ссылки в правилах SSH, HTTP и конфигурации ВМ указывают на `web`.

```hcl
moved {
  from = sbercloud_networking_secgroup.app
  to   = sbercloud_networking_secgroup.web
}
```

Итог из `plan-moved.txt`:

```text
Plan: 7 to add, 0 to change, 0 to destroy.
```

В состоянии ещё нет группы безопасности под старым адресом. Terraform планирует создать её сразу под новым адресом.

## 3. Выключатель SSH

```hcl
variable "ssh_enabled" {
  description = "Разрешить SSH-подключения"
  type        = bool
  default     = true
}
```

```hcl
resource "sbercloud_networking_secgroup_rule" "ssh" {
  count = var.ssh_enabled ? 1 : 0

  security_group_id = sbercloud_networking_secgroup.web.id
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = var.allowed_ssh_cidr

  lifecycle {
    create_before_destroy = true
  }
}
```

Итог из `plan-ssh.txt` при `ssh_enabled = false`:

```text
Plan: 6 to add, 0 to change, 0 to destroy.
```

При `count = 0` из плана исчезает одно входящее правило для TCP-порта 22. Остаются ВМ, группа безопасности, правило HTTP, ключ, публичный IP и его привязка. SSH-ключ остаётся, потому что у него свой блок ресурса без этого условия.

## 4. Вопросы

**Чем `state mv` отличается от блока `moved`? Что выберете в команде из пяти человек и почему?**

`terraform state mv` сразу меняет адрес ресурса в выбранном состоянии. Блок `moved` описывает переезд в конфигурации. Terraform учитывает его в плане и записывает новый адрес при применении. В команде выбрал бы `moved`: его можно проверить на ревью, и каждый workspace выполнит переезд по одной конфигурации.

**Что показывает `plan -refresh-only` и чем `apply -refresh-only` отличается от обычного `apply`?**

`plan -refresh-only` показывает, какие изменения в облаке Terraform запишет в состояние и outputs после обновления данных. `apply -refresh-only` сохраняет эти сведения, не меняя облачные ресурсы. Обычный `apply` выполняет запланированные операции, чтобы привести инфраструктуру к конфигурации. Если дрейф остался в коде, следующий обычный план снова покажет отличие.

**Когда нужен `import`? Два примера из жизни.**

Импорт связывает уже существующий облачный объект с адресом ресурса в конфигурации и в состоянии Terraform. Например, так можно взять под управление сеть, созданную вручную через консоль, или восстановить управление ВМ, запись о которой пропала после восстановления старой копии состояния.

**Зачем `prevent_destroy`, если `destroy` и так спрашивает подтверждение?**

`prevent_destroy` блокирует план удаления или замены ресурса, пока защита есть в его конфигурации. Он действует и тогда, когда команда запущена с `-auto-approve`. Подтверждение относится к запуску всей операции и не защищает отдельный ресурс.

**Почему после `count` ссылка на ресурс требует `[0]` и что делает `one()`?**

С `count` ресурс становится коллекцией пронумерованных экземпляров. `[0]` выбирает первый экземпляр и даст ошибку при нулевом количестве. Функция `one()` возвращает единственный элемент, `null` для пустой коллекции и ошибку, если элементов больше одного. Например, `one(sbercloud_vpc_eip.ip[*].address)` возвращает адрес или `null`.

## 5. Уборка

Вывод `terraform state list` в папке `hw`:

```text
No state file was found!

State management commands require a state file. Run this command
in a directory where Terraform has been run or use the -state flag
to point the command to a specific state location.
```

Файла состояния и адресов управляемых ресурсов нет. Для ДЗ использовались планы без `apply`.
