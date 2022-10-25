## 1) Connexion à l'interface web de vCenter

Pour se connecter à vCenter, il faut tout d'abord activer le vpn. Pour se faire nous devons cliquer sur l'icone open vpn et rentrer les identifiants de connexion. 
![image](https://user-images.githubusercontent.com/75644069/197733377-13d6a1df-8fdb-4b25-896a-7cff1cb02dc6.png)
![image](https://user-images.githubusercontent.com/75644069/197734005-94ccb34e-d12e-4802-8b5e-e0ca65c0ee84.png)
![image](https://user-images.githubusercontent.com/75644069/197734120-e9ffbdbd-2151-47db-a7cf-41254090abc5.png)

Il faut ensuite se rendre à l'adresse "https://vcenter.ephec-ti.lab" et y rentrer les mêmes identifiants que pour le VPN.

## 2) Installer des ESX

Ensuite nous devons installer deux ESX par groupe. Ces ESX doivent être installer avec l'iso situé sur la banque de données vsanDataStore.
![image](https://user-images.githubusercontent.com/75644069/197737321-93a925f7-ebd1-4efb-bcef-b21de320f498.png)

La convention de nommage doit être : "ESX-<#demi-classe>.<# groupe>-<#ESX (1 ou 2)>"

Les différentes options qui doivent être choisies lors de la création des ESX sont : 
* le port group Infrastructure
* le dossier 'Students'

![image](https://user-images.githubusercontent.com/75644069/197737861-8b5f9028-031e-4544-8a87-5aed40deface.png)

* le cluster infra-Stu

![image](https://user-images.githubusercontent.com/75644069/197738450-be1eaf94-a324-4ed4-b75f-47728af3d321.png)

* le datastore vsanDatastore

![image](https://user-images.githubusercontent.com/75644069/197738657-65e10184-0b3d-4d0d-80ef-200213d99605.png)

* compatibilité avec les hôtes de l'environnement

![image](https://user-images.githubusercontent.com/75644069/197744635-3be024de-6080-47d9-9110-676ae8796520.png)

* le système d'exploitation de la machine virtuelle

![image](https://user-images.githubusercontent.com/75644069/197744657-624c43f5-c06a-44bc-ac28-e7638cacd025.png)

## 3) Modifier les paramètres réseaux

Via la console, les paramètres réseaux doivent être changés afin qu'ils soient configurés avec la bonne configuration réseau :  
* l'adresse Ip fournie dans le fichier “Adressage ESX”
* Le masque est 255.255.255.0
* La gateway est 10.128.2.1

![image](https://user-images.githubusercontent.com/75644069/197741241-1508744f-dbaf-48cb-80b4-8a26efc93027.png)

Pour tester la connectivité, on peut faire un ping vers la gateway.

## 4) Créer un cluster

Dans notre datacenter attribué, nous devons créer notre cluster. Pour ce faire, il suffit de faire clique droit et "créer un cluster". 
La convention de nommage doit être : "cluster-<# demi-classe>.<# groupe>"

Les options suivantes doivent être activées pour la suite des labos : 
* vSphere DRS
* vSphere HA
![image](https://user-images.githubusercontent.com/75644069/197742220-49b0a706-7097-4af4-8464-e111d5450ed0.png)
![image](https://user-images.githubusercontent.com/75644069/197742458-230a55ab-13e1-4fd4-b969-c7e117811b07.png)

## 5) Ajouter les ESX dans le cluster

Il faut ensuite ajouter les ESX dans le cluster. Il faut sélectionner "ajouter un hôte" et rentrer les bonnes informations.
![image](https://user-images.githubusercontent.com/75644069/197742935-5b48f280-ea49-4e6d-8efd-3d0dacf84357.png)

C'est possible qu'une alerte de sécurité soit déclenchée. Il suffit de l'ignorer.
![image](https://user-images.githubusercontent.com/75644069/197743281-76a63f46-4dfb-422e-8319-1d7e631b24ef.png)

On peut ensuite valider l'ajout de l'ESX.
![image](https://user-images.githubusercontent.com/75644069/197743363-067d0291-e26b-422f-867d-c9b352132ddb.png)

Il faut refaire de même pour le deuxième ESX. 


## Questions : 

1. Quelle est la différence entre le clone de machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisé dans ce cas

* Un clone d’une machine virtuelle est une copie exacte de cette dernière qui fonctionne indépendamment. 
* Un template d’une machine virtuelle est une image de la VM mais qui ne fonctionne pas indépendamment de cette dernière.

Les techniques sont similaires mais ne sont pas utilisées dans les mêmes situations. Les clones, étant donné qu’elles sont totalement indépendantes de leur machine parente, vont être utilisées pour des tâches comme des tests pour ne pas influencé la machine parente. Les templates, quant à eux, vont être utilisés pour déployés d’autres machines virtuelles en grande quantité.


2. Qu'est ce que les fonctionnalités DRS et HA que vous avez activé. Ces deux
fonctions dépendent de vMotion, de quoi s'agit il?

* DRS (Distributed Ressource Scheduler) : système de déplacement proactif des machines (il déplace les machines virtuelles pour que les hôtes soient à 50% d'utilisation chacun)
* HA (High Availability) : Moyen qui si un hôte (ESXi) se shut down, toutes les machines virtuelles vont être déplacées vers le 2ième hôte
* VMotion permet de transférer une machine virtuelle fonctionnelle sur un ESXi vers un autre ESXi sans interrompre son fonctionnement

## Source : 

HA : https://www.vmware.com/products/vsphere/high-availability.html

DRS : https://docs.ovh.com/fr/private-cloud/vmware-drs-distributed-ressource-scheduler-new/

VMotion : http://www-igm.univ-mlv.fr/~dr/XPOSE2010/Virtualisation_concepts_et_comparaison/vmotion.html#:~:text=VMotion%20est%20un%20service%20qui,sans%20aucune%20interruption%20de%20service.

Clone : 

* https://docs.vmware.com/fr/VMware-vSphere/7.0/com.vmware.vsphere.vm_admin.doc/GUID-1E185A80-0B97-4B46-A32B-3EF8F309BEED.html
* https://www.malekal.com/virtualbox-cloner-une-machine-virtuelle/

Template : 

* https://www.ibm.com/docs/en/spfve/8.1.0?topic=vms-vm-templates-vapps-in-vsphere-environment
* https://www.techtarget.com/searchvmware/definition/VMware-template
