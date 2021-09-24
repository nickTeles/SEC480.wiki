Started With Sysprepping the DC Server so we can use it again

Installed ADDS, DNS, DHCP

For AD, I created a forest called nicholas.local on the local server (ad01) and left the rest default and set it to be a ADDS server

Configured DHCP to use a zone of 10.0.17.101 - 10.0.17.150

Configured A and PTR Records for dc1, vyos, and vcenter.nicholas.local

Installed Remmira on xubuntu-wan and put in my credentials, domain, and the dc1 ip address

[Video](https://drive.google.com/file/d/1BDkWVYWT4U2HNZDzJEjQsY9y48zBN_CW/view?usp=sharing)

[AD01 Config](https://github.com/nickTeles/SEC480/issues/3)
