# Issues

Any ansible playbooks I had to make I ran into many errors since any resources I found online were not formatted right or I formatted things wrong and did not have the right amount of spaces between things.  I also had an issue which I was unable to resolve where the targetted box would only reboot sometimes when the playbook would run and it would error out at the end of it.  Another issue I ran into was that the forest would not create itself on its own no matter how hard I tried to get it to happen.

# What I did

Deployed Windows Server Box

got the mac address and ran the playbook from the first video demo

Ran the playbook and put in the mac address and IP Address

started the box up

To get ssh working:

`Get-Service -Name ssh-agent | Set-Service -StartupType Manual`

`Start-Service ssh-agent`

`Add-WindowsCapability OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

Ran the script for creating a forest but had to configure parts manually still since the script seemed not to work completely

Talked with Devin in class.  Since the lab was not formatted the best, I missed the creating OU portion but he said he would count it as long as I did it manually.

# Video

[Video](https://drive.google.com/file/d/1BcH7c-Kp88_44Ow4JyF-qR0gyL2z5x0n/view?usp=sharing)