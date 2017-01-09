## Ce qu'il faut savoir ...

### Connexion ssh avant l’exécution du script (et après si pas de sécurisation ssh)

Votre hébergeur vous donne une IP, un utilisateur et un mot de passe  
xx.xxx.xx.xxx  
root  
SdefGt54F  

Pour vous connecter depuis votre PC local -> serveur  
linux   
`ssh root@xx.xxx.xx.xxx`  
windows  
utiliser **PuTTY**  

### Deuxième connexion ssh durant l'exécution du script  
_pseudo allocation tty_

sous linux  
`ssh -t root@xx.xxx.xx.xxx mc`  
sous Windows, sans doute possible avec PuTTY ...

Permet de lancer l'utilitaire Midnight Commander après son installation par le script (première vague d'installation au début du script)  
Avec cet utilitaire vous pourrez, en cas de problème, naviguer et entrer des commandes (CTRL-o) sur une deuxième console sans quitter le script.

### Connexion ssh après l'exécution du script si ssh sécurisé
Si vous avez accepté cette option, 
par sécurité, root est interdit de connexion ssh et le port standard est remplacé par un port aléatoire dans la plage 20000-65535.  
Cette modification ce fait en toute fin de script.

Sous linux la connexion se fait par  
`ssh -p<port indiqué> <utilisateur>@<IP>`  
Sous windows modifier PuTTY

### Connexion sftp après l'exécution du script
Dans ce cas de figure, la connexion sftp sera donc 

Hôte : IP  
Port : port indiqué  
Protocole : SFTP-SSH File Transfer Protocol  
Authentification : normale  
Identifiant : utilisateur/root _selon ssh sécurisé ou pas_  
Mot de passe : mot de passe de l'utilisateur/root  
