# OpenVPN

![copie d'écran](http://img11.hostingpics.net/pics/382170Capturedcran20170207160216.png) === OpenVPN ==> ![copie d'écran](http://img11.hostingpics.net/pics/305595Capturedcran20170207155711.png)

### VPN installed with the Angristan's script (MIT  License),
##### With his kind permission. thanks to him.

Github repository: https://github.com/Angristan/OpenVPN-install  
Angristan's blog: https://angristan.fr/installer-facilement-serveur-openvpn-debian-ubuntu-centos/


Excellent script focused on security, allowing a issue-free installation on servers Debian, Ubuntu, CentOS et Arch Linux.

On HiwsT-util.sh. __After activating the firewall,__ choose _'Install/uninstall OpenVPN'_  
- At first pass the script
  * Install OpenVPN,
  * Creates certificate and keys for a user,
  * Server setup
  * Add iptables rules. It provides a client configuration file placed in the ad hoc user directory.
  * If necessary, think to copy it to the user's directory so that the user can retrieve it by sftp.
- To following passages the script offer you  
  * To remove an existing certificate, prohibiting the use of VPN for this user.  
  * Add a certificate: new user.
  * Uninstall OpenVPN

__At the question__ `Tell me a name for the client cert`  
give the name of the linux user to what is intended the vpn if you share your server, it will be more convenient!

### Installing an OpenVPN Client  
Locally following your OS
#### linux
cf. [openvpn.net](https://openvpn.net/index.php/access-server/docs/admin-guides/182-how-to-connect-to-access-server-with-linux-clients.html)  
- Install openVPN  
`sudo apt-get install openvpn`  
- Check  
`openvpn --version`  
- Retrieve your configuration file from server  
`scp -P<ssh port> <user>@<IP>:/home/<user name/file name>.ovpn <path/where/you/want/locally>`  
_'P' in uppercase_  
- Run  
`nohup sudo openvpn --config <path/where/you/want/locally/file name>.ovpn`  
_nohup allows to close the terminal without killing the process_

#### windows, Mac OSX, androïd...
Many tutorials available  
cf.  [openvpn.net](https://openvpn.net/index.php/access-server/docs/admin-guides/395-how-to-install-the-openvpn-client-on-windows.html)  
[openVPN GUI Windows](https://github.com/OpenVPN/openvpn-gui/)  
and so on...
