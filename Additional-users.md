Avec le script  __HiwsT-util__  il est possible de créer des utilisateurs ruTorrent supplémentaires.

Il se trouve dans `/home/<utilisaterur>/HiwsT` Le lancer en `sudo`  
`sudo HiwsT-util.sh`

### Fonctionnalités
- Saisie du nom utilisateur
- Vérifie que ce nom n'est pas déjà utilisé
- Saisie du mot de passe
- Création d'un utilisateur linux sous ce nom et mot de passe
- Création d'un utilisateur ruTorrent, son répertoire et sa config
  - Création des répertoires de téléchargement
  - Sécurise ruTorrent
- Modification de la config du daemon rtorrent pour que chaque utilisateur est son processus
- Sécurise la connexion sftp. interdit la connexion ssh

### Carractéristiques des utilisateurs supplémentaires
Il faut voir le premier utilisateur créé à l'installation avec `HiwsT.sh` comme un "administrateur".
Il est le seul à avoir un accès ssh, le seul à pouvoir naviguer dans tous les répertoires avec sftp et le seul à pouvoir utiliser `sudo`

Les autres utilisateurs ont leurs répertoires de téléchargement propre et n'ont pas accès aux autres.
Ils ont évidemment leur propre interface ruTorrent, qu'ils peuvent paramétrer.
Ils n'ont pas d'accès ssh. Ils ont un accès sftp restreint à leur /home
