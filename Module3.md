1 и 2 задания не делаются
# 3. Перенастройка IP-туннеля  
## HQ-RTR
```
apt install -y strongswan
```
```
nano /etc/ipsec.conf
```
```
conn gre-tunnel
        auto=start
        left=172.16.40.2
        leftsubnet=0.0.0.0/0
        leftprotoport=47
        right=172.16.50.2
        rightsubnet=0.0.0.0/0
        rightprotoport=47
        authby=secret
```

![image](https://github.com/user-attachments/assets/04998e04-ca76-4210-a0fa-5f04c92423b2)

```
nano /etc/ipsec.secrets
```

Вписываем в конец:
```
172.16.40.2 172.16.50.2 : PSK “123qweR%”
```

![image](https://github.com/user-attachments/assets/1f8898e0-f5da-4b96-ae53-bfd6788c9af5)

!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!

```
nano /etc/strongswan.d/charon.conf
```
Ориентируемся по строке half_open_timeout и ищем install_routes. Должно быть раскоменчено и стоять no как на скрине ниже.

Можно по другому: жмакаем ctrl+q и вписываем install_routes , жмем enter и умный nano сам находит строку 

![изображение](https://github.com/user-attachments/assets/642d6473-e365-4ca8-b09d-96909db892fd)

```
ipsec restart 
```

![изображение](https://github.com/user-attachments/assets/909d4164-1ca8-4556-97e9-3b1aa3d18ea7)

## BR-RTR
```
apt install -y strongswan
```
```
nano /etc/ipsec.conf
```
```
conn gre-tunnel
        auto=start
        left=172.16.50.2
        leftsubnet=0.0.0.0/0
        leftprotoport=47
        right=172.16.40.2
        rightsubnet=0.0.0.0/0
        rightprotoport=47
        authby=secret
```

![image](https://github.com/user-attachments/assets/7c535b2e-291b-40c0-b432-d8f580a79ba3)

```
nano /etc/ipsec.secrets
```
Вписываем в конец:
```
172.16.50.2 172.16.40.2 : PSK “123qweR%”
```

![image](https://github.com/user-attachments/assets/d371136c-e2e6-4e6c-a340-badffb1a8823)

```
nano /etc/strongswan.d/charon.conf
```

Ориентируемся по строке half_open_timeout и ищем install_routes. Должно быть раскоменчено и стоять no как на скрине ниже.

Можно по другому: жмакаем ctrl+q и вписываем install_routes , жмем enter и умный nano сам находит строку

![изображение](https://github.com/user-attachments/assets/5129f0ff-ab3c-44f1-84ef-f70170bd6f70)

!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!
```
ipsec restart 
```
```
apt install -y tcpdump
```
```
tcpdump -i ens18 -n -p esp 
```
## HQ-RTR Checking
Проверяем
```
ping 192.168.200.2 
```

![изображение](https://github.com/user-attachments/assets/164bfc8d-9dcd-40c4-b5cc-b157151816e7)

## BR-RTR Checking
Результаты должны быть такими:

![изображение](https://github.com/user-attachments/assets/70d96ed0-1151-4c54-85f6-324399af2314)

Все.

# 4. Настройка межсетевого экрана между HQ-RTR и BR-RTR
## HQ-RTR 

Если Курл работает:

```
apt install dos2unix -y
```

```
apt install curl -y
```

> По идее, уже должны были быть скачаны

```
curl -o /etc/nftables.conf https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/hq-rtr/nftables.conf
```

```
dos2unix /etc/nftables.conf
```

И проверяем (или вводим):

```
nano /etc/nftables.conf
```
Если планируем вставлять текст из этой лабы, то приводим файл конфига к такому виду:

![изображение](https://github.com/user-attachments/assets/3aa8a765-5ac6-4205-97c4-8262b93c3487)

Ну и после flush ruleset вписываем это:
```
table inet filter {
	chain input {
		type filter hook input priority 0; policy drop;
		log prefix "Dropped Input: " level debug
		iif lo accept
		ct state established,related accept
		tcp dport { 22,514,53,80,443,3015,445,139,88 } accept
		udp dport { 53,123,500,4500,88,137 } accept
		ip protocol icmp accept
		ip protocol esp accept
		ip protocol gre accept
		ip protocol ospf accept
	}
	chain forward {
		type filter hook forward priority 0; policy drop;
		log prefix "Dropped forward: " level debug
		iif lo accept
		ct state established,related accept
		tcp dport { 22,514,53,80,443,3015,445,139,88 } accept
		udp dport { 53,123,500,4500,88,137 } accept
		ip protocol icmp accept
		ip protocol esp accept
		ip protocol gre accept
		ip protocol ospf accept
	}
	chain output {
		type filter hook output priority 0; policy accept;
	}
}
```

![image](https://github.com/user-attachments/assets/a2288049-a959-4a25-b1e4-1462668bd335)

Применяем и рестартим:
```
systemctl restart nftables
```
```
/etc/nftables.conf
```
## BR-RTR 

Если Курл работает:

```
apt install dos2unix -y
```

```
apt install curl -y
```

```
curl -o /etc/nftables.conf https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/br-rtr/nftables.conf
```

```
dos2unix /etc/nftables.conf
```

И проверяем (или вводим):

```
nano /etc/nftables.conf
```
Если планируем вставлять текст из этой лабы, то приводим файл конфига к такому виду:

![изображение](https://github.com/user-attachments/assets/a8197aa7-7aa3-40d3-9815-57deb8788896)

Ну и после flush ruleset вписываем это:
```
table inet filter {
	chain input {
		type filter hook input priority 0; policy drop;
		log prefix "Dropped Input: " level debug
		iif lo accept
		ct state established,related accept
		tcp dport { 22,514,53,80,443,3015,445,139,88 } accept
		udp dport { 53,123,500,4500,88,137 } accept
		ip protocol icmp accept
		ip protocol esp accept
		ip protocol gre accept
		ip protocol ospf accept
	}
	chain forward {
		type filter hook forward priority 0; policy drop;
		log prefix "Dropped forward: " level debug
		iif lo accept
		ct state established,related accept
		tcp dport { 22,514,53,80,443,3015,445,139,88 } accept
		udp dport { 53,123,500,4500,88,137 } accept
		ip protocol icmp accept
		ip protocol esp accept
		ip protocol gre accept
		ip protocol ospf accept
	}
	chain output {
		type filter hook output priority 0; policy accept;
	}
}
```

![image](https://github.com/user-attachments/assets/6a80a3a0-c71f-47f1-9214-412a38819bff)

Применяем и рестартим:
```
systemctl restart nftables
```
```
/etc/nftables.conf
```
## HQ-RTR 
Проверяем правильность настройки:
```
ipsec status
```
Должно выйти что-то такое:

![изображение](https://github.com/user-attachments/assets/b84d23c0-7ce7-4fb7-82aa-c7176f2315a2)

Или такое: 

![изображение](https://github.com/user-attachments/assets/1a03ddff-9c1a-40eb-a0be-29b28d05edf3)

## HQ-CLI 

Терминал >> su
```
ping 192.168.200.2
```

![image](https://github.com/user-attachments/assets/0839f61f-0465-46eb-b822-9a78cbd2931e)


Если пингуется, все хорошо.

Все.

# 5. Принт-сервер на HQ-SRV

> Можно скипнуть, достаточно установить cups cups-pdf на HQ-CLI

> Настройка скорее всего неправильная. Так что советовал бы сначала 6, 8 и 9, затем 7 и если останется время, то это.

## HQ-SRV

```
apt install -y cups cups-pdf
```

Добавляем в автозагрузку:

```
systemctl enable –now cups
```

Редактируем файл

```
nano /etc/cups/cupsd.pdf
```

![image](https://github.com/user-attachments/assets/5c0f19f5-acb9-4a9c-b1bf-f4a8402ab7c4)

![image](https://github.com/user-attachments/assets/d53a7467-3561-486f-b436-fc317b32d56a)

> Во всех блоках Location необходимо добавить строку Allow all, как на скриншоте

Рестартим cups:

```
systemctl restart cups
```

## HQ_CLI

```
apt-get install cups cups-pdf -y
```

Вводим:

![image](https://github.com/user-attachments/assets/5daf4448-b589-46ad-8ce8-3841e3b2ceb3)

```
lpadmin -p CUPS -E -v ipp://hq-srv.au-team.irpo:631/printers/PDF -m everywhere
```

```
lpoptions -d CUPS
```

![image](https://github.com/user-attachments/assets/efd437a5-abb7-4aa3-aed6-9a2f172253e4)

> По идее cups должен быть успешно подключен

```
lpadmin -x Cups-PDF
```

```
lpstat -p
```

![image](https://github.com/user-attachments/assets/9e0cbb7d-1952-476e-8823-03680f7c937b)

Теперь у нас остался один принтер. Проверим его работу. Откроем любой текстовый документ и попробуем его распечатать.

![image](https://github.com/user-attachments/assets/6c27de0a-c6b9-4149-b746-627f9b3a230f)

Перейдем в веб-интерфейс CUPS по адресу 

https://hq-srv.au-team.irpo:631/

* Вкладка Принтеры
* Выбираем наш принтер.
* Жмем кнопку Показать все задания

> Если хоть что-то заработает, то успех

Все.

# 6. Логирование rsyslog
## HQ-SRV 
```
apt install -y rsyslog
```
```
nano /etc/rsyslog.conf
```
Раскоменчиваем строки под стрелками:

![изображение](https://github.com/user-attachments/assets/ff6729f8-7c06-4ead-9af7-97d76e9b944a)

Далее переходим в конец конфига ctrl+end и после помеченной строки $IncludeConfig, пишем строки ниже:
```
$template RemoteLogs, "/opt/%HOSTNAME%/rsyslog.txt"
*.* ?RemoteLogs
& stop
```

![изображение](https://github.com/user-attachments/assets/aaca4e26-ae68-4fd9-8633-3d96189c5a50)

Включаем и перезапускаем rsyslog:
```
systemctl enable rsyslog
```
```
systemctl restart rsyslog
```

## HQ-RTR 
```
apt install -y rsyslog
```
```
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/e17c6a53-719a-41fe-a52c-24c696954f30)

Переходим в самый низ конфига ctrl+end и вписываем это:
```
*.warning @@192.168.100.2:514
```
Должно выглядеть так:

![изображение](https://github.com/user-attachments/assets/63ecaac9-5eac-48b7-85cd-638f3563c995)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
```
```
systemctl restart rsyslog
```

## BR-RTR 
```
apt install -y rsyslog
```
```
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/04eeff05-1388-4c49-be55-cdfa4315f8e6)

Переходим в самый низ конфига ctrl+end и вписываем это:
```
*.warning @@192.168.100.2:514
```
Должно выглядеть так:

![изображение](https://github.com/user-attachments/assets/26c5c6a7-c02e-4049-80fd-cef9a50d736a)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
```
```
systemctl restart rsyslog
```

## BR-SRV
```
apt install -y rsyslog
```
```
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/53aff8de-7f8a-4564-b6b3-acc5599f40ad)

Переходим в самый низ конфига ctrl+end и вписываем это:

```
*.warning @@192.168.100.2:514
```

![изображение](https://github.com/user-attachments/assets/d1b73066-041b-4f07-8e3e-c9d75db9c88c)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
```
```
systemctl restart rsyslog
```

## HQ-SRV
Проверяем:
```
ls /opt/
```
Должно выйти что-то подобное:

![изображение](https://github.com/user-attachments/assets/ed4d2d4d-5aa9-437b-bc68-02b96481e419)

Вписываем следующие строки:
```
logger -p user.info "Test info"
```
```
logger -p user.warning "Test warning"
```
```
logger -p user.error "Test error"
```
Проверяем:
У меня плохой скрин, так что хз какая команда, скорее всего:
```
tail /opt/hq-srv/rsyslog.txt
```

![изображение](https://github.com/user-attachments/assets/fca0d1b2-56d6-4f36-b876-6e08c571d236)

```
nano /etc/logrotate.d/rsyslog
```
В конец вписываем это:
```
/opt/*/rsyslog.txt {
        weekly
        minsize 10M
        compress
        missingok
        notifempty
        create 0644 root root
        rotate 4
}
```
Должно получится так:

![изображение](https://github.com/user-attachments/assets/d0489122-f1eb-4354-94e1-50e2f51f78b2)

Все.

# 7. Мониторинг устройств с помощью открытого программного обеспечения

> Советовал бы сначала выполнить 8 и 9 задание

## HQ-SRV

```
wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_7.4-0.2%2Bdebian12_all.deb
```
```
dpkg -i zabbix-release_7.4-0.2%2Bdebian12_all.deb
```
```
apt update
```
```
apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent php php-mysql php-bcmath php-mbstring zabbix-sql-scripts zabbix-apache-conf mariadb-server
```

![image](https://github.com/user-attachments/assets/265fc541-5d9e-473e-9026-a320e2f8f870)

```
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | sudo mysql -u zabbix -p Zabbix
```

![image](https://github.com/user-attachments/assets/9e55bbf5-2fed-44f3-9402-820e0573711c)

```
nano /etc/zabbix/zabbix_server.conf
```
Указываем:

DBName=zabbix

DBUser=zabbix

DBPassword=P@ssw0rd

**_!!ATTENTION!! нужно отобразить скриншот этих данных в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/47e829a0-6d07-48bc-8e5c-a5cfd5dd654e)

**_!!ATTENTION!! нужно отобразить скриншот этих данных в отчете !!ATTENTION!!_**

Запускаем службу:

```
systemctl enable --now zabbix-server
```

![image](https://github.com/user-attachments/assets/355db7eb-2ac2-49a3-b4fc-3372c3a37a69)

Символьная ссылка

```
ln -s /usr/share/zabbix /var/www/html/mon
```

Настраиваем php:

```
nano /etc/php/8.2/apache2/php.ini
```

Меняем следующие значения:

```
max_execution_time = 300
max_input_time = 300
post_max_size = 16M
```

![image](https://github.com/user-attachments/assets/df276942-ae4d-46bc-82eb-d435743c5f6f)

![image](https://github.com/user-attachments/assets/d4160f5c-b14b-4baf-831f-b35c350dcebe)

Перезапускаем apache:

![image](https://github.com/user-attachments/assets/f065892b-12c9-461b-8bb7-2cc4c581b254)

![image](https://github.com/user-attachments/assets/a0148079-3928-4560-84f3-2f908f116bd4)

![image](https://github.com/user-attachments/assets/ea8addbf-0abe-4c1b-b536-f3d6df48b81c)

![image](https://github.com/user-attachments/assets/c1f78ff8-409f-4662-8c3b-22cd7d12aef8)

```
sudo systemctl restart apache2
```

Перенастраиваем DNS:

```
nano /etc/dnsmasq.conf
```

ctrl+end

![image](https://github.com/user-attachments/assets/671109f7-d965-4371-b3ae-14d81416ef02)

Теперь интерфейс доступен по адресу:

http://mon.au-team.irpo/

![image](https://github.com/user-attachments/assets/1f55c321-e69a-4fb2-96ef-00d78010bfbc)

Настройка пользовательских учетных данных:

После установки войдите через браузер и авторизуйтесь с логином "admin" и паролем "P@ssw0rd". Эти данные можно изменить в интерфейсе Zabbix после входа — раздел "Administration → Users"

ПАРОЛЬ ЛОГИН ОТ ЗАБИКСА admin zabbix МЕНЯЕМ ПАРОЛЬ НА P@ssw0rd:

**_!!ATTENTION!! нужно отобразить скриншот данных профиля в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/41f699c0-9355-44c9-a662-792933502f10)

**_!!ATTENTION!! нужно отобразить скриншот данных профиля в отчете !!ATTENTION!!_**

```
wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_7.4-0.2%2Bdebian12_all.deb
```
```
dpkg -i zabbix-release_7.4-0.2%2Bdebian12_all.deb
```
```
apt install zabbix-agent
```
```
nano /etc/zabbix/zabbix_agentd.conf
```

Там ищем server ServerActive пишешь ip-сервера HQ-SRV, потом в hostname ниже чуть чем serverActive пишем хостнейм.

![image](https://github.com/user-attachments/assets/02fccbe8-8766-4b6a-aa70-ca00a967e11a)

Идешь в cli в веб версии по скрину что выше добовляешь сревер пишешь ip туда сюда и обезатЛЬНО !!!! прям срочно нужно в хост груп указать Linux server Linux By zubbix agent

![image](https://github.com/user-attachments/assets/dbdfec0a-2ec7-44bf-b0ec-89adb8968039)

![image](https://github.com/user-attachments/assets/a721e031-8bb0-48bd-8e68-56d2f3b7014c)

Статистика дашборды:

![image](https://github.com/user-attachments/assets/0aa9ca80-ab99-4852-8d43-4f318c842abc)

Редактируем:

![image](https://github.com/user-attachments/assets/8575f362-a0b7-4f29-add4-47a61d7de58b)

Адд виджит пикаем график:

![image](https://github.com/user-attachments/assets/fba87344-bff2-40f3-a034-101cb6089935)

![image](https://github.com/user-attachments/assets/91c021f2-95d6-4b82-81bd-6347c083204a)

Слева в инпуте выбираем сервера а с право выбираем параметры:

![image](https://github.com/user-attachments/assets/2be833ee-3f79-4c3a-acc5-a9695232bd94)

**_!!ATTENTION!! нужно отобразить скриншот рабочего интерфейса в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/a97d17b7-b280-4aae-9af1-488859cbc1f6)

**_!!ATTENTION!! нужно отобразить скриншот рабочего интерфейса в отчете !!ATTENTION!!_**

> Повезло если все робит

Все.


# 8. Механизм инвентаризации машин HQ-SRV и HQ-CLI через Ansible на BR-SRV  
## HQ-SRV 
Возвращаем sshuser’а в конфиге ssh, если вы меняли.
```
nano /etc/ssh/sshd_config
```
Переходим в конец конфига ctrl+end и переписываем AllowUsers sshuser:

![изображение](https://github.com/user-attachments/assets/dd924430-06b2-40f0-993d-32b6429d4df9)

```
systemctl restart sshd
```

## BR-SRV
Проверяем ansible:
```
ansible all -m ping
```

![изображение](https://github.com/user-attachments/assets/76dfb4be-666d-468b-af53-ac3fdfc2b7c3)

Если есть красные, их нужно пофиксить.

Создаем папку:
```
mkdir /etc/ansible/PC_INFO
```

Если курл работает:

```
apt install dos2unix -y
```

```
apt install -y curl
```

> По идее, уже должны были быть установлен

```
cd /etc/ansible
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/inventory.yml
```
```
dos2unix /etc/ansible/inventory.yml
```
Далее заходим в пустой конфиг для инвертаризации, который нужно заполнить:
```
nano /etc/ansible/inventory.yml
```

И вписываем это:

```
---
- name: inventory of machines HQ-SRV and HQ-CLI
  hosts:
    - HQ-SRV
    - HQ-CLI
  gather_facts: yes
  tasks:
    - name: create a report with workplace information
      delegate_to: localhost
      copy:
        dest: "/etc/ansible/PC_INFO/{{ ansible_hostname }}.yml"
        content: |
          ---
          name pc: "{{ ansible_hostname }}"
          ip-address pc: "{{ ansible_default_ipv4.address }}"
```

![изображение](https://github.com/user-attachments/assets/7eaa9dfd-7cc5-4662-a29b-a2beb74e0451)


Проверяем работу командой:
```
ansible-playbook /etc/ansible/inventory.yml
```
Результат должен быть таким:

![изображение](https://github.com/user-attachments/assets/25cdefaa-2b93-433f-b2c6-4aad8c975aed)

Если он не такой, скорее всего проблема в конфиге ansibl’а еще из второго модуля.

Проверим наличие и содержимое, созданных отчетов:

```
ls -la /etc/ansible/PC_INFO
```
```
cat /etc/ansible/PC_INFO/hq-cli.yml
```
```
cat /etc/ansible/PC_INFO/hq-srv.yml
```
Результаты должны быть такими:

![изображение](https://github.com/user-attachments/assets/98e4038e-58b9-45ac-9c1e-1c2eb5463436)
Все.


# 9. Механизм резервного копирования конфигурации для машин HQ-RTR и BR-RTR, через Ansible
Необходимо, чтобы на HQ-RTR и BR-RTR обязательно был установлен sudo. По идее, он там и так должен быть, но на всякий случай:
## HQ-RTR
```
apt install -y sudo
```
## BR-RTR
```
apt install -y sudo
```
## BR-SRV
Создаем каталог:
```
mkdir /etc/ansible/NETWORK_INFO
```

Если работает Курл:

```
cd /etc/ansible
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/backup.yml
```
```
dos2unix /etc/ansible/backup.yml
```

И проверяем конфиг

Далее заходим в сам пустой конфиг 

```
nano /etc/ansible/backup.yml
```

```
---
- name: Backup your router configuration HQ-RTR and BR-RTR
  hosts:
  - HQ-RTR
  - BR-RTR
  gather_facts: no
  tasks:
    - name: Create local folder backup
      ansible.builtin.file:
        path: "/etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/{{ item }}"
        state: directory
      loop:
        - "frr"
      delegate_to: localhost
    - name: Copy configuration FRR
      ansible.builtin.fetch:
        src: "/etc/frr/{{ item }}"
        dest: "/etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/frr/"
        flat: yes
      loop:
        - "daemons"
        - "frr.conf"
        - "frr.conf.sav"
        - "vtysh.conf"
      become: yes
    - name: Copy saved rules iptables
      ansible.builtin.fetch:
        src: /etc/iptablesRules
        dest: /etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/iptablesRules
        flat: yes
      become: yes
    - name: Copy configuration network interfaces
      ansible.builtin.fetch:
        src: /etc/network/interfaces
        dest: /etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/interfaces
        flat: yes
      become: yes
```

![изображение](https://github.com/user-attachments/assets/d715fd78-be4b-4862-96d6-c8dbfa4b72d8)

Проверяем:
```
ansible-playbook /etc/ansible/backup.yml
```
Результат должен быть примерно таким:

![изображение](https://github.com/user-attachments/assets/258b99be-6154-4a2e-b907-1ae9211cacf8)

Проверяем наличие созданных отчетов:
```
ls -la /etc/ansible/NETWORK_INFO
```
```
ls -la /etc/ansible/NETWORK_INFO/HQ-RTR
```
```
ls -la /etc/ansible/NETWORK_INFO/BR-RTR
```
Должно выйти что-то подобное

![изображение](https://github.com/user-attachments/assets/1971c904-4d39-428b-8911-e60493f834ce)

И наконец проверяем, что именно скопировалось:

```
cat /etc/ansible/NETWORK_INFO/HQ-RTR/interfaces
```
```
cat /etc/ansible/NETWORK_INFO/HQ-RTR/iptablesRules
```
```
cat /etc/ansible/NETWORK_INFO/BR-RTR/interfaces
```
```
cat /etc/ansible/NETWORK_INFO/BR-RTR/iptablesRules
```
Результаты должны быть подобными:

![image](https://github.com/user-attachments/assets/de995d47-84bd-4ddb-a992-435983f20736)

Все.


