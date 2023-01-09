
# Introduction :

Dans ce laboratoire, nous allons installés SNMP et utilisés ses fonctionnalités de base. Nous allons également installer un serveur LibreNMS. Une infrastructure ESXI doit déjà être au préalablement configurée et fonctionnelle. 

# SNMP (Simple Network Management Protocol): 

## Installer SNMP :  

Un mot de passe peut être demandé afin d'utiliser sudo.
Pour ce faire, ouvrez une invite de commande et écrivez les commandes suivantes : 

* sudo yum install net-snmp net-snmp-utils 


![image](https://user-images.githubusercontent.com/75644069/210250087-b9cb6cbe-913a-439d-96f9-4797f9dcbf5d.png)


* systemctl enable snmpd


![image](https://user-images.githubusercontent.com/75644069/210250217-c42d9ccb-7b98-436a-a311-107c4814983d.png)


SNMP est maintenant installé et activé.

## Récupérer des informations sur un device grâce à SNMP

Pour ce faire, nous allons utiliser les commandes : snmpwalk et snmpget.

### Récupérer le modèle et déduire le type de device: 

* snmpget -v2c -c public 10.0.0.201 SNMPv2-MIB::sysDescr.0


![image](https://user-images.githubusercontent.com/75644069/210250872-2a66cce7-e0d0-4f55-8dc3-6cd74bb86fc8.png)


Cette commande permet de récupérer le modèle de l'hôte et ainsi déduire le type de device.

### Récupérer la personne de contact : 

* snmpget -v2c -c public 10.0.0.201 SNMPv2-MIB:sysContact.0 


![image](https://user-images.githubusercontent.com/75644069/210252081-2ef33c73-e7e3-4d1b-bb25-fb98f7289878.png)


### Récupérer l'emplacement : 

* snmpget -v2c -c public 10.0.0.201 SNMPv2-MIB:sysLocation.0 


![image](https://user-images.githubusercontent.com/75644069/210252212-d8253cfc-425d-42f3-ae22-609a6bcfabb0.png)


### Récupérer le nombre de PSU (Power Supply Unit)

Cette information doit être déduite grâce au modèle de l'hôte.

# LibreNMS : 

Il existe plusieurs manières d'installer LibreNMS: 

* En installant les packages sur une distribution Linux :
> * Ubuntu
> * Centos
> * Debian 
* En déployant un container docker sur un serveur docker Linux
* En déployant un OVA sur l’infrastructure au moyen de packer.io 

Nous avons choisis la première option, nous allons l'installer sur Centos.

## Installation via Centos8 Apache : 

Pour installer LibreNMS, tapez les commandes suivantes sur un serveur linux.

* ####  dnf -y install epel-release
* #### dnf -y install dnf-utils http://rpms.remirepo.net/enterprise/remi-release-8.rpm
* #### dnf module reset php
* #### dnf module enable php:remi-8.1
* #### dnf install bash-completion cronie fping git httpd ImageMagick mariadb-server mtr net-snmp net-snmp-utils nmap php-fpm php-cli php-common php-curl php-gd php-gmp php-json php-mbstring php-process php-snmp php-xml php-zip php-mysqlnd python3 python3-PyMySQL python3-redis python3-memcached python3-pip python3-systemd rrdtool unzip gcc python3-devel

### Ajouter l'utilisateur libreNMS : 

* #### useradd librenms -d /opt/librenms -M -r -s "$(which bash)"

### Télécharger libreNMS : 

* #### cd /opt
* #### git clone https://github.com/librenms/librenms.git

### Ajuster les permissions : 

* #### chown -R librenms:librenms /opt/librenms
* #### chmod 771 /opt/librenms
* #### setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
* #### setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/

### Installer les dépendances  PHP : 

* #### su - librenms
* #### ./scripts/composer_wrapper.php install --no-dev
* #### exit

## MariaDB : 

### Configuration de MariaDB
* #### nano /etc/my.cnf.d/mariadb-server.cnf
* #### innodb_file_per_table=1
* #### lower_case_table_names=0
* #### systemctl enable mariadb
* #### systemctl restart mariadb
* #### mysql -u root

### Création de la base de données MariaDB : 
* #### CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
* #### CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
* #### GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
* #### FLUSH PRIVILEGES;
* #### exit

***

## Configurer PHP :


* #### cp /etc/php-fpm.d/www.conf /etc/php-fpm.d/librenms.conf
* #### nano /etc/php-fpm.d/librenms.conf
=> Changer [www] en [librenms] 
=> Changer user et group en "librenms"

=> Changer listen en un nom unique:
* listen = /run/php-fpm-librenms.sock

## Configurer le web server :

### Création du fichier de conf libreNMS

* #### nano /etc/httpd/conf.d/librenms.conf

### Configuration du ficher de conf libreNMS:

```
<VirtualHost *:80>
  DocumentRoot /opt/librenms/html/
  ServerName  10.128.3.220

  AllowEncodedSlashes NoDecode
  <Directory "/opt/librenms/html/">
    Require all granted
    AllowOverride All
    Options FollowSymLinks MultiViews
  </Directory>

  # Enable http authorization headers
  <IfModule setenvif_module>
    SetEnvIfNoCase ^Authorization$ "(.+)" HTTP_AUTHORIZATION=$1
  </IfModule>

  <FilesMatch ".+\.php$">
    SetHandler "proxy:unix:/run/php-fpm-librenms.sock|fcgi://localhost"
  </FilesMatch>
</VirtualHost>
``` 

* #### systemctl enable --now httpd
* #### systemctl enable --now php-fpm

## SELinux 

### Install la policy tool de SELinux

* #### dnf install policycoreutils-python-utils

## Configurer le context nécessaire à librenms

* #### semanage fcontext -a -t httpd_sys_content_t '/opt/librenms/html(/.*)?'
* #### semanage fcontext -a -t httpd_sys_rw_content_t '/opt/librenms/(rrd|storage)(/.*)?'
* #### semanage fcontext -a -t httpd_log_t "/opt/librenms/logs(/.*)?"
* #### semanage fcontext -a -t bin_t '/opt/librenms/librenms-service.py'
* #### restorecon -RFvv /opt/librenms
* #### setsebool -P httpd_can_sendmail=1
* #### setsebool -P httpd_execmem 1
* #### chcon -t httpd_sys_rw_content_t /opt/librenms/.env

## Autoriser Fping

### Créer un fichier http_fping.tt n'importe où vu qu'il va être supprimé par la suite : 

```
module http_fping 1.0;

require {
type httpd_t;
class capability net_raw;
class rawip_socket { getopt create setopt write read };
}

#============= httpd_t ==============
allow httpd_t self:capability net_raw;
allow httpd_t self:rawip_socket { getopt create setopt write read };
```

### Lancer ces commandes :

* #### checkmodule -M -m -o http_fping.mod http_fping.tt
* #### semodule_package -o http_fping.pp -m http_fping.mod
* #### semodule -i http_fping.pp

## Autoriser l'accès à travers le firewall

* #### firewall-cmd --zone public --add-service http --add-service https
* #### firewall-cmd --permanent --zone public --add-service http --add-service https

## Activer la completion lnms commande

* #### ln -s /opt/librenms/lnms /usr/bin/lnms
* #### cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/

## Configurer snmpd

* #### cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
* #### nano /etc/snmp/snmpd.conf

=> changer "RANDOMSTRINGGOESHERE" pour mettre un string de communauté 

### Activer snmpd 

* #### curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
* #### chmod +x /usr/bin/distro
* #### systemctl enable snmpd
* #### systemctl restart snmpd

## Cron job (Tâche planifiée)

* #### cp /opt/librenms/librenms.nonroot.cron /etc/cron.d/librenms

## Copier la config logrotate

* #### cp /opt/librenms/misc/librenms.logrotate /etc/logrotate.d/librenms
 
## Créer un User Admin et finaliser l'installation : 


### Pre-install checks : 
Laisser par défaut.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210256988-c2a58d15-a274-4d2b-93c4-a3253a21c8ec.png)

</details>

### Configurer la database : 

Laisser tout par défaut et rentrer le mot de passe précédemment créé dans les fichiers de config.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210256992-ea486786-5041-40e4-bc72-d4424cd72d65.png)
![image](https://user-images.githubusercontent.com/75644069/210257339-66d3907b-411d-4f9b-b277-2f95575f84de.png)

</details>

### Créer un User Admin : 
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210256964-80c7fd7e-ad44-4ece-b66b-153bd8882877.png)

</details>

### Finaliser la configuration
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210256998-930250ca-2581-4f93-b19e-a3655ce6745f.png)
![image](https://user-images.githubusercontent.com/75644069/210257003-b67a21d9-d200-4288-bfc6-c8ab950fdc86.png)

</details>

## Ajoutez l’hôte 10.0.0.201 comme hôte monitoré

Allez sur le bouton "device" et cliquez sur le bouton "Add device".

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210257746-d679081d-6a9b-44f9-996d-9fef451dfd7c.png)

</details>

Pour ajouter l'hôte, utilisez la configuration suivante : 

* Adresse ip 10.0.0.201
* SNMP : ON
* SNMP version : v2c, port, UDP
* Port association mode : ifindex
* community : public 

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210258002-52cc6b14-8eba-450e-9b83-2f80af994fd6.png)

</details>

## Configurez une alerte 

Cette allerte se déclenchera lorsque la mémoire vive de ce device est à plus de 60% pendant au moins 1 minutes.

Pour ce faire, aller sur le bouton "Alerts" et cliquer sur "Alert rules". 
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210258111-b229c43e-cf2e-48a5-85dc-b881f4f4ba7c.png)

</details>

Ensuite, cliquer sur create a new rule. 
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210258141-0e3d1c7a-3c34-4ecd-8bd9-b3cdb9533df8.png)

</details>

Configurer l'alert de la manière suivante : 

* Cliquer sur "Add rule" et choisir les options suivantes : 
> * mempools.mempool_perc 
> * greater
> * 60
* Inteval : vide
* Match devices, groups and location list : 10.0.0.201 

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210258665-7684aa4c-24a6-466a-b339-6010d8dad1ab.png)

</details>

Activez ensuite la rule.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210258688-f45a62fb-9f1e-4f80-a76f-39f8b67df9b5.png)

</details>

## Problèmes rencontrés : 

### 1) Site internet de configuration inaccessible : 

Dans le fichier de configuration "/etc/httpd/conf.d/librenms.conf", nous avions laissé le server name par défaut (libreNMS.example.com). Pour résoudre le problème, nous avons du changer le serveur name par l'adresse ip de la VM.

### 2) Timezone de la base de données MariaDB et du site de configuration différentes : 

Nous avions laissé la timezone du site internet en UTC (par défaut), alors que MariaDB était en UTC +1. On a donc changé la timezone du site dans le fichier de configuration "/etc/php.ini" en ajoutant << timedatectl set-timezone "Europe/Brussels" >> dans le bracket "date".
 
# Approfondissement

### Produisez une synthèse des concepts liés SNMP en particulier
## ● OID et MIB : 

OID (Object Identifier) fait partie de la MIB, cela désigne une adresse servant à différencier les devices dans la MIB. Chaque OID est différent et réfère à une seule caractéristique


MIB : Une MIB (management information base) est un ensemble d'informations structuré sur une entité réseau. Ces informations peuvent être récupérées, ou parfois modifiées, par un protocole comme SNMP.


## ● Authentification et community : 

Une chaîne de caractères "community" SNMP est User ID/mot de passe qui autorise l'accès à un routeur, ou autre devices.

Il existe trois type de string community : 
- Read-only : permet l'accès des données de type read-only
- Read-write : permet l'accès et la modification des données
- SNMP trap : permet l'utilisation de SNMP traps
La chaîen de caractères "community" SNMP en'est utilisée que par les protocoles SNMPv1, SNMPv2. C'est devenu obsolète avec SNMPv3 car cette version de SNMP utilise une clé de cryptage.

L'authentification sous SNMP a changé entre SNMPv1/v2 et SNMPv3. Initialement, elle se faisait que sur base de la string community. C'est problématique car cela signifie qu'il n'y a pas de chiffrement lors de l'authentification. SNMPv3, quant à lui utilise une clé de cryptage ce qui rend le tout plus sécurisé. 

## ● Les apports de SNMPv3 : 


SNMPv3 apporte de la sécurité en plus par rapport en SNMPv2. En effet, il y a eu des améliorations apportées au modèle de sécurité et de configuration à distance.

Nous avons de la cryptographie supplémentaire en SNMPv3. Il remplace le partage des mots de passe en texte clair.

SNMPv2 est maintenant considérer comme obsolète, remplacé par SNMPv3


## ● SNMP Traps : 

C'est un monitoring passif. L'appareil envoie un message suite à un évènement à l'outil de monitoring. Il est utilisé pour des évènements spécifiques tel que des panne matériel, changement de statu pour un équipement réseau (câble débranché par exemple)

# Sources : 

### 1) 

https://www.cisco.com/c/en/us/support/switches/catalyst-2960-series-switches/series.html

### 2) 

https://docs.librenms.org/Installation/Install-LibreNMS/

### 3) 

https://microage.com/wp-content/uploads/2016/02/Cisco-Catalyst-2960-X-Series-Switches-Data-Sheet-1.pdf


### 4)

MIB : https://fr.wikipedia.org/wiki/Management_information_base


### 5) 

OID : https://www.dpstele.com/snmp/what-does-oid-network-elements.php


### 6) 

SNMPv3 : https://waytolearnx.com/2017/12/difference-entre-snmp-v2-et-v3.html

### 7) 

Community : 
* https://www.paessler.com/whatisansnmpcommunitystring

* https://www.dnsstuff.com/snmp-community-string#what-is-an-snmp-community-string

Authentification : 

* https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.monitoring.doc/GUID-80F57452-2676-45B8-8FD9-3C8DA8A81E99.html
