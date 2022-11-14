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

## 6. Lier le volume au point d’entrée et paramètres d’authentification via votre target

Pour se faire, il faut se rendre sur l'onglet sharing puis ISCSI et accéder à la fenêtre "Assossiated targets".

![image](https://user-images.githubusercontent.com/75644069/201150815-dccff281-44e5-4ccd-84bc-ab451c61f614.png)

Ensuite, cliquer sur le bouton "ADD" et ajouter le target à associer.

La configuration du target associé est la suivante : 
* Le Target est celui créé précédemment (target-<# demi-classe><# groupe>) 
* La convention de nommage de LUN ID est : <# demi-classe><# groupe>
* L'Extent est celui créé précédemment (ext-<# demi-classe><# groupe>)
![image](https://user-images.githubusercontent.com/75644069/201151036-c2c14670-1dec-431e-b183-676e9c47fe2b.png)

# Configurer les hôtes

## Se connecter à vCenter

[Documentation permettant de se connecter à vCenter](https://github.com/burgersnake11/Administration-des-reseaux/wiki/Connexion-à-vCenter)

## Monter le LUN pour chacun des hôtes

1. Pour se faire, il faut se rendre dans le menu des hôtes dans l'onglet "configurer", puis dans la partie "stockage" cliquer sur "adaptateur de stockage".  
![image](https://user-images.githubusercontent.com/75644069/201688129-581e31d2-5bb1-4960-a7b2-e2fbf5113bfb.png)
Une fois cette onglet, il faut cliquer sur "ajouter un adaptateur logiciel".
![image](https://user-images.githubusercontent.com/75644069/201688151-ce718c9c-d5b6-4a83-8c9c-8e08af3c3afe.png)

Un nouvel adaptateur a maintenant été ajouté à la liste et il faut le configurer. Pour se faire, cliquer sur l'adaptateur récemment ajouté pour accéder au menu situé sur le bas de l'écran. 

2. Ouvrer le menu "Propriétés"
![image](https://user-images.githubusercontent.com/75644069/201690111-d773b5f0-01e0-4246-9cee-abf0ed214f8c.png)
La configuration est la suivante : 
* La méthode d'authentification "Unidirectional CHAP"
* La combinaison user/password est celle configurée au point précédent.
![image](https://user-images.githubusercontent.com/75644069/201690015-2f7947e1-a48d-4966-aeee-53bafb8464d7.png)

3. Ouvrer le menu "Découverte dynamique"

Pour se faire cliquer sur l'adaptateur et ensuite sur l'onglet "Découverte dynamique".
![image](https://user-images.githubusercontent.com/75644069/201690909-cf99e799-6a24-4ef4-be9a-636a31022cfd.png)

La configuration est la suivante : 
* Le serveur iSCSI est le serveur TrueNas précédemment créé.
* Le port est celui par défaut
* Cocher la dernière option 
![image](https://user-images.githubusercontent.com/75644069/201691051-727c3989-df19-4cf5-ba3a-4aa6451deab2.png)

Pour vérifier la bonne réalisation des manipulations, vous pouvez aller voir si les disques ont été correctement découverts dans l'onglet "périphériques"
![image](https://user-images.githubusercontent.com/75644069/201692120-96f5ce7a-d409-4ca5-8e63-cd1b792d9667.png)

## Créer un nouveau datastore avec le LUN configurer à l'étape précédente pour le première hôte.

Pour se faire, cliquer sur le bouton "Actions" puis rendez vous sur le menu "Stockage" et cliquer sur "Nouvelle banque de données".
![image](https://user-images.githubusercontent.com/75644069/201692854-8cd9ff4f-e536-4af7-a545-2c6d9cf0c4f0.png)

La configuration est la suivante : 
* Le type de la banque de données est VMFS 
![image](https://user-images.githubusercontent.com/75644069/201692922-1df09227-d429-4af8-9335-1e5be1fc1668.png)
* Le périphérique est le disque précédemment créé avec le bon LUN ID 
![image](https://user-images.githubusercontent.com/75644069/201693190-70ac54eb-8c77-48f7-8c71-4533a0bc2145.png)
* Le reste des options restent celles par défauts 
![image](https://user-images.githubusercontent.com/75644069/201693315-ed3b105d-4f38-420e-a04f-ced82f34a168.png)
![image](https://user-images.githubusercontent.com/75644069/201693331-52986f0d-1e84-4180-a416-40fdbb2a18ea.png)
![image](https://user-images.githubusercontent.com/75644069/201693356-64467fa7-1a5d-414e-9c90-bcde8a259a4c.png)

## Configurer vMotion pour chacun des hôtes

Pour se faire, dans le menu "Configurer" de l'adaptateur, cliquer sur "Adaptateur VMkernel" et cliquer sur l'adaptateur affiché.
![image](https://user-images.githubusercontent.com/75644069/201694093-9262982a-c502-42d5-ab2c-dc00267ededf.png)

Une fois sur le menu rajouter vMotion à la liste des services activés.
![image](https://user-images.githubusercontent.com/75644069/201694259-74c0c2a4-dd32-4d87-9934-eb608f1627b6.png)

# Validation

Une fois toutes les étapes précédentes réalisées, vous avez un cluster ESX avec un espace de stockage partagé ainsi que la possibilité de déplacer des machines virtuelles entre des hôtes grâce à vMotion.

Pour vérifier le bon fonctionnement de l'infrastructure: 
1.  Créer une machine virtuelle
[Documentation permettant de créer un machine virtuelle](https://github.com/burgersnake11/Administration-des-reseaux/wiki/Créer-une-machine-virtuelle)

2. Migrer la sur l'autre hôte

Pour se faire, faites un clique droit sur la machine virtuelle et cliquer sur "Migrer"
![image](https://user-images.githubusercontent.com/75644069/201698662-f3c4b387-b94e-422a-b950-6274f27928ec.png)

La configuration est la suivante : 
* Le type de migration est "Modifier uniquement la ressource de calcul"
![image](https://user-images.githubusercontent.com/75644069/201698924-13508de6-5d06-4bef-a0c3-a9f637d82c67.png)
* Choisissez l'autre hôte
![image](https://user-images.githubusercontent.com/75644069/201699021-e66a980d-d7a2-4d1e-a3d3-6d68fabfa171.png)
* Les options de la page "Sélectionnez les réseaux" sont celles par défauts
![image](https://user-images.githubusercontent.com/75644069/201699191-5b79c1fb-f961-423e-81c3-c6729137fe9c.png)
* Cliquer sur "Terminer"
![image](https://user-images.githubusercontent.com/75644069/201699304-b2cb0061-a78e-42c5-a5c8-2fe7883a467f.png)

Si tout s'est bien passé, l'hôte de la machine virtuelle a changé.

![image](https://user-images.githubusercontent.com/75644069/201699620-459337c6-839b-43ec-8e71-f7551885f979.png)
![image](https://user-images.githubusercontent.com/75644069/201699636-fcec46d5-a8f1-4010-836f-fcf06e978490.png)

 







