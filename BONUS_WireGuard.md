# ПЗ 1.22. Додаткове завдання. WireGuard на MikroTik

Дікусар Павло Сергійович, 243 навчальна група.

Основний звіт: [README.md](README.md).

## 1. Інтерфейс WireGuard і peer на MikroTik

Створено інтерфейс `wg1` (порт 13231, адреса 10.10.10.1/24) і peer для клієнта Winserver (10.10.10.2/32). Приватні ключі приховано.

```
/interface wireguard add name=wg1 listen-port=13231
/ip address add address=10.10.10.1/24 interface=wg1
/interface wireguard peers add interface=wg1 public-key="mREtWu5f...SH0Ec=" allowed-address=10.10.10.2/32

[admin@MikroTik] > /interface wireguard print
 0  R name="wg1" mtu=1420 listen-port=13231
      private-key="********"
      public-key="Kt5NXgVC/lL8e9DhKic5FdyTaji4iT1kW1vglb1Rnk4="

[admin@MikroTik] > /interface wireguard peers print detail
 0    ;;; winserver
      interface=wg1 public-key="mREtWu5fpuZJBQX8Vw9BrLmHXle2iGM+mhdYI4SH0Ec="
      current-endpoint-address=192.168.100.2 current-endpoint-port=51778
      allowed-address=10.10.10.2/32 rx=2580 tx=892 last-handshake=2m1s
```

*Рис. 1. WireGuard на MikroTik: інтерфейс wg1 і peer*

## 2. Клієнт WireGuard на Winserver

Встановлено WireGuard для Windows, імпортовано конфігурацію `wg1.conf` (адреса 10.10.10.2/24, endpoint 192.168.100.1:13231, AllowedIPs 10.10.10.0/24 і 192.168.88.0/24) і запущено тунель. OpenVPN перед цим зупинено.

![wg show](wg_show.png)

*Рис. 2. wg show: тунель активний, є handshake з MikroTik*

## 3. Перевірка

ping до MikroTik через тунель (10.10.10.1) і до VPC у внутрішній мережі (192.168.88.10): втрат немає.

![ping через WireGuard](wg_ping.png)

*Рис. 3. ping 10.10.10.1 і ping 192.168.88.10 через WireGuard*