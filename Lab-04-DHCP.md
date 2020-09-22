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

## Part 2 Client Connection
To make sure everything is working, we remove the static settings from our windows client and wait a few seconds...

Success! our windows box has an ip address and the DHCP sever logged the entry!


![](https://i.imgur.com/u5t3SKS.png)


![](https://i.imgur.com/dxnrwfX.png)


## Part 3: Three other items related to DHCP
### 1.) DHCP Reservations
DHCP reservations are used when it is critical that the ip address of a particular machine does not change.
This can be used on webservers, fileservers, ect.
When a DHCP reservation is made, only the host with that particular mac address can use that ip address.
This prevents the DHCP server from giving it out to another host and messing up all configurations that were done for other services on an IP basis.
### 2.) BOOTP Protocol (Bootstrap)
BOOTP is in short a more legacy version of DHCP
It works in a similar manner as dhcp.
1. BOOTP request is sent out over the network (contains the users MAC address)
2. The BOOTP server replies with network information for the client to use
3. The BOOTP server ALSO gives the client access to its boot image so the client can start its operating system
The RFC numbers for BOOTP are 951 and 1084
While DHCP is used 99% of the time, BOOTP is still used in some legacy networks. 
### 3.) DHCP Failover
To provide redundancy, DHCP Failover can be configured on various servers.
This configuration allows 2 or more DHCP servers to control the same pool of addresses. 
This will prevent new clients from not being able to obtain ip addresses if the dhcp server goes down.
This is configured by setting up "DHCP peers".
This allows the servers to communicate about various dhcp data.
Then a primary and secondary dhcp server is selected.
The secondary can then take over if the primary goes down.
