# astra

<details>
<summary>Основы администрирования Linux</summary>

<details>
<summary>Информация о системе</summary>

# Информация о системе Linux

## 1. Просмотр имени хоста, версии ОС и архитектуры

### Имя компьютера
```bash
hostname
```

### Полная информация об имени хоста
```bash
hostnamectl
```

### Версия ядра и архитектура
```bash
uname -a
```

### Версия ядра
```bash
uname -r
```

### Архитектура процессора
```bash
uname -m
```

### Информация о дистрибутиве
```bash
lsb_release -a
```

### Информация о версии Astra Linux
```bash
cat /etc/os-release
```

## 2. Анализ текущей загрузки системы

### Общая загрузка системы и время работы
```bash
uptime
```

### Загрузка процессора и процессы в реальном времени
```bash
top
```

### Более удобный вариант (если установлен)
```bash
htop
```

### Загрузка процессора
```bash
mpstat
```

### Количество процессоров и ядер
```bash
lscpu
```

## 3. Состояние оперативной памяти

### Использование оперативной памяти
```bash
free -h
```

### Подробная информация о памяти
```bash
cat /proc/meminfo
```

## 4. Состояние дисков

### Использование дискового пространства
```bash
df -h
```

### Список дисков и разделов
```bash
lsblk
```

## 5. Анализ работающих процессов и служб

### Список процессов
```bash
ps aux
```

### Количество запущенных процессов
```bash
ps -e --no-headers | wc -l
```

### Состояние служб systemd
```bash
systemctl --failed
```

### Время загрузки системы
```bash
systemd-analyze
```

</details>

<details>
<summary></summary>

</details>

<details>
<summary>Развертывание и администрирование ALD Pro</summary>

Меняем имя компьютера

```bash
tester@astra:~$ hostnamectl set-hostname srv.ald.lan; exec bash
tester@srv:~$
```

В /etc/hosts меняем домен рядом с ip 127.0.1.1

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

Делаем статический IP

```bash
systemctl stop NetworkManager
systemctl disable NetworkManager
```

```bash
auto eth0
iface eth0 inet static
    address 192.168.1.10
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 192.168.1.10
```

```bash
systemctl restart networking
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

```bash
127.0.0.1       localhost
127.0.1.1       stv.ald.lan
```

</details>

<details>
<summary>Основы администрирования Linux</summary>

</details>

<details>
<summary>Основы администрирования Linux</summary>

</details>

</details>
