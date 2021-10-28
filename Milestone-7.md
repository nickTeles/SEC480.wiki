## Reflection
Creating the new network was challenging to me.  I did not realize that in the demo videos, those were functions being used and not commands so that tripped me up for a while.  for most of everything in this lab, look at the code section since that is where most of this will be.  I decided to make a menu system because that seemed to be what would be the easiest since I cannot understand how you can run functions from a script without the script actually running.  The one thing about Ansible is that if you put the cleartext password in, it will not work.  You have to put just the encrypted password in.

## Vyos Commands I Ran
`set interfaces ethernet eth0 address dhcp`
`set service ssh port 22`
`set service ssh listen-address 0.0.0.0`

Everything else to configure it was through Ansible.

[Video Proof](https://drive.google.com/file/d/17z_SFKYJ9a_9-JN3RFLx4exW_FbTMexy/view?usp=sharing)