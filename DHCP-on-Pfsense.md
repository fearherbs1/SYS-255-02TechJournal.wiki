# Due to a failure We need to configure DHCP on another Box.
## I Chose to use our Firewall running Pfsense.

### Step 1:
We log into the Pfsense web interface and navigate to services > DHCP

![](https://i.imgur.com/ZwWAU2g.png)

### Step 2:
Next using the GUI we Configure all of our settings that were used in the previous server.
These are settings such as pool range and lease time.

![](https://i.imgur.com/TOETMt5.png)

### Step 3:
Then we save our Config and check if any leases were given out by going to Status> DHCP Leases on Pfsense!
Success!! We are back up and running.

![](https://i.imgur.com/yEsvPC2.png)

