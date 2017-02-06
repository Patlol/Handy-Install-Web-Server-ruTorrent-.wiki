Avec le script  __HiwsT-util__  il est possible de créer des utilisateurs Cakebox supplémentaires.

Il se trouve dans `/home/<utilisaterur>/HiwsT` Le lancer en `sudo`  
`sudo HiwsT-util.sh`

### Fonctionnalités
###### Création d'un utilisateur Cakebox seul correspondant à un utilisateur linux/ruTorrent déjà créé.
- Saisie du nom utilisateur
- Vérifie que ce nom n'est pas déjà utilisé pour Cakebox
- Vérifie l'éxistance d'un utilisateur linux et ruTorrent de même nom
- Saisie du mot de passe
- Création d'un utilisateur Cakebox, et sa config
- Sécurise Cakebox

###### Création simultanée d'un utilisateur linux, ruTorrent et Cakebox
- Saisie d'un nom d'utilisateur valable pour linux, ruTorrent et Cakebox
- Vérifie que ce nom n'est pas déjà utilisé
- Saisie du mot de passe
- Création d'un utilisateur linux, ruTorrent et Cakebox, et leurs configs
- Sécurise ssh, repertoire /home ruTorrent et Cakebox

### Carractéristiques des utilisateurs supplémentaires
- Un utilisateur Cakebox ne peut être créé que s'il existe déjà comme utilisateur ruTorrent et linux
- Les nouveaux utilisateurs ne peuvent scanner avec Cakebox que leur répertoires de téléchargement _/home/username/downloads_ déterminé par ruTorrent et n'ont pas accès aux autres.
