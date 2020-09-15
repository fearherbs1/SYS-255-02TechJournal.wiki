# In This Lab we will Set up our centOS linux box and Access it remotely via SSH
## Part 1 Network Setup
In order to connect to all our devices on the network, we need to assign this box an ip address
This is done by editing the /etc/sysconfig/network-scripts/ifcfg-ens192 File
Output of the file after network connection is all set up:

![](https://i.imgur.com/hQgCiLZ.png)

We can now ping Outside!

![](https://i.imgur.com/IJBBCoq.png)

## Part 2 User Creation
We then used the following commands to create our user and give it admin permissions:

1. `useradd thomas`
1. `passwd thomas`
1. `usermod -aG wheel thomas`