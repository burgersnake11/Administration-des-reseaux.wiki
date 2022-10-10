# Configuration de l'accès openVPN
## Installer openVPN
Pour ce faire, il suffit d'aller sur le site internet d'openVPN et de le télécharger.

## Configurer la connexion openVPN vers le labo
Pour configurer la connexion openVPN vers le labo nous devons disposer d'un client openVPN, d'un fichier de configuration, d'identifiants openVPN et d'identifiants ESXi. Il faut ensuite charger le fichier de configuration dans le client openVPN. Ensuite nous devons nous connecter grâce aux identifiants reçu en cours. 

Pour vérifier les manipulations précédentes, on peut aller naviguer sur l'adresse ip suivante 10.128.1.13. Si tout a été fait correctement, on a accès à une page de login ESXi.

# Installation ESXi
## Installer un hyperviseur vmware ESXi 
Afin d'installer l'hyperviseur vmware ESXi, nous avons besoin d'un fichier ISO ESXi. Nous devions le télécharger via le dossier cours-profs qui n'était pas accessible. C'est pourquoi nous avons reçu une clé USB contenant le fichier.

## Installer deux VMs Centos 7 sur l'hyperviseur
Nous avons besoin d'un VM servant de client et d'une VM servant de serveur. Pour définir quelle machine va servir de client et quelle machine va servir de serveur, on doit installer des packages. Les packages à installer pour le serveur sont apaches, 