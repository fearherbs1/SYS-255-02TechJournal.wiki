# DNS + ADDS Role
## In this lab we configured our active directory domain, added some dns records for out boxes, and joined the domain with the workstation.

##  Step 1 Setting up AD
After assigning an ip address to our windows server box, we added the active directory role and promoted it to the domain controller.
This was done in the server manager as seen below: 

![](https://i.imgur.com/aITmY8Y.png)

Once That was all Set It was time to set some dns records
## Step 2 DNS
Next we added some dns records to our windows server's DNS server
this was done in the DNS manager and the Records created can be seen below:

### Forward Records:
![](https://i.imgur.com/d50gLkg.png)

### Reverse Records:
![](https://i.imgur.com/DMN0ukt.png)

We can now ping each device from its hostname and look its hostname from its ip address:

![](https://i.imgur.com/RjZ5YGP.png)

### YAY no more number memorization!

## Step 3 join the domain on our workstation:
First, We added some user accounts in AD to use to log on with our PC:

![](https://i.imgur.com/VsIOfnT.png)

Notice How 2 accounts were made, One was added to the domain admins group and has full permissions, while the other one does not.

Once that was done we can log in to our workstation, Set the DNS server to our Domain Controller's ip address <---- IMPORTANT,
and join the domain within the control panel.

![](https://i.imgur.com/lA4l4IV.png)

Now that we joined the domain, the computer will show up in AD under Computers, And we will be able to utilize our DNS records
on our workstation!

![](https://i.imgur.com/c9D2QtI.png)

![](https://i.imgur.com/nR3UBhY.png)
