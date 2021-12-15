# Issues

There were many issues with the syntax and formatting of ansible playbooks.  There were many errors relating to that.

# FS1 Config

Put up a new Windows Server Core box

Got the MAC address of it

Ran the playbook from Milestone 10 to give a static IP to the box

Running 480-utils, I started the box up

`Get-Service -Name ssh-agent | Set-Service -StartupType Manual`

`Start-Service ssh-agent`

`Add-WindowsCapability OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

Run the ssh setup script from gmcyber

Ran the windows-networking playbook after creating a new inventory file for 10.0.5.6 instead of 10.0.5.5 and changing the hostname to set a static IP

I added a named domain admin

domain-joiner.yaml took me a while to get but to see the specifics of it, look at the domain-joiner.yaml file in this repo

#WKS Config

Set up a Windows 10 box

`Get-Service -Name ssh-agent | Set-Service -StartupType Manual`

`Start-Service ssh-agent`

`Add-WindowsCapability OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

run the ssh setup script from gmcyber

Shutdown the machine

run the 480-utils script and create a linked clone of wks01 and call it wks02

start both boxes up

create a new ansible inventory file with both boxes in it and the hostnames

run the domain-joiner.yaml

windows-remote-access.yaml was hard to create but I was able to create it.  For the script, look at the script in the repo

Same is true with the script to install software.  I ended up finding that I could use chocolatey to install software and used that

# Video

[Video](https://drive.google.com/file/d/1K53su0xjSScPTm1lCGF4C61a_Uisbw-k/view?usp=sharing)