# НАЧАЛЬНАЯ НАСТРОЙКА
## HQ-RTR
```
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
**_!!ATTENTION!! нужно отобразить скриншот туннеля в отчете !!ATTENTION!!_**
```
auto ens18
iface ens18 inet static
address 172.16.40.2/28   
gateway 172.16.40.1

auto ens19
iface ens19 inet static
address 192.168.100.1/27

auto ens20
iface ens20 inet static
address 192.168.10.1/28

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.1
   netmask 255.255.255.252
   local 172.16.40.2
   endpoint 172.16.50.2
   ttl 255
```
**_!!ATTENTION!! нужно отобразить скриншот туннеля в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/8f7b1f81-115f-423d-a5e8-0abbca27b73c)

```
systemctl restart networking
```
``` 
nano /etc/sysctl.conf
```

И раскоменчиваем net.ipv4.ip_forward=1

![image](https://github.com/user-attachments/assets/58cd91b9-df68-43f9-955a-053939197f72)

```
sysctl -p
```
```
nano /etc/nftables.conf
```

![image](https://github.com/user-attachments/assets/a9993ad5-5839-491b-a773-3c9bf10a74b2)


```
systemctl restart nftables
```
```
systemctl enable --now nftables
```
```
/etc/nftables.conf
```

Далее необходимо создать пользователя с правами:

```
useradd -m -s /bin/bash net_admin
```
```
passwd net_admin             //пароль P@$$word
```
```
apt install sudo
```
```
echo "echo net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

### HQ-RTR-FыR-FыR-FыR 
```
apt update && apt install frr
```
```
nano /etc/frr/daemons
```
![image](https://github.com/user-attachments/assets/8878f48b-693e-41e2-a8a8-d961c1d2682c)
```
systemctl restart frr
```
```
vtysh
```
**_!!ATTENTION!! нужно отобразить скриншот конфига frr с паролем в отчете (sh run) !!ATTENTION!!_**


![image](https://github.com/user-attachments/assets/3f4894c9-b281-4d27-8259-1b3695dbd55c)

![image](https://github.com/user-attachments/assets/e5ead756-518f-4e56-bc2e-73251aaaedf1)



**_!!ATTENTION!! нужно отобразить скриншот конфига frr с паролем в отчете (sh run) !!ATTENTION!!_**

```
systemctl restart frr
```
```
systemctl enable --now frr
```
> Можно сразу установить: apt update && apt install -y isc-dhcp-server 



## BR-RTR
```
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
**_!!ATTENTION!! нужно отобразить скриншот туннеля в отчете !!ATTENTION!!_**
```
auto ens18
iface ens18 inet static
address 172.16.50.2/28
gateway 172.16.50.1

auto ens19
iface ens19 inet static
address 192.168.200.1/28

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.2
   netmask 255.255.255.252
   local 172.16.50.2
   endpoint 172.16.40.2
   ttl 255
```
**_!!ATTENTION!! нужно отобразить скриншот туннеля в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/51b50ae4-fb3f-469b-94b9-32f384cac1ef)

```
systemctl restart networking
```
```
nano /etc/sysctl.conf
```

И раскоменчиваем net.ipv4.ip_forward=1

![image](https://github.com/user-attachments/assets/28a7f8a4-a239-40a1-91ea-adbc3b4db997)
```
sysctl -p
```
```
nano /etc/nftables.conf
```
![image](https://github.com/user-attachments/assets/29febd10-1cbb-4f71-88d1-30b0856b70e7)
```
systemctl restart nftables
```
```
systemctl enable --now nftables
```
```
/etc/nftables.conf
```

Далее необходимо создать пользователя с правами:

```
useradd -m -s /bin/bash net_admin
```
```
passwd net_admin            //пароль P@$$word
```
```
apt install sudo
```
```
echo "echo net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

### BR-RTR FыR-FыR-FыR

```
apt update && apt install frr -y
```

```
nano /etc/frr/daemons
```

![image](https://github.com/user-attachments/assets/884bfaf7-2b29-4c5c-a176-c3daf92aa8e8)

```
systemctk restart frr
```

```
vtysh
```
**_!!ATTENTION!! нужно отобразить скриншот конфига frr с паролем в отчете (sh run) !!ATTENTION!!_**


![image](https://github.com/user-attachments/assets/bcdde0e9-9d4a-4653-b1e3-ef62fafea27f)
![image](https://github.com/user-attachments/assets/af906929-5a30-4d51-a1ae-f276b0a7c6e5)

**_!!ATTENTION!! нужно отобразить скриншот конфига frr с паролем в отчете (sh run) !!ATTENTION!!_**

```
systemctl restart frr
```
```
systemctl enable --now frr
```



## HQ-SRV

```
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 192.168.100.2/27
gateway 192.168.100.1
```

![image](https://github.com/user-attachments/assets/3116a20b-61db-4107-b74a-a1923e056fc8)

```
systemctl restart networking
```

Здесь тоже нужен пользователь с правами:

```
useradd -u 1015 -m -s /bin/bash sshuser
```
```
passwd sshuser     // пароль P@ssw0rd
```
```
apt install sudo
```
```
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

Пингом проверяем туннель:

```
ping 192.168.200.1
```

### SSH
```
nano /etc/ssh/sshd_config
```
![image](https://github.com/user-attachments/assets/77578991-a089-4ca2-9d10-3626335805b8)

![image](https://github.com/user-attachments/assets/164dd5ba-d2d4-42ad-976d-af1c150c68b5)

```
echo "Authorized access only" > /etc/issue.net
```
```
systemctl restart sshd
```
> Можно сразу установить: apt update && apt install -y dnsmasq



## BR-SRV
```
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 192.168.200.2/28
gateway 192.168.200.1
```

![image](https://github.com/user-attachments/assets/5dc671d3-890a-44c3-97f1-f553bb34b2c1)

```
systemctl restart networking
```


```
useradd -u 1015 -m -s /bin/bash sshuser
```
```
passwd sshuser          //пароль P@ssw0rd
```
```
apt install sudo
```
```
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

Пингуем для проверки туннеля:

```
ping 192.168.100.2
```


### SSH
```
nano /etc/ssh/sshd_config
```
![image](https://github.com/user-attachments/assets/f8197b2f-7568-4330-a325-af158df4e6c9)

![image](https://github.com/user-attachments/assets/164dd5ba-d2d4-42ad-976d-af1c150c68b5)

```
echo "Authorized access only" > /etc/issue.net
```
```
systemctl restart sshd
```



## HQ-CLI
Необходимо поставить имя машине:

Заходим в терминал >> su

```
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```
И сменить таймзону:

```
timedatectl set-timezone Asia/Yekaterinburg
```

![image](https://github.com/user-attachments/assets/736c706f-787f-4ad1-85fb-4b292b6427d3)


**ОБЯЗАТЕЛЬНО СТОПАЕМ И ВКЛЮЧАЕМ КЛИШКУ ЧТОБЫ НЕ ВТЫКАЛА**



## HQ-RTR ISC-DHCP

```
apt install isc-dhcp-server
```

> Должен быть установлен

```
nano /etc/init.d/isc-dhcp-server
```
**_!!ATTENTION!! такой же конфиг dhcp отмечаем в отчете !!ATTENTION!!_**


![image](https://github.com/user-attachments/assets/eac0bc54-7f69-4e59-914b-29037ee05716)


**_!!ATTENTION!! такой же конфиг dhcp отмечаем в отчете !!ATTENTION!!_**

```
nano /etc/dhcp/dhcpd.conf
```
```
subnet 192.168.10.0 netmask 255.255.255.240 {
        range 192.168.10.2 192.168.10.2;
        option routers 192.168.10.1;
        option domain-name-servers 192.168.100.2;
        server-name "au-team";
        option domain-name "au-team.irpo";
}
```
**_!!ATTENTION!! такой же конфиг dhcp отмечаем в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/b73c9660-36ac-4cfc-8fc0-f2acb2c61c70)

**_!!ATTENTION!! такой же конфиг dhcp отмечаем в отчете !!ATTENTION!!_**


```
systemctl restart isc-dhcp-server.service
```



## HQ-SRV DNSMASQ

```
apt update && apt install -y dnsmasq
```

> Должен быть установлен

```
nano /etc/dnsmasq.conf
```
Чтобы быстро добраться до конца конфига CTRL+END

```
domain=au-team.irpo

server=/au-team.irpo/192.168.200.2

server=10.0.1.4

host-record=hq-rtr.au-team.irpo,192.168.100.1
host-record=hq-srv.au-team.irpo,192.168.100.2
host-record=hq-cli.au-team.irpo,192.168.10.2

host-record=br-rtr.au-team.irpo,192.168.200.1
host-record=br-srv.au-team.irpo,192.168.200.2

cname=wiki.au-team.irpo,hq-rtr.au-team.irpo
cname=moodle.au-team.irpo,hq-rtr.au-team.irpo
```
![image](https://github.com/user-attachments/assets/c67a264a-198f-41ef-9748-28d59cfeebf0)

```
nano /usr/share/dnsmasq/init-system-common
```
Ищем

![image](https://github.com/user-attachments/assets/7d57c48b-fe5c-475e-988c-520c8fa90564)

Убираем --local service

![image](https://github.com/user-attachments/assets/f94bdce5-afb7-4cbf-b131-5ff406943f6c)

```
systemctl restart dnsmasq
```
На ВСЕХ устройствах нужно в ресолве поставить айпишник нашего dns-сервера:

**HQ-RTR, BR-RTR, HQ-SRV, BR-SRV, HQ-CLI:**
```
nano /etc/resolv.conf
```

![изображение](https://github.com/user-attachments/assets/a588e9b6-426d-4bf5-838f-ed5d67cb6e98)


