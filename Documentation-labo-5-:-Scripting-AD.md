# Introduction 

Cette documentation va détailler les différentes étapes afin de créer des scripts automatisant certaines tâches. Les tâches à automatiser sont les suivantes : 
* Sur base d’un CSV dont vous définissez et documentez la structure, créer
automatiquement des comptes utilisateurs Active Directory
* Sur base d’un CSV dont vous définissez et documentez la structure, désactiver
automatiquement des comptes utilisateurs AD
* Débloquer facilement le compte d’un utilisateur ayant dépassé le nombre de
tentatives de login erroné
* Sur base d’un CSV dont vous définissez et documentez la structure, modifier
automatiquement des informations sur des comptes utilisateur

Pour se faire, nous avons choisi de faire des scripts en PowerShell, le langage python aurait aussi pu être utilisé.

# Scripts

## Script 1, Créer des comptes utilisateurs : 

Ce programme prendra en paramètre le path du fichier CSV contenant les informations des Users à créer.
<details><summary>Fichier CSV</summary>


![image](https://user-images.githubusercontent.com/75644069/210083717-042ce6f7-62d1-4013-b236-2fb4b975cf59.png)


</details>

Nous avons choisi d'utiliser uniquement le Username, unique, pour pouvoir identifier la personne.
De plus, nous utilisons le nom et prénom de la personne pour savoir qui est le user introduit dans l'AD
et un mot de passe pour que l'utilisateur puisse se connecter au domaine

<details><summary>Programme</summary>

```ps1

#Import du module "ActiveDirectory" pour pouvoir gérer l'active directory
Import-Module ActiveDirectory

#Stockage de toutes les données du fichiers CSV, passé en paramètre dans la commande powershell, dans la variable "user"
$users = Import-CSV -Path $args[0] -Delimiter ";"

#Récupération des données des utilisateurs du fichiers CSV
foreach($user in $users) {
	$firstname = $user.firstname
	$lastname = $user.lastname
	$username = $user.username
	$password = $user.password
	
	#Check si l'utilisateur existe déjà 
	if(Get-ADUser -F { SamAccountName -eq $username}) {
		Write-Host "Utilisateur $username deja cree"
	} else {
		#Création d'un nouvel utilisateur dans l'AD avec les données du fichiers CSV
		New-ADUser `
			-Name "$lastname $firstname" `
			-Surname $lastname `
			-SamAccountName $username `
			-GivenName $firstname `
			-DisplayName "$lastname $firstname" `
			-Enabled $true `
			-AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
			-Path "OU=utilisateurs, DC=l1-7, DC=lab" `
			-PasswordNeverExpires $true `
			-ChangePasswordAtLogon $false
	
		Write-Host "La creation de l'utilisateur $username a ete un succes !"
	}
}

```

</details>


### Fonctionnement : 
* 1) On importe le fichier CSV et on extrait les données.
* 2) On passe dans une boucle qui s'exécutera pour chaque User dans le fichier CSV.
* 3) On récupère les données d'un user.
* 4) On vérifie qu'il n'a pas encore été créé, si il a déjà été créé, on ne le crée pas et si il n'a pas encore été créé on passe dans le else.
* 5) On défini des options et on leur donne une valeur.

Pour lancer le script : 

```powershell .\addUsers.ps1 ./csv/addUsers.csv```

## Script 2, Désactiver des comptes utilisateurs : 

Ce programme prendra en paramètre le path du fichier CSV contenant les informations des User à désactiver.

<details><summary>Fichier CSV</summary>


![image](https://user-images.githubusercontent.com/75644069/210083764-cbd3c1ea-c896-47a3-9e76-3ebfe99df0bc.png)

</details>

Pour ce script, nous n'utilisons que le username qui est unique pour débloquer l'utilisateur

<details><summary>Programme</summary>


```ps1

#Import du module "ActiveDirectory" pour pouvoir gérer l'active directory
Import-Module ActiveDirectory

#Stockage de toutes les données du fichiers CSV, passé en paramètre dans la commande powershell, dans la variable "user"
$users = Import-CSV -Path $args[0] -Delimiter ";"

#Récupération des données des utilisateurs du fichiers CSV
foreach($user in $users) {
	$username = $user.username
	
	#Check si l'utilisateur existe, s'il existe désactive le compte, si non, on renvoie que l'utilisateur n'existe pas
	if(Get-ADUser -F { SamAccountName -eq $username}) {
		
		#Récupère la valeur de la propriété "Enable"
		$disabled = Get-ADUser -identity $username -properties * | Select -property Enabled
		$disabled = $disabled.Enabled

		#Check si l'utilisateur est "Enable", si oui, il le désactive, si non, renvoie qu'il est déjà désactivé
		if($disabled) {
			Disable-ADAccount $username
			Write-Host "L'utilisateur $username a bien ete desactive !"	
		} else {
			Write-Host "L'utilisateur $username n'est pas active !"
		}	
	} else {
		Write-Host "L'utilisateur $username n'existe pas !"
	}
}

```


</details>


### Fonctionnement : 

* 1) On importe le fichier CSV et on extrait les données.
* 2) On passe dans une boucle qui s'exécutera pour chaque User dans le fichier CSV.
* 3) On vérifie que le user existe.
* 4) Si il existe, on vérifie que le user est enable.
* 5) si il est enable, le désactive.

Pour lancer ce script : 

```powershell .\delUsers.ps1 ./csv/delUsers.csv```

## Script 3, débloquer un compte : 

Pour ce programme nous avons du modifier l'account lockout policy de l'active directory.

Pour ce faire, cliquer sur le bouton "Tools" de l'active directory, puis cliquer sur "Group Policy Management".
<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210086696-23733e3b-8035-49d0-99a0-572ba30f00b4.png)
![image](https://user-images.githubusercontent.com/75644069/210086745-a358f519-ad90-46c3-bf53-f2085c658fbb.png)

</details>
Cliquer ensuite sur le bouton "Action" puis "Edit".

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210086799-fd0f47aa-29e8-42b0-8846-dd6835324b1f.png)

</details>

Sur cet onglet, double-cliqué et vous aurez accès à une page permettant de modifier ces paramètres.

<details><summary>Images</summary>

![image](https://user-images.githubusercontent.com/75644069/210086815-f325ec23-7acb-4c05-ad00-1a96efbf7c47.png)

</details>

Ce programme prendra comme paramètre le Username du User à débloquer. 

<details><summary>Programme</summary>


```ps1

#Import du module "ActiveDirectory" pour pouvoir gérer l'active directory
Import-Module ActiveDirectory

#Récupération du User étant lock 
$username = $args[0]

#Check si l'utilisateur rentré en paramètre existe bien, si oui continue le script, si non, renvoie qu'il n'existe pas
if(Get-ADUser -F { SamAccountName -eq $username}) {
	
	#Récupére la valeur de la propriété "lockedout"
	$locked = Get-ADUser -identity $username -properties * | Select -property lockedout
	$locked = $locked.lockedout
	
	#Check si l'utilisateur est bloqué ou pas, si oui il le débloque, si non, renvoie qu'il n'est pas bloqué
	if($locked) {
		Unlock-ADAccount $username
		Write-Host "L'utilisateur $username a bien ete debloque !"
	} else {
		Write-Host "L'utilisateur $username n'est pas bloque !"
	}
} else {
	Write-Host "L'utilisateur $username n'existe pas !"
}

```


</details>


### Fonctionnement : 

* 1) Récupération du Username, du User à débloquer, passé en paramètre.
* 2) On vérifie que le user existe.
* 3) On récupère la valeur de lockedout.
* 4) On vérifie que lockedout est à true (l'utilisateur est bloqué).
* 5) Si l'utilisateur est bloqué, le débloque.

Pour lancer ce script : 

```powershell .\unlockUsers.ps1 <Username>```

## Script 4 : Modifier les informations d'un User

Ce programme prendra en paramètre le path du fichier CSV contenant les informations des User à modifier.

<details><summary>Fichier CSV</summary>


![image](https://user-images.githubusercontent.com/75644069/210083829-566cb0a1-0808-4cb5-9c9b-e453ceb96231.png)


</details>

Ici, comme dans le script 1, nous demandons le username, le prénom, le nom de famille et le mot de passe. Ces données remplaceront celles actuelles. Malheureusement, nous avons décidé de demander toutes ces données donc si une personne ne veut pas changer soit le mdp, soit le username, soit le prénom, soit le nom de famille, il devra remplir le CSV avec les mêmes données qu'avant.

<details><summary>Programme</summary>


```ps1

#Import du module "ActiveDirectory" pour pouvoir gérer l'active directory
Import-Module ActiveDirectory

#Stockage de toutes les données du fichiers CSV, passé en paramètre dans la commande powershell, dans la variable "user"
$users = Import-CSV -Path $args[0] -Delimiter ";"

#Récupération des données des utilisateurs du fichiers CSV
foreach($user in $users) {
	$firstname = $user.firstname
	$lastname = $user.lastname
	$username = $user.username
	$password = $user.password
	
	#Conversion du password en secure password
	$password = ConvertTo-SecureString $password -AsPlainText -Force
	
	#Check si l'utilisateur existe, si oui, on change toutes les données de celui-ci avec les nouvelles, si non renvoie que l'utilisateur n'existe pas
	if(Get-ADUser -F {SamAccountName -eq $username}) {
		
		#Récupère toutes les données nécessaires à un utilisateur
		$datauser = Get-ADUser -identity $username

		#Change les données le l'utilisateur avec les nouvelles données
		Set-ADUser -identity $username -Surname $lastname -GivenName $firstname -DisplayName "$lastname $firstname"

		#Change le nom de l'utilisateur avec celui donné dans le CSV
		Rename-ADObject $datauser -NewName "$lastname $firstname"

		#Change le password de l'utilisateur avec celui donnée dans le CSV qui a été au préalable secure
		Set-ADAccountPassword -identity $username -reset -NewPassword $password

		Write-Host "Les informations de l'utilisateur $username ont bien ete changees !"
	} else {
		Write-Host "L'utilisateur $username n'existe pas"
	}
}

```


</details>


### Fonctionnement : 

* 1) On importe le fichier CSV et on extrait les données.
* 2) On passe dans une boucle qui s'exécutera pour chaque User dans le fichier CSV.
* 3) On vérifie que le user existe.
* 4) Si il existe, on change les informations du User avec les informations contenue dans le fichier CSV.

Pour lancer ce script : 

```powershell .\modifyUsers.ps1 ./csv/modifyUsers.csv```

# Automatisation : 

Nous allons automatiser la création d'utilisateur. Pour ce faire, nous allons créer une tâche automatisée sur notre serveur afin de lancé le script de création de compte toutes les heures. 

## Création d'un tâche automatisée : 

* 1) Faites la combinaison de touche "windows + r"
* 2) Sur la fenêtre qui va s'ouvrir, écrivez "taskschd.msc" et cliquez sur "enter"
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210089957-236d44df-2308-4e00-80d8-aaa3d2ef0770.png)

</details>
* 3) Une fenêtre permettant de créer des tâche va s'ouvrir, cliquer donc sur "create task"
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210089977-d305e01b-241e-498c-a02f-34dbae93eada.png)

</details>

* 4) Remplissez les différents champs de la fenêtre qui vient de s'ouvrir
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090054-2a221ba2-373f-4cb9-a89b-e5bca595e92c.png)

</details>

* 5) Créer un nouveau trigger en cliquant sur "new"

<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090172-f93c1a6f-edae-4aa1-96d9-8e0882248daf.png)

</details>

* 6) Cocher la case "Repeat task every:" et sélectionner "1 hour"

<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090229-9732623f-4b32-4288-9bc1-6fb550071270.png)

</details>

* 7) Validez
* 8) Rendez vous sur l'onglet "Action" et cliquer sur "New"
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090372-411f23a2-4b15-4641-8f88-590e7e2f5124.png)

</details>

* 9) Sélectionnez "Start a program", indiquez que c'est un programme PowerShell et indiquez le path vers le script de création de User
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090485-601e3e70-42ce-40d8-af63-c35d1e47f4a9.png)

</details>

La tâche automatisée devrait normalement être lancée toutes les heures.
<details><summary>Image</summary>

![image](https://user-images.githubusercontent.com/75644069/210090559-d133b016-2562-4c3b-8981-15b27fad7510.png)

</details>


