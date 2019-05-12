# OwnCloud 10.1.1: Un lieu sûre pour toutes vos données

### Accédez et partagez vos fichiers, calendriers, contacts, mail et plus encore à partir de n'importe quel appareil, selon vos besoins.

[![copie d'écran ownCloud](png/serverwebui.png)](https://owncloud.org/)  

###  Particularité de l'installation de ownCloud avec Hiwst-util :  
L'ID et le mot de passe de l'utilisateur administrateur de ownCloud est celui de l'utilisateur Linux principal.  
1- Dans un premier temps vous choisissez :
- le nom et mot de passe de l'administrateur mysql de la BdD d'ownCloud, par sécurité différent de l'administrateur root de mysql.
- la taille maximal de fichiers téléchargeables dans votre répertoire data d'ownCloud (suivant la place disponible).
- la localisation de votre répertoire data (suivant l'organisation des partitions de votre serveur).
- l'activation de l'application *External storage suport* permettant d'intégrer votre répertoire *downloads* de *rutorrent* dans le repertoire data de ownCloud.
- l'installation de l'application *audioplayer*  

**Consulter l'aide du formulaire de saisie**  

2- Rendre ownCloud plus rapide avec le cache php APCu + Redis  
3- Installation de Postfix and mailutils.  
4- Mise en place d'un méchanisme basé sur *iwatch* permettant de mettre à jour automatiquement le catalogue de audioplayer à chaque modification de fichier dans le répertoire data (et downloads si *files_external* activé). Il vous faudra néanmoins rafréchir la page web avec F5.  
![capture d'écran](https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/wiki/png/HiwsTU-OC.png)

### ownCloud: votre solution de synchronisation et de partage auto-hébergée.

ownCloud un software open source de synchronisation et de partage de fichiers, pour des utilisations individuelles à des utilisations professionnelles avec *ownCloud provides Subscription*. OwnCloud fournit une solution de synchronisation et de partage de fichiers sécurisée, et conforme avec le(s) serveur(s) que vous contrôlez.

Vous pouvez partager un ou plusieurs fichiers ou répertoires sur votre ordinateur, et les synchroniser avec votre serveur ownCloud. Placez des fichiers dans votre répertoire partagé en local, ces fichiers seront immédiatement synchronisés sur votre serveur et les autres appareils utilisant client ownCloud : andoïd, iOS, BlackBerry, windows desktop, linux.

[Communauté](https://owncloud.org/contribute)  
OwnCloud est développé de manière transparente et ouverte par la communauté open source.

Privacy  
OwnCloud maintient vos fichiers en toute sécurité - c'est vous qui décidez où vous hébergez vos données.

[Flexibilité](https://owncloud.org/features)  
OwnCloud est extensible avec de nouvelles fonctionnalités pour fournir tout ce dont vous avez besoin pour vivre votre vie numérique.

[home page de owncloud.org](https://owncloud.org/)  
[Documentation](https://doc.owncloud.org/server/latest/user_manual/)  
[Clients de synchronisation pour PC et mobiles](https://owncloud.org/install/#install-clients)
