# In This lab we will be installing and setting up the DHCP Service on our CentOS box
## Part 1 DHCP Installation & config
First We log into centOS and install DHCP using
`sudo yum install dhcp`
Once that is done we need to open our config file and enter our settings:


![](https://i.imgur.com/mZlwlYb.png)

Next we configure our firewall to allow dhcp traffic through by using these commands
1. `firewall-cmd --add-service=dhcp --permanent`
2. `firewall-cmd --reload`

Finally we start the service and DHCP is good to go!
![](https://i.imgur.com/K09vIjA.png)

