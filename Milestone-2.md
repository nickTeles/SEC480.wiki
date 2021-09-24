Started With Sysprepping the DC Server so we can use it again

Installed ADDS, DNS, DHCP

For AD, I created a forest called nicholas.local on the local server (ad01) and left the rest default and set it to be a ADDS server

Commands:

install-windowsfeature AD-Domain-Services

Import-Module ADDSDeployment

Install-ADDSForest
-CreateDnsDelegation:$false
-DatabasePath “C:\Windows\NTDS”
-DomainMode “Win2016”
-DomainName “yourdomain.com”
-DomainNetbiosName “YOURDOMAIN”
-ForestMode “Win2016”
-InstallDns:$true
-LogPath “C:\Windows\NTDS”
-NoRebootOnCompletion:$false
-SysvolPath “C:\Windows\SYSVOL”
-Force:$true

install-windowsfeature DNS

install-windowsfeature DHCP

Configured DHCP to use a zone of 10.0.17.101 - 10.0.17.150

Configured A and PTR Records for dc1, vyos, and vcenter.nicholas.local

Installed Remmira on xubuntu-wan and put in my credentials, domain, and the dc1 ip address

[Video](https://drive.google.com/file/d/1BDkWVYWT4U2HNZDzJEjQsY9y48zBN_CW/view?usp=sharing)

[AD01 Config](https://github.com/nickTeles/SEC480/issues/3)
