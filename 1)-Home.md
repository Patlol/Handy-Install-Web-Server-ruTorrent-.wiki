# Bienvenu
## sur le wiki d'Handy-Install-Web-Server-ruTorrent-Cakebox !

Sur un serveur neuf type kimsufi ou vps d'OVH en Debian 8.x ou Ubuntu 16.x ce script permet :
* Vérifier la distribution et version de l'OS.
* De créer un utilisateur spécifique.
* Vérifier qu'aucun serveur http n'est installer / proposer l'installation d'apache ou nginx.
* Installer un serveur Linux - Apache / nginx - PHP
* Installer rtorrent et toute ses dépendances (libtorrent et xmlrpc).
* Mettre rtorrent avec screen en daemon.
* Installer ruTorrent avec un utilisateur et mot de passe et un accès ssl.
* Installation de mediainfo et ffmpeg utilisés par les plugins ruTorrent.

En option :
* Installer Cakebox light et tout ce qui va avec
* Sécuriser Cakebox avec un utilisateur et mot de passe
* Installer WebAdmin en ssl avec root comme utilisateur
* Sécuriser l’accès ssh du  serveur en interdisant root et en changeant le port
* Installer OpenVPN ( HiwsT-util)
* En fin de script récapituler tous les accès serveur, identifiants et mots de passe.

### ruTorrent  [(site)](https://github.com/Novik/ruTorrent)

ruTorrent est une interface web en PHP permettant d'accéder au client Bittorent _rTorrent_. Il est basé sur l'interface de _µTorrent_, ce qui le rend très agréable à utiliser.  
Il est léger, extensible (nombreux plugins), multi-utilisateurs et d'un look agréable.

### Cakebox  :warning: Cakebox est "DEPRECATED" :warning: voir [ici](https://github.com/cakebox/cakebox) et [ici](https://github.com/cakebox/cakebox/issues/216) :warning:

Cakebox vous permettra, sur une interface graphique web, naviguer et partager vos films depuis la seedbox, sans les télécharger sur votre PC. Il est multi-utilisateurs.

### Webmin  [(site)](http://www.webmin.com/)

Webmin vous permettra d'effectuer la plus-part des taches d'administration de votre serveur sur une interface graphique web, tel que configurer fail2ban, des comptes utilisateurs, Apache, DNS, partager des fichiers etc ...  
Nombreux modules.

### OpenVPN  [(site)](https://openvpn.net/)

OpenVPN permet à des pairs de s'authentifier entre eux à l'aide d'une clé privée partagée à l'avance, de certificats électroniques ou de couples de noms d'utilisateur/mot de passe. Il utilise de manière intensive la bibliothèque d'authentification OpenSSL ainsi que divers protocoles tel que SSLv3/TLSv1. Il offre de nombreuses fonctions de sécurité et de contrôle particulièrement bien exploitées par le script de [Angristan](https://github.com/Angristan/OpenVPN-install) que j'utilise ici.

### Apache ou nginx ???

Grande question. Perso j'étais un grand partisan d'apache, jusqu'à ce que je découvre nginx ...  
D'un paramétrage moins verbeux, plus souple et parait-il supportant mieux de grosse charge, ce que vous ne verrez jamais sur votre seedbox !!!  
Le choix n'a pas grande importance dans notre cas sauf si vous connaissez l'un des deux ou si vous pensez installer d'autres applis web mieux documentées pour l'un des 2 serveurs.  
Il va sans dire que nginx est plus _in_, _cool_, _smart_ et _proxy_, bref a le vent en poupe. :)

### HiwsT-util.sh permet de rajouter des utilisateurs à ruTorrent et Cakebox et plein d'autres choses !!!

Tout cela paraîtra plus facile après avoir lu les pages suivantes en particulier les Tips  
En cas de problème durant l'exécution le script s’arrête.

_Merci à tous les contributeurs de rtorrent, ruTorrent, Cakebox light et WebAdmin pour leurs merveilleuses applications._  
_Merci égalements aux nombreux auteurs de tutos et de scripts qui m'ont fournis informations et idées sans lesquelles je n'aurai pu réaliser ce projet._
