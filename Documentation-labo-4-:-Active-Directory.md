
Dans ce Labo, nous allons installer Windows Server pour ensuite y installer Active Directory.

## 1. Pré-requis
Quelques modifications de notre infrastructure doivent être faites avant de commencer ce labo : 

### Connecter la machine virtuelle sur le port group "EsxStudents" via la console accessible depuis l'interface de vSphere.

### Cliquer ensuite sur Actions 

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204341031-56d98b25-3aa8-479a-bcc6-36ecdb5da708.png)

![image](https://user-images.githubusercontent.com/75644069/204341060-15a4d854-5109-4249-b812-0f54a17c7f12.png)
</details>

### Modifier les paramètres en choisissant EsxStudents comme adaptateur réseau.

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204341076-96157f46-27b5-4dd2-b01e-3620264f7d5b.png)

![image](https://user-images.githubusercontent.com/75644069/204341115-9c8415e5-d473-4c4b-b2b4-f33de809614e.png)
</details>

### Modifier les paramètre du réseau de management de vos esx pour que le vlan soit 101

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204340663-95744784-1ef4-4e5e-b7af-ea4cc7865037.png)

![image](https://user-images.githubusercontent.com/75644069/204340682-3dbbd0dd-1d61-40f9-b15e-ee1df155a62b.png)

![image](https://user-images.githubusercontent.com/75644069/204340694-1fbd7194-c0d9-4346-90b7-e62309bb4166.png)

</details>


### Allez sur l'adresse IP de l'ESXi et dans "mise en réseau"
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204343733-790536e9-b723-4ecd-86ce-5f62bbbb5b9b.png)

![image](https://user-images.githubusercontent.com/75644069/204343804-bf90ee01-d05d-4c70-9d80-2c7c18a8bb37.png)

</details>

### Cliquer sur VM Network pour préciser le Vlan 103  

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204343819-7f92ac4d-57f7-4ddf-83a1-c756b831b332.png)

![image](https://user-images.githubusercontent.com/75644069/204343844-9ef96664-5d77-41c3-a934-d22df53de0fc.png)
</details>

### Accepter les 3 paramètres dans sécurité

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204357777-e2c49420-1f13-48d8-b7ac-f5425a67a1c7.png)

![image](https://user-images.githubusercontent.com/75644069/204357881-d865a389-bf4c-4772-9d61-521c24db8bbe.png)

</details>

## 2. Installation d'un Domain Controller sur Windows Server
[Création d'une machine virtuelle](https://github.com/burgersnake11/Administration-des-reseaux/wiki/Créer-une-machine-virtuelle), qui aura le rôle du serveur Windows.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204345861-d75f360d-6824-44ac-98ba-95b294829575.png)

</details>

La configuration de la VM est la suivante : 
> * 2 coeurs, 
> * 2GO de RAM
> *  60GO de disque 
> * l'ISO est celui disponible dans le datastore (fichier SERVER_EVAL_x64FRE_en-us.iso)
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204345324-875866e8-2fbe-48ac-8686-449b057376fb.png)
![image](https://user-images.githubusercontent.com/71380249/205913003-f1d5f85f-9389-478c-800d-43aef417cf44.png)
![image](https://user-images.githubusercontent.com/71380249/205913022-cd0289b5-1039-4b6a-a179-5a90189ccf58.png)
![image](https://user-images.githubusercontent.com/71380249/205913044-c9c6e5f0-1216-4656-9202-49eb7719b213.png)
![image](https://user-images.githubusercontent.com/71380249/205913138-39e0995f-c592-4c65-ab58-722fc9aa31c8.png)
![image](https://user-images.githubusercontent.com/71380249/205913149-5ee080f1-787a-457c-b487-ada52cae9003.png)
![image](https://user-images.githubusercontent.com/71380249/205913168-514714d2-40c4-4096-ae3b-85856cacbebe.png)
![image](https://user-images.githubusercontent.com/71380249/205913194-fa720c96-a7f6-46cb-b6ff-a745566f6f3a.png)


</details>

Quand le système est installé :
### Installation des VMWare Tools
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204346225-5c1255f3-d553-4c33-80f7-57cf81607735.png)

![image](https://user-images.githubusercontent.com/75644069/204346236-297006ea-e00b-4c11-b3da-d03db8102cc1.png)

![image](https://user-images.githubusercontent.com/75644069/204346434-7636e433-65dc-48f5-830b-f3ce0c9b07cd.png)

![image](https://user-images.githubusercontent.com/75644069/204346452-f0a5fa82-1312-4e23-a426-6b44475428b9.png)

![image](https://user-images.githubusercontent.com/75644069/204346469-f40cc070-5967-4456-85a0-d850a2aab803.png)

![image](https://user-images.githubusercontent.com/75644069/204346476-8baf9102-a9be-4b8b-9a8f-9bae27191701.png)

![image](https://user-images.githubusercontent.com/75644069/204346483-7db54bcb-4332-4388-a545-20fe3eb84495.png)

![image](https://user-images.githubusercontent.com/75644069/204346491-5e0eb2f0-64a1-4cc8-b11f-07dc053ce589.png)

</details>

### Changer le nom du serveur (pas faisable, consignes erronées)
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204348067-d86eb923-f431-488d-a43b-23a6f89f0178.png)

</details>

### Configuration du fuseau horaire

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204347033-bb4e6f09-3b50-4a20-8b8f-069f770c3ed2.png)

![image](https://user-images.githubusercontent.com/75644069/204347041-d123eaf0-ae3c-41fc-b97a-1772b5435216.png)

![image](https://user-images.githubusercontent.com/75644069/204347054-43021c18-78ac-4659-8a34-6019f8b36785.png)

</details>

### Configurer votre serveur avec un adressage IP statique

Les adresses ip sont indiquées dans le fichier "adressage-labo4.pdf" sur Moodle.
Dans notre cas l'adressage est le suivant 
```
L1 7 DC 10.128.3.35
L1 7 WinClient 10.128.3.36
L1 7 Linux 10.128.3.37
L1 7 Reserved 10.128.3.38 
```
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204347870-21b16067-a1f1-426b-b0a9-f17f561fdb3c.png)

</details>

### Configurer les rôles que votre serveur va tenir, et les “features” (consoles de gestion) qui vont avec
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204348455-c8f8d2d3-ae68-4795-8591-cfbe18a337cb.png)

![image](https://user-images.githubusercontent.com/75644069/204348666-84a30271-ba93-4a6c-977f-9bbea32f14c8.png)

![image](https://user-images.githubusercontent.com/75644069/204348679-0858652e-c574-4f4d-82f5-a535cb006319.png)

![image](https://user-images.githubusercontent.com/75644069/204348691-bb6d3406-6033-43cd-9b6a-606466e6209c.png)

</details>

Les rôles et features sont les suivants : 
> *  Active Directory Domain Service
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204348721-336790dc-29c0-475d-83c2-5f68a6a97273.png)

![image](https://user-images.githubusercontent.com/75644069/204348783-cd67c55e-675f-4993-b4f3-c7634bb728a6.png)

</details>

> *  DNS
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204356694-f680dc7c-36ed-43d2-b862-ed8fb4602d61.png)


![image](https://user-images.githubusercontent.com/75644069/204348885-b1c21b19-b9b7-4d9a-8204-8c99e84f0722.png)
</details>

> *  DHCP
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349032-021824c1-a8da-45a2-b3c5-ed2961d132c4.png)

</details>

> *  DFS Namespaces
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349061-c8247592-1285-406e-aa49-ef3a1ed8714a.png)

</details>

> *  DFS Replication
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349092-d5a00f12-0884-4a5c-8a9b-3261b6d74619.png)

</details>

Pour la suite, il faut juste sélectionner les paramètres par défauts
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349121-afd74353-e2fb-4f0e-a987-cb02a9d3fb84.png)

![image](https://user-images.githubusercontent.com/75644069/204349139-7545fc32-f2df-4ac2-9b4c-b914554aa79c.png)

![image](https://user-images.githubusercontent.com/75644069/204349149-9b21b134-a253-4ade-bb4b-ea85e80aab2f.png)

![image](https://user-images.githubusercontent.com/75644069/204349166-c3123bc2-a103-4952-a9ab-01d7f121b8c6.png)

![image](https://user-images.githubusercontent.com/75644069/204349181-6c9f709d-2cd6-485b-967b-62cfb1cd53f4.png)

![image](https://user-images.githubusercontent.com/75644069/204349195-2ec989df-7705-4bcc-85d6-b37245f88bea.png)
</details>

### Promouvoir votre serveur en tant que Domain Controller

Le nom de domaine est "lX-Y.lab"

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349655-9bae262f-ef53-4ef0-8c81-a0463dac6a1c.png)

![image](https://user-images.githubusercontent.com/75644069/204349675-aa32a10d-1710-4f0a-b657-702879f94b99.png)

![image](https://user-images.githubusercontent.com/75644069/204349694-aa32d3f3-832a-49ee-9be9-e5432314da2f.png)

![image](https://user-images.githubusercontent.com/75644069/204349748-d7683d18-c159-476a-a870-0ee3e8f4701e.png)

</details>

Redémarrez ensuite le serveur

Les commandes “dcdiag” et “dcdiag /test:DNS” permettent de vérifier l'installation

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204349960-0381c43d-1db2-4712-95e3-8a6f005971e3.png)

![image](https://user-images.githubusercontent.com/75644069/204349974-af116c82-671f-4af8-9147-5da17dba979b.png)
</details>

## 3. Gestion de l’AD avec la console ADUC 
### Créer des “Organizational Units”
Pour ce faire, dans le Server Manager, depuis le menu “Tools”, ouvrez la console “Active Directory Users
and Computer”
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204351754-99338bf4-f495-410a-a609-f5faf9705ccc.png)

</details>

Il faut créer 3 Organizational Units : 
> * utilisateurs
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204352059-a529fb05-b69a-4d6c-936b-23e26f071e5b.png)

</details>

> * groupes
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204352091-31015b5e-2e1d-4912-b6aa-852686d0576b.png)

</details>

> * ordinateurs
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204352129-519d001c-9bf5-45f7-9f57-cd786708bbf4.png)

</details>


#### Créer ensuite un utilisateur à votre nom dans l’OU utilisateurs
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204355011-9859829d-a3f6-4f28-bf44-743bb35f0028.png)

![image](https://user-images.githubusercontent.com/75644069/204355029-c559ed76-b675-48d2-aa31-b148a30b747d.png)

![image](https://user-images.githubusercontent.com/75644069/204355046-a2ef2b52-07b0-40c0-917b-e773c1847e8b.png)

![image](https://user-images.githubusercontent.com/75644069/204355066-7b3a76e3-76ae-4298-8c6f-0cf4a5e86e2f.png)
</details>

#### Créer un groupe “étudiants” dans l’OU groupes.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204355122-c3dd6719-f387-4126-95a4-22e2e27ed8d5.png)

![image](https://user-images.githubusercontent.com/75644069/204355132-f7598700-7f7a-4b73-b2d6-7506a0dea174.png)

![image](https://user-images.githubusercontent.com/75644069/204355144-ec3e2571-9604-4a34-b053-a313b5134c76.png)

![image](https://user-images.githubusercontent.com/75644069/204355150-697318fc-07cf-45b2-84b6-5d51931c71d8.png)
</details>

#### Ajouter ensuite votre utilisateur dans le groupe “étudiants”.
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/204355192-fb488079-6a39-4e21-91dd-f07afb80062b.png)

![image](https://user-images.githubusercontent.com/75644069/204355202-3d6ad9c0-9248-44f9-ba65-59d4512b0873.png)

![image](https://user-images.githubusercontent.com/75644069/204355211-4365dc94-99d2-47f7-a36a-4c5da54807ab.png)
![image](https://user-images.githubusercontent.com/75644069/204355216-20acf87a-3bb5-4c49-b8ec-3aa078ff8c9e.png)
</details>

### Ajouter une machine virtuelle Windows (poste client) dans le même subnet que votre AD

Pour ce faire, nous devons créer une [nouvelle machine virtuelle](https://github.com/burgersnake11/Administration-des-reseaux/wiki/Créer-une-machine-virtuelle), qui aura le rôle de client Windows.

Après l'installation du client serveur, il faut lui ajouter une ip statique et un DNS (serveur windows)
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/71380249/205915293-3da4a2aa-9d15-4c7a-989d-5feb7191a9fc.png)

</details>

Ensuite, nous devons changer le domaine dans lequel le client Windows se situe 

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/71380249/205916188-a2b2af65-5d4d-4651-9853-dbe5f5a068e4.png)

</details>

Pour finir, sur le serveur Windows dans l'ADUC, nous devrions voir le nouveau client Windows. Il faut le déplacer dans l'OU "ordinateurs"

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/71380249/205916578-f9fa409f-ca33-499f-ba40-bfb09405125e.png)
![image](https://user-images.githubusercontent.com/71380249/205916586-574ac5ad-5cab-41b3-8835-bc023d7c9536.png)
![image](https://user-images.githubusercontent.com/71380249/205916604-9bf503bc-5f3b-4b75-92ac-23558aa88cd1.png)
![image](https://user-images.githubusercontent.com/71380249/205916611-7c1a32e4-7c89-4635-9284-642d6a14362f.png)

</details>