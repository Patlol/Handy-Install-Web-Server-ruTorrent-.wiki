Avec le script **HiwsT-util** il est possible d'activer facilement iptables avec les ports nécessaires à ssh, sftp, rutorrent et Webmin ouverts.

:warning: **__Activer le firewall avant d'installer openVpn__**

Il se trouve dans /home/utilisaterur/HiwsT Le lancer en sudo  
`sudo HiwsT-util.sh`

## UFW
_Uncomplicated FireWall_

UFW est un nouvel outil de configuration simplifié en ligne de commande de Netfilter, qui donne une alternative à l'outil iptables _(ubuntu.fr)_

Pour toutes infos voir  
[Article sur debian facile](https://debian-facile.org/doc:systeme:ufw)  
[et ubuntu.fr](https://doc.ubuntu-fr.org/ufw)  
sans oublier `man ufw`   
[Un peu de théorie](https://inetdoc.net/guides/iptables-tutorial/tcpiprepetition.html)

### Astuces

Pour voir les services **actifs** sur votre machine :  
`sudo service --status-all`  
Pour voir tous les services disponibles :  
`less /etc/services`  
_Ce sont les services avec leurs ports théoriques. Par exemple 22 pour ssh_  

![copie d'écran](http://img15.hostingpics.net/pics/329724firewall.png)  
![copie d'écran](http://img15.hostingpics.net/pics/172443firewall2.png)
