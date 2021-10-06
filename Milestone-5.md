# Installing Fog

Make sure there is a second drive on the system

use mkdir to create a directory called images

use fdisk to create a new partition

`fdisk /dev/sdb`

when prompted, type n for new partition

then p for primary partition

then w to write it to the disk

once that is done, open the fstab file using `nano /etc/fstab`

add a line at the bottom that says

`/dev/sdb1 /images ext4 defaults 0 0`

save and exit

then run `mount -a` to mount it

editing the fstab file allows the partition to always be mounted to the /images directory on every boot

disable seLinux by using `nano /etc/selinux/config`

change selinux=enforcing to selinux=disabled

install git using `yum install git`

then run `git clone https://github.com/FOGProject/fogproject.git` to clone the repository

change directory to /fogproject/bin

then run `./installfog.sh`

once install is complete, the screen should look like this

![](https://user-images.githubusercontent.com/54775517/136264570-5d1e8240-d3e5-488d-a4b0-cbdf03bf78a0.png)

once you advance from this screen, it will take some time and at the end ask you to put in a password

after that, make sure you have firewall rules for allowing dhcpv6-client, ftp, https, mysql, nfs, proxy-dhcp, rpc-bind, ssh, and tftp

Create an A and PTR record in DNS

Deliverable 1: Dashboard with DNS name in URL

![](https://user-images.githubusercontent.com/54775517/136280639-2b83737f-9927-44b1-b2c7-9717bfe0c333.png)

on AD01, add DHCP rules 66 and 67 and put the information from the fog screen pictured above in for the values

the rules are under DHCP > dc1 > IPv4 > scope options

# Using Fog with Xubuntu

## Setting up for Fog

`$vserver="vcenter.nicholas.local.nicholas.local"`

`Connect-VIServer($vserver)`

`Get-VM` to check the connection after putting in credentials.  Should come back with all the VMs on the server

`$vm=Get-VM -Name xubuntu-wan`

`$snapshot = Get-Snapshot -VM $vm -Name "Base"`

`$vmhost = Get-VMHost -Name "192.168.3.126"`

`$ds = Get-DataStore -Name datastore2-super7`

`$linkedname = "{0}.linked -f $vm.name`

`$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

`$newvm = New-VM -Name xubuntu-20.04-base" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

`$newvm | new-snapshot -Name "Base"`

`$linkedvm | Remove-VM`

After doing the same commands to create a linked clone off the clone made before but calling it xubuntu-capture-target, log into fog, go to images > create new image and call it xubuntu-20.04 change it to linux and change the storage to single disk (not resizable) (2) and hit create

## Setting up Fog to Capture and Deploy

Boot the xubuntu-capture-target after forcing it into the bios in the VM settings

Change the boot order to make it boot to network first

Save and Exit

When fog boots, choose quick registration and inventory 

when done shut it down before it boots to the hard disk

xubuntu-capture-target fog capture

![](https://user-images.githubusercontent.com/54775517/136294440-6b9e2e34-dc20-4e9e-a584-fc540f54593b.png)

xubuntu-20.04 fog image proof

![](https://user-images.githubusercontent.com/54775517/136294650-bf829c83-17db-46a0-a23f-4b2969a59ca1.png)

fog deployment of xubuntu

![](https://user-images.githubusercontent.com/54775517/136295103-001a0907-2e63-4acb-a217-1c34f81fd916.png)

## Configuration of another OS in Fog

Same steps Apply as before

![](https://user-images.githubusercontent.com/54775517/136297322-92f28169-fdbf-49ff-9918-b63292603ff8.png)

![](https://user-images.githubusercontent.com/54775517/136297528-f30d2425-8deb-47d4-9046-3ee7639409e8.png)

![](https://user-images.githubusercontent.com/54775517/136297999-7748772f-d6c6-4227-a999-cbf4b623f926.png)

## Video Demonstration

[Video](https://drive.google.com/file/d/1egnh5l6r1UPZ1lM-zr58gfqRo6PtzeLo/view?usp=sharing)