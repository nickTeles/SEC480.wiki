# Join AD in vSphere

In Vcenter, Menu > Administration > Single Sign On > Configuration > Active Directory Domain > Join AD

Put in credentials and use default information

Then reboot

# Login Using Domain Credentials

Login and go to Menu > Administration > Single Sign On > Configuration > Identity Sources > Add Identity Source

Default options are fine as long as the correct domain is there

Then go to Menu > Administration > Single Sign On > Users and Groups > Groups > Administrators > Add Members

Change domain to the domain you added (nicholas.local in my case) and search for the domain admin group and add that then hit save

Log out and try to log back in to see if it worked

![](https://user-images.githubusercontent.com/54775517/135371685-d42094f8-7cbb-41c1-a73e-caf3b9a66443.PNG)

# Licensing

To License vSphere:

Right click on the vcenter host in host view and choose Assign License

Go to New License and add the details needed and hit ok

To license the ESXi server, same idea.  Work down the higherarchy until you see the ESXi server and hit Assign License and put the details in.

# Centos7 Config for Base snapshot

Install and configure Centos7:

Run the installer

install Infistructure Server and not just minimal installation

After installation, run `yum update`

Then run `sys-unconfig` which will prep the system and shut it down so the user can snapshot it

# Xubuntu Setup to Manually Create a Linked Clone

On xubuntu-wan,

Run `snap install powershell --classic` to install powershell and `pwsh`to run it

In powershell, run `Install-Module VMware.PowerCLI -Scope CurrentUser` to install PowerCLI

Run Get-Module VMware.PowerCLI to make sure it installed

Creating Fog:

`$base_vm = Get-VM -Name Centos7.2009.base`

`$snapshot = Get-Snapshot -VM $base_vm -Name "Base"`

`$vmhost = Get-VMHost -Name 192.168.3.126`

`$dstore = Get-DataStore datastore2-super7`

`$newvm = New-VM -Name "fog" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore`

`$newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false`

`$newvm | Start-VM`

[Proof Video](https://drive.google.com/file/d/1aKtM0PTEmEgWTrUnWaA1M-rJf6SHmBwd/view?usp=sharing)

[Walkthrough](https://drive.google.com/file/d/17e-QtyrnjvS6snz4SKvJZoned0jkJk0w/view?usp=sharing)