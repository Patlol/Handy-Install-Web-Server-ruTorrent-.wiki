Avec le script  __HiwsT-util__  il est possible de créer des utilisateurs Cakebox supplémentaires.

Il se trouve dans `/home/<utilisaterur>/HiwsT` Le lancer en `sudo`  
`sudo HiwsT-util.sh`

### Fonctionnalités
- Création simultanée d'un utilisateur pour ruTorrent et Cakebox  
ou Cakebox seul 
- Saisie du nom utilisateur
- Vérifie que ce nom n'est pas déjà utilisé
- Saisie du mot de passe
- Création d'un utilisateur Cakebox, et sa config
- Sécurise Cakebox

### Carractéristiques des utilisateurs supplémentaires
- Un utilisateur Cakebox ne peut être créé que s'il existe déjà comme utilisateur ruTorrent
- Les nouveaux utilisateurs ne peuvent scanner avec Cakebox que leur répertoires de téléchargement  
et n'ont pas accès aux autres.
