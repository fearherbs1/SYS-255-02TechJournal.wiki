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
2. `passwd thomas`
3. `usermod -aG wheel thomas`

Then we can log into our new user!

![](https://i.imgur.com/LnS1k4F.png)

## Part 3 DNS Record
Once our network and user is all setup, we need to go back into our domain controller and give our box a dns record.

![](https://i.imgur.com/rMxlCuB.png)

We can then ping the device via the host name from our workstation!

![](https://i.imgur.com/EpLHGVP.png)

## Part 4 SSH
Now that DNS is all setup, we can SSH into our Linux box from our workstation via power shell remotely! 

![](https://i.imgur.com/neEgw58.png)

## Part 5 3 Linux commands

Here are 3 linux commands I found while messing around in my new linux box

1. `rm` Used to delete objects and files
2. `cat` outputs contents of a file to the console
3. `ps` shows the stats of a specific process



