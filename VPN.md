# OpenVPN

![copie d'écran](http://img11.hostingpics.net/pics/382170Capturedcran20170207160216.png) === OpenVPN ==> ![copie d'écran](http://img11.hostingpics.net/pics/305595Capturedcran20170207155711.png)

### VPN installé avec le script de Angristan (MIT  License),
##### avec son aimable autorisation. Merci à lui

Dépôt github : https://github.com/Angristan/OpenVPN-install  
Blog de Angristan : https://angristan.fr/installer-facilement-serveur-openvpn-debian-ubuntu-centos/


Excellent script mettant l'accent sur la sécurité, permettant une installation sans histoire
sur des serveurs Debian, Ubuntu, CentOS et Arch Linux.

_Ne pas réinventer la roue (en moins bien dans mon cas), c'est ça l'Open Source_


Sur __HiwsT-util.sh après avoir activé le firewall,__ choisir _'Installer/déinstaller OpenVPN'_  
- Au premier passage le script
  * installe OpenVPN,
  * crée  certificat et clés pour un utilisateur,
  * configure le serveur
  * ajoute des règles iptables. 
  * vous fourni un fichier de paramétrage client placé dans le répertoire de l'utilisateur exécutant le script.  
  * Penser à le copier dans le répertoire de l'utilisateur que celui-ci puisse le récupérer en local.  
- Si vous refaite tourner le script il vous proposera  
  * de supprimer un certificat existant, interdisant l'utilisation du VPN pour cet utilisateur  
  * d'ajouter un certificat càd un utilisateur.
  * de déinstaller OpenVPN

__A la question `Tell me a name for the client cert`__  
donner le nom de l'utilisateur linux au quel est destiné le vpn si vous partagez votre serveur, histoire de vous y retrouver !


### Installation d'un client OpenVPN  
En local suivant votre OS  
### linux
cf. [openvpn.net](https://openvpn.net/index.php/access-server/docs/admin-guides/182-how-to-connect-to-access-server-with-linux-clients.html)  
Installer  
`sudo apt-get install openvpn`  
Vérifier  
`openvpn --version`  
Récupérer le fichier de configuration sur le serveur  
`scp -P<port ssh> <user>@<IP>:/home/<nom user/nom fichier>.ovpn <path/ou/vous/voulez/en/local>`  
_P en majuscule_  
lancer  
`nohup sudo openvpn --config <path/ou/vous/voulez/en/local/nom fichier>.ovpn`  
_nohup permet de fermer le terminal sans killer le processus_   
### windows, Mac OSX
Nombreux tutos disponibles  
cf.  [openvpn.net](https://openvpn.net/index.php/access-server/docs/admin-guides/395-how-to-install-the-openvpn-client-on-windows.html)  
[openVPN GUI Windows](https://github.com/OpenVPN/openvpn-gui/)  
