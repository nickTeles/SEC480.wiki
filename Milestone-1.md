# SuperMicro Configuration

Started by configuring the supermicro.  

I logged into it and went to the tab for virtual cdROM.  

I then put in rackstation.cyber.local into the share host, \isos\F21\vmware_image into path to image, my cyber username and password.  

💡 Very Important for the SuperMicros that passwords do not have certain special charactors in them!!!!

The one issue I ran into is that the supermicro does not allow for the use of some special charactors in the password so I did have to change that.  

Once I got passed that, I installed ESXi onto the 500GB ssd then went to the ip address and logged in once that was done.  

I then went to storage and on the 1TB drive, created a new folder and loaded in all of the ISO files I would need.  

# VyOS

I then installed VyOS and setup the IP Address, nat, and dns on it. 

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 10.0.17.0/24`

`set nat source rule 10 translation address masquerade`



`set protocol static route 0.0.0.0/0 next-hop 192.168.3.250`


`delete interfaces ethernet eth0 address dhcp`

`set interfaces ethernet eth0 address 192.168.3.47/24`

`set interfaces ethernet eth1 address 10.0.17.2/24`


nat

![](https://user-images.githubusercontent.com/54775517/134712687-8386c508-fa3f-4e5f-8d20-7906aadf9cec.PNG)

static route

![](https://user-images.githubusercontent.com/54775517/134712860-4f8b37bb-d24c-44d9-a8f7-48b471657d51.PNG)

Vyos IP

![](https://user-images.githubusercontent.com/54775517/134713068-b5cf3343-d87c-4e13-a144-4d7db1584bc0.PNG)


# Xubuntu 

Once that was done, I install xubuntu and installed the updates.  

I then changed the network adapter to SEC480-WAN and created a normal user and sudo user.  

Finally, I used nmtui to connect to the SEC480-WAN network and I was able to browse the internet.


Xubuntu IP Address Information

![](https://user-images.githubusercontent.com/54775517/134713505-d0074d3b-20f2-4665-be05-aeeed5ff40bb.PNG)

[Network](https://github.com/nickTeles/SEC480/wiki/Network)

[Proof Video](https://drive.google.com/file/d/1Gxu90dcDzFRXFrC6XMuXw7vlA2s1r_tp/view?usp=sharing)

