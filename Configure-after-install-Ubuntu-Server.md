### [Update source](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#update-source)  
     sudo apt-get update  
     sudo apt-get upgrade  

# [GUI of Ubuntu server](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#gui-of-ubuntu-server)  
### [Install desktop](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#install-desktop)  

     sudo apt-get install -y ubuntu-desktop  

### [Install remote desktop service](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#install-remote-desktop-service)  
     apt-get install -y xrdp  

### [Restart OS](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#restart-os)  
# [Ref](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#ref)
  
- https://my.oschina.net/houor/blog/4254292  

# [Root user login/ssh](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#root-user-loginssh)  
### [1. Set root password](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#1-set-root-password)  
     $ sudo passwd  
### [2. edit the /etc/gdm3/custom.conf, add AllowRoot=true](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#2-edit-the-etcgdm3customconf-add-allowroottrue)  

     # Enabling timed login  
     #  TimedLoginEnable = true  
     #  TimedLogin = user1  
     #  TimedLoginDelay = 10  
     AllowRoot=true  
### [3. edit /etc/pam.d/gdm-password](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#3-edit-etcpamdgdm-password)  
     auth    requisite         pam_nologin.so  
     # auth   required          pam_succeed_if.so user!=root quiet_success  
### [4. Reboot OS](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#4-reboot-os)
### [5. Modify config to enable root ssh access> edit /etc/ssh/sshd_config](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#5-modify-config-to-enable-root-ssh-access-edit-etcsshsshd_config)  
     # PermitRootLogin prohibit-password
     PermitRootLogin yes
### [6. restart ssh server](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#6-restart-ssh-server)  
     $ sudo systemctl restart sshd
# [Ref](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#ref-1)

- https://linuxconfig.org/how-to-allow-gui-root-login-on-ubuntu-20-04-focal-fossa-linux  
- https://www.opencli.com/linux/ubuntu-enable-root-login-ssh  

# [Manage network by Ubuntu GUI after install](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#manage-network-by-ubuntu-gui-after-install)

### [Issue :](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#issue-)  
     wired network shows unmanaged on Ubuntu Server desktop network option
### [Edit configure file](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#edit-configure-file)  
     sudo vi /etc/netplan/00-installer-config.yaml  

### [Add renderer settings](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#add-renderer-settings)
     # This is the network config written by 'subiquity'
     network:
       #ethernets:#
         #enp0s31f6:
           #dhcp4: true
     version: 2
     renderer: NetworkManager  
### [Apply](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#apply)  
     sudo netplan apply  

# [Ref](https://github.com/Dan-Hsu/avctrec/wiki/Configure-after-install-Ubuntu-Server#ref-2)  
- https://www.tecmint.com/set-static-ip-address-in-ubuntu/  
- https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-networking-in-ubuntu-20-04-with-netplan/  
- https://www.raytechnote.com/wired-unmanaged-after-install-ubuntu-desktop-gui-on-ubuntu-server/  