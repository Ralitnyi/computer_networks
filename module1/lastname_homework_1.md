# Домашнє завдання 1

## Завдання 1. Дослідження мережі

Команда:
```bash
ip a
```

Результат виконання:
```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet 10.255.255.254/32 brd 10.255.255.254 scope global lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:60:31:5c brd ff:ff:ff:ff:ff:ff
    altname enx00155d60315c
    inet 172.21.44.142/20 brd 172.21.47.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe60:315c/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
```

Розбір параметрів:
- **Інтерфейс:** `eth0` (також є системний loopback-інтерфейс `lo`).
- **Тип підключення:** Ethernet (віртуальний мережевий адаптер у WSL).
- **MAC-адреса:** `00:15:5d:60:31:5c`.
- **IP-адреса:** `172.21.44.142` (мережевий рівень OSI — L3).
- **Маска підмережі:** `/20`, або `255.255.240.0` (мережевий рівень OSI — L3).
- **Gateway:** `172.21.32.1` (видно з команди `ip r`).
- **Broadcast:** `172.21.47.255`.
- **Hosts:** `172.21.32.1` – `172.21.47.254` (всього 4094 доступні адреси для хостів).

---

## Завдання 2. Дослідження маршрутизації

Команда:
```bash
ip r
```

Результат виконання:
```text
default via 172.21.32.1 dev eth0 proto kernel onlink 
172.21.32.0/20 dev eth0 proto kernel scope link src 172.21.44.142 
```

Висновок:
- **Протокол:** `kernel` (`proto kernel`) — маршрути автоматично створені ядром Linux під час налаштування інтерфейсу `eth0`. Шлюз за замовчуванням — `172.21.32.1`.

---

## Завдання 3. Знаходження публічної IP-адреси

Команда:
```bash
curl ifconfig.io
```

Результат виконання:
```text
195.60.70.221
```

Порівняння та аналіз:
- **Чи однакові адреси?** Ні, локальна (`172.21.44.142`) та публічна (`195.60.70.221`) адреси різні.
- **Чому так?** Адреса `172.21.44.142` є приватною і працює тільки всередині локальної/віртуальної мережі на ПК. Домашній роутер (як і віртуальний NAT у WSL) використовує технологію NAT — підміняє приватні адреси домашніх пристроїв на одну спільну публічну адресу, отриману від провайдера. Тому сайти в інтернеті бачать саме зовнішню адресу роутера (`195.60.70.221`), а не внутрішню адресу мого комп'ютера.
