# ДЗ к занятию 10 — Infrastructure as Code

**ФИО: Смуров Александр Сергеевич**
**Группа:24кнт-7**
**Префикс для ДЗ:** `smurof-hw`

> Как сдавать: скопируйте этот файл, переименуйте в `ДЗ-10-фамилия.md`, заполните и отправьте **файлом в чат группы** до следующего занятия.
> Вывод команд вставляйте **текстом** в блоки ```` ``` ````, без скриншотов.
> **Нельзя вставлять:** ключи доступа (`SBC_*`), приватный SSH-ключ, содержимое `terraform.tfstate` и `terraform.tfvars`.
> Условия заданий — в [README занятия 10](README.md#домашнее-задание).

> ⛔ ДЗ без пункта 6 (вывод `terraform destroy` и пустой `terraform state list`) не принимается.

## 1. ВМ с нуля: ваш `main.tf`
```hcl
data "sbercloud_availability_zones" "zones" {}

data "sbercloud_images_image" "ubuntu" {
  name_regex  = var.image_name_regex
  visibility  = "public"
  most_recent = true
}

data "sbercloud_compute_flavors" "vm" {
  availability_zone = data.sbercloud_availability_zones.zones.names[0]
  cpu_core_count     = var.vm_cpu
  memory_size        = var.vm_ram
}

data "sbercloud_vpc_subnet" "course" {
  name = var.subnet_name
}

resource "sbercloud_networking_secgroup" "vm" {
  name        = "${var.prefix}-sg"
  description = "Homework 10: ${var.prefix}"
}

resource "sbercloud_networking_secgroup_rule" "ssh" {
  security_group_id = sbercloud_networking_secgroup.vm.id
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = var.allowed_ssh_cidr
}

resource "sbercloud_kps_keypair" "key" {
  name       = "${var.prefix}-key"
  public_key = file(pathexpand(var.ssh_public_key_path))
}

resource "sbercloud_compute_instance" "vm" {
  name               = "${var.prefix}-vm"
  image_id           = data.sbercloud_images_image.ubuntu.id
  flavor_id          = var.vm_flavor
  availability_zone  = data.sbercloud_availability_zones.zones.names[0]
  security_group_ids = [sbercloud_networking_secgroup.vm.id]
  key_pair           = sbercloud_kps_keypair.key.name

  user_data = templatefile("${path.module}/cloud-init.yaml.tftpl", {
    ssh_key = trimspace(file(pathexpand(var.ssh_public_key_path)))
  })

  system_disk_type = "SAS"
  system_disk_size = max(
    var.vm_disk_size,
    data.sbercloud_images_image.ubuntu.min_disk_gb
  )

  network {
    uuid = data.sbercloud_vpc_subnet.course.id
  }

  tags = {
    course = "hse-devops"
    owner  = var.prefix
  }

  lifecycle {
    precondition {
      condition     = contains(data.sbercloud_compute_flavors.vm.ids, var.vm_flavor)
      error_message = "Выбранный flavor отсутствует в текущей зоне."
    }
  }
}

resource "sbercloud_vpc_eip" "ip" {
  name = "${var.prefix}-eip"

  publicip {
    type = "5_bgp"
  }

  bandwidth {
    name        = "${var.prefix}-bw"
    share_type  = "PER"
    size        = 5
    charge_mode = "traffic"
  }
}

resource "sbercloud_compute_eip_associate" "ip_to_vm" {
  public_ip   = sbercloud_vpc_eip.ip.address
  instance_id = sbercloud_compute_instance.vm.id
}
```

## 2. Пользователь через cloud-init

Ваш `cloud-init.yaml.tftpl`:
```yaml
#cloud-config
users:
  - default
  - name: student
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ${ssh_key}
```

Почему ВМ пересоздалась при добавлении `user_data` (строка из плана + 1–2 предложения):
```text
# sbercloud_compute_instance.vm will be updated in-place
~ update in-place
Plan: 0 to add, 1 to change, 0 to destroy.
```

Terraform запланировал обновление user_data без пересоздания ВМ.
Однако cloud-init выполняет первоначальную настройку при создании
виртуальной машины. Для гарантированного применения нового user_data
необходимо принудительное пересоздание ВМ командой:

```bash
terraform apply -replace=sbercloud_compute_instance.vm
```

## 3. Вход одной командой

Ваш `outputs.tf`:
```hcl
output "public_ip" {
  value = sbercloud_vpc_eip.ip.address
}

output "ssh_command" {
  value = "ssh student@${sbercloud_vpc_eip.ip.address}"
}

output "ssh_config" {
  value = <<-EOT
    Host hse-hw
      HostName ${sbercloud_vpc_eip.ip.address}
      User student
      IdentityFile ~/.ssh/id_ed25519
  EOT
}
```

Вывод `ssh hse-hw` и команд на ВМ:
```text
$ hostname
smurof-hw-vm

$ whoami
student

$ sudo whoami
root

```

## 4. Прогноз плана

| Изменение | Ваш прогноз (`~` или `-/+`) | Что показал `terraform plan` | Совпало? |
|---|---|---|---|
| `vm_disk_size` +10 ГБ | `~` | `~ update in-place` (`0 add, 1 change, 0 destroy`) | Да |
| тег `homework = "10"` | `~` | `~ update in-place` (`0 add, 1 change, 0 destroy`) | Да |
| порт SSH 22 → 2222 | `-/+` | `-/+ destroy and then create replacement` (`1 add, 0 change, 1 destroy`) | Да |

## 5. Вопросы

**Почему ВМ нужно удалять, а не просто останавливать?**
Остановленная ВМ продолжает существовать в облаке, а связанные с ней ресурсы,
например системный диск и публичный IP, могут продолжать тарифицироваться.
`terraform destroy` полностью удаляет управляемые Terraform ресурсы.

**Что случится, если удалить `terraform.tfstate` до `destroy`, а потом снова сделать `apply` с тем же префиксом?**
Terraform потеряет информацию о ранее созданных ресурсах и перестанет считать
их управляемыми. При следующем `apply` Terraform попытается создать ресурсы
заново, что может привести к дубликатам или конфликтам с уже существующими
ресурсами.

**Почему ключи доступа к облаку нельзя класть в `terraform.tfvars`, даже если он в `.gitignore`?**
`.gitignore` не является средством безопасного хранения секретов. Файл всё
равно остаётся на компьютере и может быть случайно передан, добавлен в Git
принудительно или попасть в резервную копию. Секреты следует передавать через
переменные окружения или специальное хранилище секретов.

**Чем `data` отличается от `resource`?**
`data` получает информацию об уже существующем объекте и не управляет его
жизненным циклом. `resource` описывает объект, который Terraform создаёт,
изменяет и удаляет.

## 6. ⛔ Уборка (обязательно)

Вывод финального `terraform destroy` (последние строки):
```text
sbercloud_compute_instance.vm: Destruction complete after 46s
sbercloud_kps_keypair.key: Destroying... [id=smurof-hw-key]
sbercloud_networking_secgroup.vm: Destroying... [id=31fcb064-2fb9-45a7-b0b6-22fdf1097f8e]
sbercloud_kps_keypair.key: Destruction complete after 5s
sbercloud_networking_secgroup.vm: Destruction complete after 9s

Destroy complete! Resources: 6 destroyed.
```

Вывод `terraform state list` после destroy (должен быть пустым):
```text
$ terraform state list
```

Команда не вернула ни одной строки.
Размер сохранённого файла state-after-destroy.txt — 0 байт.
Управляемых ресурсов после destroy не осталось.

Дата и время, когда сделали destroy:
вторник, 13 октября 2026 г. 16:24:04 (MSK)
