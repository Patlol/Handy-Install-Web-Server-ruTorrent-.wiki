***
### ATTENTION !!!                                                              
**L'utilisation de ce script doit se faire sur un serveur nu, tel qu'il est livré par votre hébergeur.**  
**Une installation quelconque risque d'être endommagée par ce script !**  
**Ne jamais exécuter ce script sur un serveur en production**  
***

##  Installer le script et les fichiers de configuration sur le serveur

_Installer git si nécessaire :  
`apt-get update &&  apt-get install git`_

`cd /tmp`  
`git clone https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-.git --depth=1`  
`cd Handy-Install-Web-Server-ruTorrent-/`    
`chmod 775 HiwsT.sh`

### Pour lancer le script  
Toujours sur _/tmp/Handy-Install-Web-Server-ruTorrent-/_  
Le repertoire de départ doit être /tmp/Handy........  
Avec root : `./HiwsT.sh`  
_Le script se chargera de créer un utilisateur spécifique à la seedbox._  
Durée du script : moins de 10 mn  

Pensez à consulter les <a href="https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/wiki/Tips">Tips</a>

### Après l'utilisation du script
A la fin du script, le répertoire des scripts est copié dans le home de l'utilisateur créé. Vous le retrouverez sous le nom `HiwsT`  
Il contient en particulier `HiwsT-util.sh` permettant de rajouter des utilisateurs ruTorrent.
