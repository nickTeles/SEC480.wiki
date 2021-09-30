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

![](https://user-images.githubusercontent.com/54775517/134714142-fd82f271-f92d-42cf-8ed6-48fa87931748.png)

Configured A and PTR Records for dc1, vyos, and vcenter.nicholas.local

![](https://user-images.githubusercontent.com/54775517/134714032-5e8e7b83-9446-48e7-b4a2-4ee356950ed1.png)

![](https://user-images.githubusercontent.com/54775517/134714080-641d572d-d2a5-4892-8258-db61c3662aab.png)

Installed Remmira on xubuntu-wan and put in my credentials, domain, and the dc1 ip address

[Video](https://drive.google.com/file/d/1BDkWVYWT4U2HNZDzJEjQsY9y48zBN_CW/view?usp=sharing)