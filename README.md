# ПЗ 1.22. Впровадження VPN для топології клієнт-мережа

Дікусар Павло Сергійович, 243 навчальна група.

## Топологія

Winserver (клієнт) – Mikrotik – VPC. Об'єкт NAT додано тимчасово, щоб завантажити установник OpenVPN.

![Топологія](topo.png)

*Рис. 1. Топологія*

| Вузол | Адреса | Призначення |
|---|---|---|
| Mikrotik ether1 | 192.168.100.1/24 | WAN, порт OpenVPN |
| Mikrotik ether2 | 192.168.88.1/24 | LAN, proxy-arp |
| Mikrotik ether3 | 10.0.137.13/24 (DHCP) | тимчасовий NAT |
| Winserver | 192.168.100.2/24 | OpenVPN-клієнт |
| VPC | 192.168.88.10/24 | ресурс у LAN |
| Пул VPN | 192.168.88.100–110 | адреси клієнтів |

## Питання 1. OpenVPN-сервер на MikroTik

### 1.1. IP-адреси

Задано адреси на ether1 (WAN) і ether2 (LAN).

```
[admin@MikroTik] > /ip address print
#   ADDRESS           NETWORK         INTERFACE
0   192.168.100.1/24  192.168.100.0   ether1
1   192.168.88.1/24   192.168.88.0    ether2
2 D 10.0.137.13/24    10.0.137.0      ether3
3 D 192.168.88.1/32   192.168.88.110  <ovpn-student1>
```

*Рис. 2. IP-адреси MikroTik*

### 1.2. CRL і сертифікати

Увімкнено CRL, створено центр LMTCA, сертифікати SERVER і CLIENT1 та підписано їх.

```
[admin@MikroTik] > /certificate settings print
  crl-use: yes

[admin@MikroTik] > /certificate print
#      NAME     COMMON-NAME  SKID
0 KA T LMTCA    LMTCA        f1b7fde901b09abba397f02605ff30486affb266
1 K I  SERVER   server       e9656a07141f27d6bf3714add15adee9f0c4b319
2 K I  CLIENT1  client1      b0c5fe09ef89d70452570f5252db5573730919c9
```

*Рис. 3. CRL і сертифікати*

### 1.3. Експорт сертифікатів

Експортовано сертифікат центру, сертифікат і ключ клієнта.

```
[admin@MikroTik] > /file print
 # NAME                              TYPE             SIZE
 0 cert_export_LMTCA.crt             .crt file        1062
 1 cert_export_CLIENT1.crt           .crt file        1094
 2 cert_export_CLIENT1.key           .key file        1886
```

*Рис. 4. Експортовані файли сертифікатів*

### 1.4. Пул, профіль, користувач

Створено пул адрес, PPP-профіль і користувача student1 (пароль приховано).

```
/ip pool add name=ovpn-pool ranges=192.168.88.100-192.168.88.110
/ppp profile add name=ovpn-prof local-address=192.168.88.1 remote-address=ovpn-pool
/ppp secret add name=student1 password=******** service=ovpn profile=ovpn-prof

[admin@MikroTik] > /ppp secret print
# NAME      SERVICE  PASSWORD  PROFILE
0 student1  ovpn     ********  ovpn-prof
```

*Рис. 5. Пул адрес, профіль і користувач VPN*

### 1.5. OpenVPN-сервер

Увімкнено сервер: порт 1194, TCP, сертифікат SERVER, AES-256-CBC, SHA1.

```
/interface ovpn-server server add name=ovpn-server1 certificate=SERVER default-profile=ovpn-prof
    require-client-certificate=yes auth=sha1 cipher=aes256-cbc port=1194 protocol=tcp mode=ip disabled=no

[admin@MikroTik] > /interface ovpn-server server print
 0    name="ovpn-server1" port=1194 mode=ip protocol=tcp netmask=24
      default-profile=ovpn-prof certificate=SERVER
      require-client-certificate=yes auth=sha1 cipher=aes256-cbc
```

*Рис. 6. OpenVPN-сервер*

### 1.6. Proxy-ARP

На ether2 увімкнено proxy-arp.

```
[admin@MikroTik] > /interface ethernet print where name=ether2
0 R ether2  1500  50:67:54:00:3D:01  proxy-arp
```

*Рис. 7. Proxy-ARP на ether2*

## Питання 2. Підключення клієнта

### 2.1. Мережа клієнта

На Winserver задано 192.168.100.2/24, шлюз 192.168.100.1; ping до MikroTik проходить.

![Адреса клієнта і ping](ping_mt_crop.png)

*Рис. 8. Адреса клієнта і ping 192.168.100.1*

### 2.2. Файли для клієнта

Установник OpenVPN і сертифікати скопійовано в `C:\vpn`.

![Файли в C:\vpn](files_crop.png)

*Рис. 9. Файли в C:\vpn*

### 2.3. Встановлення OpenVPN

OpenVPN встановлено (`msiexec /i openvpn.msi /qn`).

![Каталог OpenVPN\bin](installed.png)

*Рис. 10. Каталог OpenVPN\bin*

### 2.4. Файл client.ovpn

Створено конфігурацію клієнта.

```
client
dev tun
proto tcp-client
remote 192.168.100.1 1194
nobind
persist-key
persist-tun
ca cert_export_LMTCA.crt
cert cert_export_CLIENT1.crt
key cert_export_CLIENT1.key
auth-user-pass
cipher AES-256-CBC
data-ciphers AES-256-CBC
auth SHA1
verb 3
```

*Рис. 11. Файл client.ovpn*

### 2.5. Підключення

Клієнт підключився до VPN і отримав адресу 192.168.88.110.

![Initialization Sequence Completed](connected.png)

*Рис. 12. Initialization Sequence Completed*

```
[admin@MikroTik] > /ppp active print
# NAME      SERVICE  CALLER-ID      ADDRESS         UPTIME  ENCODING
0 student1  ovpn     192.168.100.2  192.168.88.110  8m28s   AES-256-CBC/SHA1
```

*Рис. 13. Активне VPN-підключення на MikroTik*

## Питання 3. Перевірка з клієнта

### 3.1. ping

Ping до VPC у внутрішній мережі: 4 з 4, втрат немає.

![ping 192.168.88.10](ping_vpn.png)

*Рис. 14. ping 192.168.88.10*

### 3.2. route print

Є маршрут до 192.168.88.0/24 через тунель (192.168.88.110).

![route print](route.png)

*Рис. 15. route print*

### 3.3. Test-NetConnection і nslookup

TCP-з'єднання до 192.168.88.1:8291 успішне через OpenVPN TAP. `nslookup` – таймаут, бо в лабораторії немає DNS.

![Test-NetConnection і nslookup](tnc.png)

*Рис. 16. Test-NetConnection 192.168.88.1 -Port 8291 та nslookup*

## Додаткове завдання

Див. [BONUS_WireGuard.md](BONUS_WireGuard.md).