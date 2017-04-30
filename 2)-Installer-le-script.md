***
### ATTENTION !!!                                                              
**L'utilisation de ce script doit se faire sur un serveur nu, tel qu'il est livré par votre hébergeur.**  
**Une installation quelconque risque d'être endommagée par ce script !**  
**Ne jamais exécuter ce script sur un serveur en production**

**Ce script est sans garantie si ce n'est celle d'avoir été testé d'innombrable fois sur un vps ovh et corrigé à chaque découverte de bug.**  
***

##  Installer le script et les fichiers de configuration sur le serveur

La première connexion ssh ce fait en root, si non passer en root avec : `su`

si impossible d'utiliser `su` utiliser les commandes ci-dessous avec `sudo`

_Installer git si nécessaire :  
`apt-get update &&  apt-get install git`_

`cd /root`  
`git clone https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-.git --depth=1`  
`cd Handy-Install-Web-Server-ruTorrent-/`    
`chmod 775 HiwsT.sh`

### Pour lancer le script  
Obligatoirement depuis _/root/Handy-Install-Web-Server-ruTorrent-/_  
_Le repertoire de départ doit être /root/Handy........_   
Avec root : `./HiwsT.sh`  
_Le script se chargera de créer un utilisateur spécifique à la seedbox._  
Durée du script : environ de 10 mn  

Pensez à consulter les [Tips](https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/wiki/3\)-Tips#ce-quil-faut-savoir-)
### Après l'utilisation du script
A la fin du script, le répertoire des scripts est copié dans le home de l'utilisateur créé. Vous le retrouverez sous le répertoire `HiwsT`  
Il contient en particulier `HiwsT-util.sh` permettant de rajouter des utilisateurs ruTorrent et Cakebox, et un fichier témoin `firstusers` qui ne doit pas être effacé.
