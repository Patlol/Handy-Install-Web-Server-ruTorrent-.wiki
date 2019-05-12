# OwnCloud 10.1.1: A safe home for all your data

### Access and share your files, calendars, contacts, mail and more from any device, on your terms

[![copie d'écran ownCloud](png/serverwebui.png)](https://owncloud.org/)  

### Particularities of ownCloud installation with Hiwst-util:
The ownCloud admin user ID and password is same that the main Linux user.  

1- At first you choose:
- the name and password of the mysql administrator of the ownCloud database, by security different from the root administrator of mysql.
- the max files size downloadable in your ownCloud data directory (depending on the space available).
- your ownCloud data directory location (depending on the partitions organization of your server).
- the activation of the application *External storage support* to integrate your *ruTorrent* directory *downloads* into the data directory of ownCloud.
- installation of the application *Audioplayer*.  

**Consult the help of the input form**  

2- Making ownCloud Faster Through APCu + Redis php Caching.  
3- Install Postfix and mailutils.  
4- Establishment of a mechanism based on *iwatch* to automatically update the audioplayer catalog each file change in the data directory (and ruTorrent downloads files if *files_external* on). You will nevertheless need to refresh the web page with F5.  
![capture d'écran](https://github.com/Patlol/Handy-Install-Web-Server-ruTorrent-/wiki/png/HiwsTU-OC.png)

### ownCloud: your self-hosted file sync and share solution.

ownCloud is open source file sync and share software for everyone from individuals operating the free ownCloud Server edition, to large enterprises and service providers operating the ownCloud Enterprise Subscription. ownCloud provides a safe, secure, and compliant file synchronization and sharing solution on servers that you control.  

You can share one or more files and folders on your computer, and synchronize them with your ownCloud server. Place files in your local shared directories, and those files are immediately synchronized to the server and to other devices using the ownCloud Desktop Sync Client, Android app, iOS app or BlackBerry.


[Community](https://owncloud.org/contribute)  
ownCloud is developed in a transparent and inviting way by the open source community.

Privacy  
ownCloud keeps your files secure and private - you decide where you host your data.

[Flexibility](https://owncloud.org/features)  
ownCloud is extensible with new functionality to provide all you need to live your digital life.


[owncloud.org home page](https://owncloud.org/)  
[Documentation](https://doc.owncloud.org/server/latest/user_manual/)  
[Desktop and mobiles synchronization clients](https://owncloud.org/install/#install-clients)
