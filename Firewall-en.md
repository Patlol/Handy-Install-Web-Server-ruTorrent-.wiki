With **HiwsT-util.sh** it's possible to easily activate iptables with open ports to ssh, sftp, rutorrent and Webmin.

:warning: **__Activate the firewall before installing openVpn__**

## UFW
_Uncomplicated FireWall_

Developed to ease iptables firewall configuration, ufw provides a user-friendly way to create an IPv4 or IPv6 host-based firewall.  _(ubuntu.com)_

For more information see:  
[Debian wiki](https://wiki.debian.org/Uncomplicated%20Firewall%20%28ufw%29)  
[and help ubuntu](https://help.ubuntu.com/community/UFW)  
Without forgetting `man ufw`   
[Theoretical introduction (in french)](https://inetdoc.net/guides/iptables-tutorial/tcpiprepetition.html)

### Tips

To see **active** services on your server:  
`sudo service --status-all`  
To see all services available:  
`less /etc/services`  
_These are the services with their theoretical ports. For example, 22 for ssh _  

![screenshot](http://img15.hostingpics.net/pics/329724firewall.png)  
![screenshot](http://img15.hostingpics.net/pics/172443firewall2.png)
