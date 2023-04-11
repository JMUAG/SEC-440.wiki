https://docs.google.com/document/d/1ww8fuXd3_EdjARppLuTWpCDYZkQbxkdZ6BUSdxoMib4

[Environment Setup](https://docs.google.com/document/d/1l0ROa_lKPQsI_6tjtbcw9JpLhfjrpfWcHYVExsXCWpE/edit)

Pfsense setup for network connectivity


Ssh into web01 from the lan box and then it allows you to grab the authenticator code

Web01
I went into web01 and had to follow the set of instructions in order to reset the root password
https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/
Utilized NetworkManager in order to setup the necessary routing connections
Allow ping: sudo firewall-cmd --zone=public --remove-icmp-block=echo-request.

This was incorrect because the outbound interface needs to be the WAN. after adding in my nat rules to allow port 80 for connection on my web01 device.

[Disable Root SSH](https://www.a2hosting.com/kb/getting-started-guide/accessing-your-account/disabling-ssh-logins-for-root)



[Effective TFA implementation](https://www.techrepublic.com/article/how-to-set-up-two-factor-authentication-on-centos-7/)


It was important for me to take a look at my ssh rules
I dealt with an issue involving this lab where I was unable to ssh properly and then i realized after setting up 2fa on the root account, i needed it on any other account or else I would not be able to log in properly because a challenge response was necessary.

Redundancy is key
Add the port 22 rule to the vyos2

[Vyos High Availability](https://docs.vyos.io/en/equuleus/configuration/highavailability/index.html)