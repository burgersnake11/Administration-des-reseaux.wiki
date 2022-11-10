# Désactivation du HA et du DRS

HA et DRS avait été précédemment activé dans les options du cluster. Cependant nous devons les désactivés étant donné que nous n'allons pas immédiatement les utiliser.

Pour ce faire nous devons aller dans les options du cluster et désactiver vSphere DRS et vSphere HA.

![image](https://user-images.githubusercontent.com/75644069/201137395-4e0552ca-ba80-445b-b740-170a8607c68e.png)
![image](https://user-images.githubusercontent.com/75644069/201137511-c2a1392d-c093-4f3a-80c4-0edced8b8495.png)


# Créez vos lun iSCSI

TrueNas est déjà installé et configuré.


## 1. Se connecter à l'interface TrueNas

Pour se faire nous devons suivre le lien suvant : " https://truenas.ephec-ti.labo" et se connecter avec nos informations reçues précédemment.
![image](https://user-images.githubusercontent.com/75644069/201140316-a1373d0f-e967-4a59-a904-ee022f181834.png)

## 2. Créer un volume

Pour créer un volume, nous devons aller dans l'onglet storage puis pools. 
![image](https://user-images.githubusercontent.com/75644069/201140807-7a78654e-d449-43dc-ae61-bc51990d8f43.png)

Il faut ensuite cliquer sur les trois points à droite du pool SAN Students et sélectionner "add zVol". 
La configuration du volume est la suivante :
* La convention de nommage du volume est la suivante : datastore-<# demi-classe>.<#groupe>.
* La taille du volume est 250 GiB
* Les autres paramètres restent par défaut

![image](https://user-images.githubusercontent.com/75644069/201142205-f4a40f9d-66f7-4268-9f08-0f5724f93328.png)

## 3. Paramétrer les paramètres d’authentification CHAP

Il faut ajouter une entrée dans les accès autorisés. 
Pour se faire, il faut se rendre sur l'onglet sharing puis ISCSI et accéder à la fenêtre "Authorized access".

![image](https://user-images.githubusercontent.com/75644069/201145533-296707af-441b-4aef-916e-1f1485102643.png)
Ensuite, cliquer sur le bouton "ADD" et créer un Group id avec comme convention de nommage : <# demi-classe><# groupe>.

Il faut ensuite créer un User avec comme convention de nommage : user-<# demi-classe><# groupe>.

Les champs relatif à peer user ne doivent pas être remplis.
![image](https://user-images.githubusercontent.com/75644069/201145654-6678a9b5-e06f-4007-9147-7a95168ee1a4.png)

## 4. Lier les paramètres d’authentification avec les objets communs aux autres groupes

Il faut ajouter une entrée dans les targets. 
Pour se faire, il faut se rendre sur l'onglet sharing puis ISCSI et accéder à la fenêtre "Targets".

![image](https://user-images.githubusercontent.com/75644069/201148556-383ed4a7-e6e6-43fd-91e6-98831e521009.png)

Ensuite, cliquer sur le bouton "ADD" et créer un target.
La configuration du volume est la suivante : 
* La convention de nommage est : target-<# demi-classe><# groupe>
* Le portail group ID  est 1
* Le Initiator group ID est 1
* Utiliser CHAP comme méthode d’authentification
* Utiliser le group créé précédemment comme Authentication Group Number (<# demi-classe><# groupe>)

![image](https://user-images.githubusercontent.com/75644069/201148617-28c63a5d-2c6f-4074-87c1-f58904e6a8d9.png)

## 5. Ajouter le Volume à partager

Pour se faire, il faut se rendre sur l'onglet sharing puis ISCSI et accéder à la fenêtre "Extends".
![image](https://user-images.githubusercontent.com/75644069/201149666-a5577a46-a6a3-4124-a411-d7baa71f6dcb.png)

Ensuite, cliquer sur le bouton "ADD" et ajouter le volume à partager.

La configuration du volume est la suivante : 
* La convention de nommage est : ext-<# demi-classe><# groupe>
* Dans device, sélectionner le datastore précédemment créé (datastore-<# demi-classe>.<#groupe>)
* Dans le menu déroulant sous LUN RPM, Choisisser 10000 
![image](https://user-images.githubusercontent.com/75644069/201149736-80f1bacb-d92b-4397-acbc-ec18e3464898.png)

## Lier le volume au point d’entrée et paramètres d’authentification via votre target

Pour se faire, il faut se rendre sur l'onglet sharing puis ISCSI et accéder à la fenêtre "Assossiated targets".

![image](https://user-images.githubusercontent.com/75644069/201150815-dccff281-44e5-4ccd-84bc-ab451c61f614.png)

Ensuite, cliquer sur le bouton "ADD" et ajouter le target à associer.

La configuration du target associé est la suivante : 
* Le Target est celui créé précédemment (target-<# demi-classe><# groupe>) 
* La convention de nommage de LUN ID est : <# demi-classe><# groupe>
* L'Extent est celui créé précédemment (ext-<# demi-classe><# groupe>)
![image](https://user-images.githubusercontent.com/75644069/201151036-c2c14670-1dec-431e-b183-676e9c47fe2b.png)

# Configurer les hôtes






