# Configuration de l'accès openVPN
## Installer openVPN
Pour ce faire, il suffit d'aller sur le site internet d'openVPN et de le télécharger.

## Configurer la connexion openVPN vers le labo
Pour configurer la connexion openVPN vers le labo nous devons disposer d'un client openVPN, d'un fichier de configuration, d'identifiants openVPN et d'identifiants ESXi. Il faut ensuite charger le fichier de configuration dans le client openVPN. Ensuite nous devons nous connecter grâce aux identifiants reçu en cours. 

Pour vérifier les manipulations précédentes, on peut aller naviguer sur l'adresse ip suivante 10.128.1.13. Si tout a été fait correctement, on a accès à une page de login ESXi.

# Installation ESXi

ESXi est un hyperviseur, c'est à dire  que c'est une entre le hardware et une machine virtuelle. Il permet à plusieurs machines virtuelles de travailler en même temps avec le même système.

## Installer un hyperviseur vmware ESXi 
Afin d'installer l'hyperviseur vmware ESXi, nous avons besoin d'un fichier ISO ESXi. Nous devions le télécharger via le dossier cours-profs qui n'était pas accessible. C'est pourquoi nous avons reçu une clé USB contenant le fichier.

Une fois l'iso téléchargé, nous devons le lancé sur une machine virtuelle (attention à mettre un espace disque assez grand). 

Une fois la vm lancée, elle charge l'installateur de l'ESXi. Il y a différentes pages qui vont s'afficher pour configurer l'ESXi : 
* choisir un disque disponible pour l'installation
![image](https://user-images.githubusercontent.com/75644069/195021857-529de9d5-f69a-49b5-9783-349cb007a5c5.png)

* choisir la langue du clavier
* choisir un mot de passe root

Une fois ces étapes finies, on peut confirmer l'installation et redémarrer la VM.
![image](https://user-images.githubusercontent.com/75644069/195022078-5592bc16-cede-449b-9c2e-86d9bab50b46.png)

Une fois le redémarrage fait, cette page s'affiche avec une adresse IP permettant gérer des VMs.
![image](https://user-images.githubusercontent.com/75644069/195018015-e2377847-70f6-4224-b69b-831c418a616e.png)

# Configuration des VMs
## Accéder au vmware de l'ESXi

Pour accéder au vmware de l'ESXi, nous de vons nous rendre à l'adresse IP indiquée sur la page du point précédent et s'y connecter.
![image](https://user-images.githubusercontent.com/75644069/195023543-ed1a6921-ccca-44e8-9657-cff6d9fcccf5.png)


## Créer deux machines virtuelles
Nous avons besoin de deux machines virtuelles. Pour les créer il faut se rendre sur l'onglet "Machines virtuelles" et ensuite cliquer sur "Créer/Enregistrer un machine virtuelle". 
![image](https://user-images.githubusercontent.com/75644069/195023643-7f9b19eb-fa4d-410a-a28e-d90776b6a635.png)

On a après accès à une page sur laquelle il faut indiquer un nom, un OS (linux) et un disque dur.

## Installer deux VMs Centos 7 sur l'hyperviseur
On doit ensuite lancer les machines virtuelles afin d'y installer centos 7.
![image](https://user-images.githubusercontent.com/75644069/195038010-72fcf438-6560-4786-8637-1da6e4ab93d9.png)


## Installation des packages requis
Nous avons besoin d'un VM servant de client et d'une VM servant de serveur. Pour définir quelle machine va servir de client et quelle machine va servir de serveur, on doit installer des packages. Les packages à installer sur le client sont net-tools, bind-utils, traceroute, nano. Pour le serveur on doit ces mêmes packages mais aussi le package apache.

## Configurer le vswitch
La configuration du vswitch se fait depuis l'onglet Mise en réseau puis via "Ajouter un groupe de ports". Il suffit ensuite de configurer les ports avec un nom et un ID. Il faut ensuite compléter les configurations des vms avec le nom de leur port respectif.

## Ajout d'une troisième vm
Nous avons maintenant besoin d'une troisième vm servant de routeur. La configuration est la même que les vm précédentes. Afin que cette vm serve de routeur, la configuration réseau doit être la suivante : on doit lui laisser son port relier à internet, lui ajouter un adaptateur réseau dans le vlan 10 (vlan de la vm client) et un adaptateur réseau dans le vlan 20 (vlan de la vm serveur). Cette configuration permettra à cette troisième vm de faire le lien entre les deux vms et internet.