Started by configuring the supermicro.  I logged into it and went to the tab for virtual cdROM.  I then put in rackstation.cyber.local into the share host, \isos\F21\vmware_image into path to image, my cyber username and password.  The one issue I ran into is that the supermicro does not allow for the use of some special charactors in the password so I did have to change that.  Once I got passed that, I installed ESXi onto the 500GB ssd then went to the ip address and logged in once that was done.  I then went to storage and on the 1TB drive, created a new folder and loaded in all of the ISO files I would need.  I then installed VyOS and setup the IP Address, nat, and dns on it.  Once that was done, I install xubuntu and installed the updates.  I then changed the network adapter to SEC480-WAN and created a normal user and sudo user.  Finally, I used nmtui to connect to the SEC480-WAN network and I was able to browse the internet.

[Network](https://github.com/nickTeles/SEC480/wiki/Network)

[Proof Video](https://drive.google.com/file/d/1Gxu90dcDzFRXFrC6XMuXw7vlA2s1r_tp/view?usp=sharing)

[Vyos Config](https://github.com/nickTeles/SEC480/issues/1)

[xubuntu Config](https://github.com/nickTeles/SEC480/issues/2)