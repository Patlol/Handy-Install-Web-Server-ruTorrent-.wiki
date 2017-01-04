***
### ATTENTION !!!                                                              
**L'utilisation de ce script doit se faire sur un serveur nu, tel que livré par votre hébergeur.**  
**Une installation quelconque risque d'être endommagée par ce script !**  
**Ne jamais exécuter ce script sur un serveur en production**  
***

##  Installer le script et les fichiers de configuration sur le serveur
                                                                  
`cd /tmp`  
`wget --no-check-certificate https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/archive/master.zip`  
`unzip master.zip `  
`cd Handy-Install-Web-Server-ruTorrent--master/`  
`chmod 775 script.sh`

### Pour lancer le script

_Si un utilisateur existe_  
`login <nom utilisateur>`  
`cd /tmp/Handy-Install-Web-Server-ruTorrent--master/`  
`sudo ./script.sh`

_Si seulement root_  
toujours sur /tmp/Handy-Install-Web-Server-ruTorrent--master/  
./script.sh  
_Le script se charge de créer un utilisateur._  

Pensez à consulter les <a href="https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/wiki/Tips">Tips</a>