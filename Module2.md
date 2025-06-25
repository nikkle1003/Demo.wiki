# 1. SAMBU
## BR-SRV

!!ATTENTION!! сделайте снэпшот на всякий слусай !!ATTENTION!!

```
apt update && apt install -y samba* krb5* winbind smbclient
```

> РЕКОМЕНДАЦИЯ пока устанавливается самба: 
НА HQ-CLI: apt-get update && apt-get install -y task-auth-ad-sssd 
НА HQ-CLI: настроить порт 22 в ssh и systemctl restart sshd.
НА HQ-SRV: apt update && apt install mdadm -y


Во время установки будут синие экраны, ввести нужно следующее:

AU-TEAM.IRPO

![изображение](https://github.com/user-attachments/assets/69eb5489-0d39-4ec2-b848-855d4359adb8)

br-srv

![изображение](https://github.com/user-attachments/assets/1eb5670b-6c99-4653-93d6-831f373f4a9e)

Следующие экраны скипаем табом и Enter'om

Проверяем имя и вводим domainname:
```
hostname
```
```
domainname au-team.irpo
```
Далее чтобы все заработало нужно удалить докер:

```
apt remove docker.io -y && ip link delete docker0
```
Очищаем конфиги самбы:
```
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba/
rm -rf /var/cache/samba/
mkdir -p /var/lib/samba/sysvol
```
```
samba-tool domain provision
```
![изображение](https://github.com/user-attachments/assets/3d6420a1-e995-45a6-be00-a299f45510a2)

Должен быть успех. Если зависает на одном моменте, то ctrl+z , ребутаем и снова вводим samba-tool domain provision .


Когда установится - ребутаем машину

Проверяем:
```
samba-tool domain info 127.0.0.1
```

![image](https://github.com/user-attachments/assets/3f49c566-502f-4843-b3c8-42f4fcc86db8)

> Можно сразу здесь же скачать: apt install ansible -y


## HQ-CLI

!!ATTENTION!! сделайте снэпшот на всякий случай !!ATTENTION!!

Терминал >> su


```
timedatectl set-timezone Asia/Yekaterinburg
```
```
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```
```
apt-get update && apt-get install -y task-auth-ad-sssd
```

> Должен был быть установлен в рекомендациях

![image](https://github.com/user-attachments/assets/6e5977f9-42fa-4ff7-a557-b1022e649164)

![image](https://github.com/user-attachments/assets/c86796e6-de02-4001-a782-fa8965df287e)

![image](https://github.com/user-attachments/assets/6186a3f5-0002-4176-9b6b-4511a8a5a134)

![image](https://github.com/user-attachments/assets/92ed10e9-168e-4586-bdad-5a999026c67c)

![image](https://github.com/user-attachments/assets/0a0eedc1-7958-4af1-90fa-85fb0ffe3b23)

Reboot + log in as
> Пока перезагружается, можно на НА BR-SRV скачать: apt install -y docker.io docker-compose
```
Administrator
P@ssw0rd
```
Терминал >> su
```
apt-get install -y admc
```
> Пока качается admc, можно на HQ-SRV: apt install nfs-kernel-server -y
```
admc
```
Если при установке или вводе admc возникает ошибка, то пишем следующее:
```
kinit administrator
```
и вводим пароль P@ssw0rd

Если admc долго не может запуститься(не выдает ошибок, но не запускается), то внесите изменения в файл /etc/krb5.conf
```
nano /etc/krb5.conf
```

![изображение](https://github.com/user-attachments/assets/093b855f-4b1a-43f9-9cf2-ffda65bd79e7)

Создаем 5 юзеров:

![image](https://github.com/user-attachments/assets/0d65b513-1f9d-460d-b5d2-829aed0b5c31)

![image](https://github.com/user-attachments/assets/501cc89f-4108-46ae-8d4f-734c6349f545)

Создаем группу и добавляем в нее созданных пользователей:

![image](https://github.com/user-attachments/assets/f34a581c-5f7a-4061-9dee-79bc0fa0344c)

![image](https://github.com/user-attachments/assets/d6ee9b2a-f978-408d-bbfc-96c457aad7c3)

![image](https://github.com/user-attachments/assets/587da5ff-58af-45c6-89ee-cbdb423733cb)

![изображение](https://github.com/user-attachments/assets/98fd8d51-0ac6-439d-8da5-3985a49e9808)

![изображение](https://github.com/user-attachments/assets/2c2dc1c7-227a-4e3a-81af-5190b8d20b21)

![изображение](https://github.com/user-attachments/assets/4ba069e7-8fc8-47c1-abb7-7c1bef278082)

Терминал >> su  

```
%hq ALL=(ALL) NOPASSWD: /bin/cat, /bin/grep, /usr/bin/id  
```

Не работет? Ну и ладно

# 1.2 Выполните импорт пользователей из файла users.csv 

Файл будет располагаться на виртуальной машине BR-SRV в папке /opt  

## BR-SRV  
Если Курл будет работать:
```
apt install -y dos2unix
```
```
cd /opt
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/import_users.sh
```
```
ls /opt
```
```
dos2unix ~/import_users.sh
```

![изображение](https://github.com/user-attachments/assets/fd7e9439-0125-4b01-849d-520133da8a43)

Проверяем (или ввводим) наличие скрипта:
```
nano /opt/import_users.sh
```

> Можно вписать с помощью ssh по команде с HQ-CLI: ssh -p 3015 root@192.168.200.2   // пароль P@ssw0rd

```
#!/bin/bash

# Path to the CSV file
CSV_FILE="/opt/Users.csv"

# Check if the CSV file exists
if [ ! -f "$CSV_FILE" ]; then
    echo "File $CSV_FILE not found."
    exit 1
fi

# Read the CSV file
while IFS=';' read -r fname lname role phone ou street zip city country password; do
    # Skip the header
    if [[ "$fname" == "First Name" ]]; then
        continue
    fi

    # Generate username
    username=$(echo "${fname:0:1}${lname}" | tr '[:upper:]' '[:lower:]')

    # Create OU if it doesn't exist
    sudo samba-tool ou create "OU=${ou},DC=AU-TEAM,DC=IRPO" --description="${ou} department"

    # Add user
    echo "Adding user: $username in OU=$ou"
    sudo samba-tool user add "$username" "$password" --given-name="$fname" --surname="$lname" \
      --job-title="$role" --telephone-number="$phone" \
      --userou="OU=$ou"
done < "$CSV_FILE"

echo "✅ All users added!"
```
![изображение](https://github.com/user-attachments/assets/dd08e76d-edf0-43e6-8522-4239277c5ab4)

```
chmod +x /opt/import_users.sh
```
```
/opt/import_users.sh
```

# 2. RAID_NOSHADOW LEGENDS
## HQ-SRV 

Добавляем 3 диска scsi по 1 ГБ.

![image](https://github.com/user-attachments/assets/aca70c0a-cceb-40f6-913e-6f19e8d03210)

Результат должен быть подобным.

![image](https://github.com/user-attachments/assets/086877f5-906f-44c8-b6ce-d486c5ab3684)

Ребутаем машину и вписываем lsblk для проверки вставших дисков.
```
lsblk
```

![image](https://github.com/user-attachments/assets/53572307-15b8-46d9-8854-9ebe699a3441)


```
apt update && apt install -y mdadm
```

> Должен был быть установлен в рекомендациях

Следующая строка меняется в соответствии от того, как встали диски. То есть, если они встали, как на скриншоте выше, то она выглядит так:
```
mdadm --create --verbose /dev/md0 --level=0 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
```

**_!!ATTENTION!! данный скриншот mdadm'а нужно отобразить в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/9b30f03a-eaec-4f9e-8b1b-288ce6865e77)

**_!!ATTENTION!! данный скриншот mdadm'а нужно отобразить в отчете !!ATTENTION!!_**

Далее проверяем командой
```
lsblk
```
![изображение](https://github.com/user-attachments/assets/3664db87-4cd2-4cf1-87d4-8128d0f8942e)

Проверяем статус RAID-массива
```
cat /proc/mdstat
```
![image](https://github.com/user-attachments/assets/61cafb22-b393-45f2-97e3-0d187fd2ae06)

Сохраняем конфигурацию массива в файл /etc/mdadm.conf
```
mdadm --detail --scan | tee -a /etc/mdadm.conf
```
Создайте раздел и отформатируйте его в ext4
```
mkfs.ext4 /dev/md0
```
![image](https://github.com/user-attachments/assets/14994e7f-6e6e-43ce-89a4-5704abf4fa24)

Создайте точку монтирования и настройте автоматическое монтирование в /etc/fstab
```
mkdir -p /raid0 
```
```
echo “/dev/md0 /raid0 ext4 defaults 0 0” | tee -a /etc/fstab  
```

![image](https://github.com/user-attachments/assets/5675062a-701f-46e2-ae3d-256eb69a6049)


Монтируем файловую систему
```
mount -a
```
Если предупреждает о daemon-reload, пишем следующее
```
systemctl daemon-reload
```
```
mount -a 
```

**_!!ATTENTION!! данный скриншот mdadm'а нужно отобразить в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/71686475-4e0a-4897-9023-122918b8b2d3)

**_!!ATTENTION!! данный скриншот mdadm'а нужно отобразить в отчете !!ATTENTION!!_**

Устанавливаем и настраиваем nfs-kernel-server:
```
apt install -y nfs-kernel-server
```

> Должен был быть установлен в рекомендациях

```
mkdir –p /raid0/nfs          
```
```
chmod 777 /raid0/nfs/        
```
```
nano /etc/exports
```

![image](https://github.com/user-attachments/assets/0421f770-18b3-42ea-8b59-36d43cd476f4)



Применяем изменения в конфигурации NFS
```
exportfs -ra
```
```
systemctl restart nfs-kernel-server
```
На этом настройка RAID на HQ-SRV завершена. Теперь необходимо знать следующее

**ЖЕЛАТЕЛЬНО НЕ ПЕРЕЗАГРУЖАТЬ HQ-SRV**

При его перезагрузке или неправильной настройке RAID, диски ломаются и вместо md0 появляется md127. Если это произошло, вот команда, которая все фиксит:
```
update-initramfs –u
```

## Настройка автомонтирования на HQ-CLI

Переходим в терминал >> su
```
mkdir -p /mnt/nfs
```
```
nano /etc/fstab
```

![image](https://github.com/user-attachments/assets/96e0faee-c7eb-43bf-afcb-f8220becf8ee)



```
mount -a 
```
Lets check

**_!!ATTENTION!! данный скриншот автомонтирования нужно отобразить в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/4bf7c5c8-fce3-46f0-8afe-2ccb37da97e6)

**_!!ATTENTION!! данный скриншот автомонтирования нужно отобразить в отчете !!ATTENTION!!_**



# 3. CHRONY 
## HQ-RTR

```
apt install -y chrony
```
```
nano /etc/chrony/chrony.conf
```

![изображение](https://github.com/user-attachments/assets/3c87d202-7e57-435f-adc7-eb60640b9fde)

```
systemctl enable --now chrony 
```
```
systemctl restart chronyd
```

## HQ-SRV BR-SRV BR-RTR

```
apt install -y chrony
```
```
nano /etc/chrony/chrony.conf
```
![изображение](https://github.com/user-attachments/assets/8f04d9d8-b0d4-4121-8165-f7006dd36d12)

```
systemctl enable --now chrony 
```
```
systemctl restart chronyd
```

> При заходе на HQ-SRV скачиваем: apt install -y git

## HQ-CLI

Переходим в терминал >> su

```
apt-get install -y chrony
```
```
nano /etc/chrony.conf
```
![изображение](https://github.com/user-attachments/assets/4e9a94b1-5baf-4b8e-a2dc-d05639beadbf)

```
systemct restart chronyd
```

## HQ-RTR 

Можно проверить работоспособность chrony командой chronyc clients. (хз почему br-rtr определяется как адрес туннеля)

```
chronyc clients
```

![изображение](https://github.com/user-attachments/assets/333b1693-1709-4445-8ce2-7ebb3d6e327f)


# 4. ANSIBLE
## BR-SRV
```
apt install -y ansible
```

> Должен был быть установлен в рекомендациях

```
mkdir -p /etc/ansible
```
Если Курл будет работать:
```
apt install dos2unix -y
```
```
cd /etc/ansible
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/hosts.file
```
```
dos2unix /etc/ansible/hosts.file
```
Проверяем:
```
nano /etc/ansible/hosts
```
```
[hq]
HQ-SRV ansible_host=sshuser@hq-srv.au-team.irpo ansible_port=3015
HQ-CLI ansible_host=hq-cli.au-team.irpo 
HQ-RTR ansible_host=hq-rtr.au-team.irpo

[br]
BR-RTR ansible_host=br-rtr.au-team.irpo
```
![image](https://github.com/user-attachments/assets/0ae7b444-7646-4211-8809-2abadfc01234)

```
ssh-keygen -t rsa -b 2048
```
```
ssh-copy-id hq-rtr.au-team.irpo                                                  // пароль toor
ssh-copy-id -p 3015 sshuser@hq-srv.au-team.irpo                                  // пароль P@ssw0rd
ssh-copy-id hq-cli.au-team.irpo                                                  // пароль P@ssw0rd  
ssh-copy-id br-rtr.au-team.irpo                                                  // пароль toor
```
Проверяем

![изображение](https://github.com/user-attachments/assets/1e36278b-0fb2-475f-8f91-d3ab358c9361)

# 4.2 Настройка SSH для возможности вставлять команды с HQ-CLI

## BR-SRV HQ-SRV

```
nano /etc/ssh/sshd_config
```

![изображение](https://github.com/user-attachments/assets/e07ea33e-5200-49af-838b-8eb176cc7eda)

```
systemctl restart sshd
```
> Можно на HQ-SRV скачиваем: git clone git://git.moodle.org/moodle.git

Подобным образом можно поменять конфиг на HQ-SRV и тоже можно будет заходить и на нее.
**НО не забываем поменять все обратно перед настройкой Ansible и когда будешь заканчивать все демо.**

## HQ-CLI
Пароли от всех машин -- toor
По этой команде можно заходить на машины BR-SRV и HQ-SRV

![image](https://github.com/user-attachments/assets/cb56c06c-8040-4c64-afb1-209baa26af0b)

На HQ-RTR и BR-RTR ничего не надо менять и всегда можно заходить по команде ниже

![изображение](https://github.com/user-attachments/assets/99c0529c-b3e4-4863-9f93-a30ee047fee4)

# 5. MEDIA WIKI
## BR-SRV
```
apt install –y docker.io docker.compose
```

> Должен был быть установлен в рекомендациях

```
systemctl enable --now docker.service
```
Если Курл будет работать:
```
apt install dos2unix -y
```
```
cd ~/
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/main/files/wiki.yml
```
```
dos2unix ~/wiki.yml
```

Проверяем его наличие:
```
nano ~/wiki.yml
```

```
version: '3'
services:
  MediaWiki:
    container_name: wiki
    image: mediawiki
    restart: always
    ports:
      - 8080:80
    links:
      - database
    volumes:
      - images:/var/www/html/images
      # - ./LocalSettings.php:/var/www/html/LocalSettings.php

  database:
    container_name: db
    image: mariadb
    restart: always
    environment:
      MYSQL_DATABASE: mediawiki
      MYSQL_USER: wiki
      MYSQL_PASSWORD: WikiP@ssw0rd
      MYSQL_RANDOM_ROOT_PASSWORD: 'yes'
    volumes:
      - dbvolume:/var/lib/mariadb

volumes:
  images:
  dbvolume:
    external: true
```

![изображение](https://github.com/user-attachments/assets/01912d11-0654-4c25-b51a-dd46840a0201)


```
apt install -y mariadb-*
```
```
docker volume create dbvolume
```
```
docker-compose -f wiki.yml up -d 
```
Результат должен быть таким

![изображение](https://github.com/user-attachments/assets/6fc7bea3-1449-45fe-a6a7-d22d3d26a048)

## HQ-CLI
Терминал >> su

```
nano /etc/hosts
```
```
127.0.0.1        localhost.localdomain localhost
::1     localhost6.localdomain localhost6
192.168.200.2    mediawiki.au-team.irpo mediawiki
192.168.200.2    wiki.au-team.irpo wiki
192.168.100.2    moodle.au-team.irpo moodle
```

![изображение](https://github.com/user-attachments/assets/1c85a850-83b5-4482-a78f-1fc71ebc4af5)


Открываем Fitefox, пишем эту ссылку:
```
http://mediawiki.au-team.irpo:8080/
```

![изображение](https://github.com/user-attachments/assets/d039af2a-274f-4fbd-aefd-10388b3d06fb)

![изображение](https://github.com/user-attachments/assets/be0811ee-b944-4d06-bee6-653d95028ed7)

![изображение](https://github.com/user-attachments/assets/2e268332-8d14-4f5a-bab3-14cbcf870db0)

Вводим следующие данные. Пароль – WikiP@ssw0rd

![изображение](https://github.com/user-attachments/assets/0a2c0e9a-54a8-47fd-8750-5de1cc86d603)

![изображение](https://github.com/user-attachments/assets/d9d2c048-d03c-4863-b45e-16d1ca6e42da)

Далее идет 1 страница, но разделенная на 2 скрина. Пароль – WikiP@ssw0rd . Ну и в конце жмем далее

![изображение](https://github.com/user-attachments/assets/14d4a768-2b08-4a98-aab0-76c41cbe066e)

![изображение](https://github.com/user-attachments/assets/4cedf820-6945-43f9-b161-7ef67d4ecbb8)

Жмем далее

![изображение](https://github.com/user-attachments/assets/1055ebe8-2e47-455f-a29d-0a44aa4f3ae2)

![изображение](https://github.com/user-attachments/assets/92be90bd-130b-4b11-b93e-273012cb8870)

Готово. А также качается файл

![изображение](https://github.com/user-attachments/assets/91346b89-d679-40af-bd12-79f4e9e665e4)

Чтобы посмотреть, куда он качается, заходим в загрузку Мазилы и жмем на папочку. Выйдет примерно это

![изображение](https://github.com/user-attachments/assets/b43780b5-6644-42f1-8109-41a8ad560cbb)

Меняем порт на 22 на HQ-CLI, если он до этого был сменен и закомменчиваем наши настройки, если они тоже были:

Терминал >> su 

```
nano /etc/openssh/sshd_config 
```

![изображение](https://github.com/user-attachments/assets/f2103323-4583-42f4-9bb2-ed769b39d39d)

![изображение](https://github.com/user-attachments/assets/50ec267e-8a32-4afc-9b4c-c78a017dc167)

```
systemctl restart sshd
```


## BR-SRV
Перекидываем файл с HQ-CLI на BR-SRV
```
scp administrator@hq-cli.au-team.irpo:/home/AU-TEAM.IRPO/administrator/Downloads/LocalSettings.php ./
```
Результат должен выглядеть так

![изображение](https://github.com/user-attachments/assets/86d0a188-171c-445f-8869-7ccb68ba95d2)

```
nano ~/wiki.yml
```
Расскоменчиваем строку с LocalSettings.php

![изображение](https://github.com/user-attachments/assets/f90e4eec-9c55-4016-a1eb-cfc2ceeace1c)

Перезапускаем нашу вики

```
docker-compose -f wiki.yml stop
```
```
docker-compose -f wiki.yml up -d 
```
Результат должен быть таким

![изображение](https://github.com/user-attachments/assets/af867bf7-a7b5-4225-8360-ffbeed38b9fd)

## HQ-CLI
Заходим в Мозиле на следующий сайт
```
http://wiki.au-team.irpo:8080/
```
Жмакаем на войти

![изображение](https://github.com/user-attachments/assets/6ba4510d-346b-4d1b-92a5-5dbf915fe479)

Входим по данным:
имя учетной записи – admin 
пароль – WikiP@ssw0rd

![изображение](https://github.com/user-attachments/assets/ac3d75d7-0f4e-4ddc-877e-910b0d80ad94)

Успех ли?
Надеюсь

![изображение](https://github.com/user-attachments/assets/e943245c-3a49-43a7-8edc-3fa9a31db408)

Если нет то Хоспаде куда я жмав


# 6. Меняем NFT(ables)
## BR-RTR 
```
nano /etc/nftables.conf
```
```
chain prerouting {
                type nat hook prerouting priority filter; policy accept
                ip daddr 172.16.50.2 tcp dport 3015 dnat ip to 192.168.200.2:3015
                ip daddr 172.16.50.2 tcp dport 80 dnat ip to 192.168.200.2:8080
        }
```



![image](https://github.com/user-attachments/assets/24ee9960-7db3-4f7c-910c-09e347146022)

```
systemctl restart nftables
```

## HQ-RTR 
```
nano /etc/nftables.conf
```
```
    chain prerouting {
                type nat hook prerouting priority filter; policy accept
                ip daddr 172.16.40.2 tcp dport 3015 dnat ip to 192.168.100.2:3015
                ip daddr 172.16.40.2 tcp dport 80 dnat ip to 192.168.100.2:80
        }
```


![image](https://github.com/user-attachments/assets/340b9f89-783e-4815-8655-fb0fc066acce)

```
systemctl restart nftables
```

# 7. APACHE

## HQ-SRV

!!ATTENTION!! сделайте снэпшот на всякий слусай !!ATTENTION!!

```
apt update && apt install -y apache*
```
```
apt install -y php php8.2 php-curl php-zip php-xml libapache2-mod-php php-mysql php-mbstring php-gd php-intl php-soap
```
```
apt install -y mariadb-* -y
```
Далее необходимо поменять 1000 на 5000 в php.ini . Поскольку, если сделать это позже, то ничего не запуститься.
```
nano /etc/php/8.2/apache2/php.ini
```
Долго листаем вниз, ищем слова Muscellaneous и Resource Limits в рамочках. И раскоменчиваем и меняем строку max_input_vars = 1000 на max_input_vars = 5000 
Либо в файле жмакаем ctrl+q и пишем max_input_vars = 1000 и умный nano сам все находит.

![изображение](https://github.com/user-attachments/assets/15892a9f-7d99-49e6-8453-f1845e1a54b9)

Выходим и сохраняемся из файла

```
systemctl restart apache2
```
Добавляем в автозагрузку проги:
```
systemctl enable --now mariadb
```
```
systemctl enable --now apache2
```
Создаем Базу данных: (если ошибетесь хоть где-то в sql, можно сразу же ливать с экзамена) (СОСАТ)
```
mysql
```
```
> CREATE DATABASE moodledb DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```
```
> CREATE USER 'moodle'@'localhost' IDENTIFIED BY 'P@ssw0rd';
```
```
> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* TO 'moodle'@'localhost';
```
```
> EXIT;
```
Если вдруг при вводе данных параметров базы данных будет вылазить ошибка – данной базы данных не существует, данному пользователю не даны права на создание базы данных, то удаляем их и создаем заново:
```
mysql
```
```
>DROP DATABASE moodledb;
```
```
>DROP USER 'moodle'@'localhost';
```
Устанавливаем Git:
```
apt install -y git
```

> Должен был быть установлен в рекомендациях

```
git clone git://git.moodle.org/moodle.git
```

> Должен был быть установлен в рекомендациях

```
cd moodle
```
```
git branch –a
```

![изображение](https://github.com/user-attachments/assets/7bf47c08-9387-45da-9c73-8d1047106c9f)

```
git branch --track MOODLE_403_STABLE origin/MOODLE_403_STABLE`
```
Проверяем эту хрень
```
git checkout MOODLE_403_STABLE
```

![изображение](https://github.com/user-attachments/assets/8d49a7e9-73fb-4c67-9b46-7a1f49507f89)

Дальше много командочек, в которых легко ошибиться (Если ошиблись ливайте с экза)
```
cd ..
```
```
cp -R moodle /var/www/html/
```
```
mkdir /var/moodledata
```
```
chown -R www-data /var/moodledata
```
```
chmod -R 777 /var/moodledata
```
```
chmod -R 0755 /var/www/html/moodle
```
```
chown -R www-data:www-data /var/www/html/moodle
```

![изображение](https://github.com/user-attachments/assets/1ce9cd7c-5597-4945-889e-bc1a97b55e32)

Пишем конфигурационный файл apach’а 
```
nano /etc/apache2/sites-available/moodle.conf
```
```
<VirtualHost *:80>
        ServerName au-team.irpo
        ServerAlias moodle.au-team.irpo
        DocumentRoot /var/www/html/moodle
        <Directory "/var/www/html/moodle">
                AllowOverride All
                Options -Indexes +FollowSymLinks
        </Directory>
</VirtualHost>
```

**_!!ATTENTION!! данный конфиг апаша нужно отобразить в отчете !!ATTENTION!!_**

![изображение](https://github.com/user-attachments/assets/7a5bcceb-8d61-436e-9eaf-a5fe85f43998)

**_!!ATTENTION!! данный конфиг апаша нужно отобразить в отчете !!ATTENTION!!_**

Далее создаем символьную ссылку (НЕ зигольную символику)
```
ln -s /etc/apache2/sites-available/moodle.conf /etc/apache2/sites-enabled/
```

Проверяем 
```
apachectl configtest
```

![изображение](https://github.com/user-attachments/assets/6d152285-21fb-42a0-8210-19ffffebbc75)

## HQ-CLI
Заходим по ссылке
```
http://moodle.au-team.irpo/moodle
```
Выбираем язык

![изображение](https://github.com/user-attachments/assets/12151f58-260d-44fa-9c7a-5cf012f75525)

Заполняем таким образом

![изображение](https://github.com/user-attachments/assets/4b1001c8-6f0d-44e0-82e7-80beb3642d9c)

Родная 

![изображение](https://github.com/user-attachments/assets/176b7935-6379-4abe-8816-be76b25358fb)

Заполняем так

**_!!ATTENTION!! данный скрин параметров БД нужно отобразить в отчете !!ATTENTION!!_**

![изображение](https://github.com/user-attachments/assets/803f6037-f77c-47c5-84d2-c46be4b20757)

**_!!ATTENTION!! данный скрин параметров БД нужно отобразить в отчете !!ATTENTION!!_**

Продолжаем

![изображение](https://github.com/user-attachments/assets/61c0ed33-08cd-4e1d-8bfe-9ea4137ffb70)

Все хорошо, продолжаем

![изображение](https://github.com/user-attachments/assets/4fed210b-fa03-4b06-b74e-79ca6a81ec73)

После этого идет довольно долгая установка. По итогу, жмем продолжить

![изображение](https://github.com/user-attachments/assets/b2009acf-2cdb-483a-89e5-1b13a11a06f9)

В конце нужно обновить информацию в профиле. Снизу одна страница разделена на 2 скриншота.

**_!!ATTENTION!! данный скрин сведений о пользователе нужно отобразить в отчете !!ATTENTION!!_**

![изображение](https://github.com/user-attachments/assets/fc5a3c56-5607-4be1-b31c-b40856a71c95)

**_!!ATTENTION!! данный скрин сведений о пользователе нужно отобразить в отчете !!ATTENTION!!_**

![изображение](https://github.com/user-attachments/assets/52ce8b5a-c86a-49b3-8351-8fa64ddc7597)

Далее настраиваем главную страницу, также одну страницу разделил на 2 скриншота. И жмакаем сохранить изменения

![изображение](https://github.com/user-attachments/assets/b6c3b1e1-1dab-485f-8e9e-b418e47124bb)

![изображение](https://github.com/user-attachments/assets/a00b1c9e-f764-4e2a-ba06-452be643e50f)

Все

# 8. NGINX 
## HQ-RTR
```
apt install nginx -y
```
Запускаем и активируем nginx

```
systemctl start nginx
```
```
systemctl enable nginx
```
Если Курл будет работать:
```
apt install dos2unix -y
```
```
cd /etc/nginx/sites-available
```
```
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/reverse-proxy.conf
```
И проверяем

Создаем и заполняем конфиг
```
nano /etc/nginx/sites-available/reverse-proxy.conf
```
```
#proxy moodle.au-team.irpo
server {
        listen 80;
        server_name moodle.au-team.irpo;

        location / {
                proxy_pass http://moodle.au-team.irpo;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwrded-for $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
        }
}
#proxy wiki.au-team.irpo
server {
        listen 8080;
        server_name wiki.au-team.irpo;

        location / {
                proxy_pass http://wiki.au-team.irpo;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwrded-for $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
        }
}
```

![изображение](https://github.com/user-attachments/assets/fc781cea-f4cf-4b4b-8be0-b9daa9735273)

Опять символьная ссылка
```
ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/
```
Проверяем 
```
nginx -t
```

![изображение](https://github.com/user-attachments/assets/4d8b3383-150a-43d2-b96d-a317dfccfae5)

Перезагружаем nginx для применения изменений
```
systemctl reload nginx
```

# 9. Яндекс браузер

## HQ-CLI

Терминал >> su
```
apt-get install -y yandex-browser-stable
```

**_!!ATTENTION!! данный скрин установки Ябраузер нужно отобразить в отчете !!ATTENTION!!_**

![image](https://github.com/user-attachments/assets/3cea68d7-545d-417b-b1d4-1ee37f0a3529)

**_!!ATTENTION!! данный скрин установки Ябраузер нужно отобразить в отчете !!ATTENTION!!_**



**_!!ATTENTION!! данный скрин показания Ябраузера нужно отобразить в отчете !!ATTENTION!!_**

![изображение](https://github.com/user-attachments/assets/ad93f6e0-fbc8-405a-ab4f-0097d7b7d42d)

**_!!ATTENTION!! данный скрин показания Ябраузера нужно отобразить в отчете !!ATTENTION!!_**




# ФИКС SSH
## HQ-SRV, BR-SRV 
```
nano /etc/ssh/sshd_config
```
Меняем все в конфиге, как должно быть 

![image](https://github.com/user-attachments/assets/1313d627-fb0a-4480-84f1-cd2126178ab3)

![изображение](https://github.com/user-attachments/assets/345c7259-ae13-4d62-b13c-974d050f774a)

```
systemctl restart sshd
```

## BR-SRV
Ну и проверяем весь ssh с помощь ansible
```
ansible all -m ping
```
После такого должно быть все так

![изображение](https://github.com/user-attachments/assets/c1c3ea67-658f-4317-a0b9-98e6f6e41509)

Если что-то не зеленое, на тех машинах где красное проверяем конфиг ssh, а также конфиг ansible на br-srv и получили ли машины ключи

