# Virtual Firewall and Windows 10 Configuration
## In this lab we configured networking for our pf Sense box and Windows 10 box to match the network map seen Below: 
![](https://i.imgur.com/5YuTGcU.png)

### We did this by configuring the correct network interfaces for each device on VSphere.
## pfSense
Here We used the Command line Configure and Web UI to configure the router with our given ip's:

![](https://i.imgur.com/e6gm9ud.png)

And here is an example of configuring ipv4 on the LAN side Via the Web Gui

![](https://i.imgur.com/Lh6UBBL.png)

## Windows 10

On windows, All we had to do was Input The correct LAN IP:
![](https://i.imgur.com/UYBwc9Q.png) 

Once the config was complete the internet was now accessible from our windows host machine!
![](https://i.imgur.com/8isYyyi.png)

Now that everything is set up, we can now experiment with all sorts of technologies such as DNS and DHCP.
Some terms that were present in this lab were:
* “invoking PowerShell” I overthought this at first but then realized invoking just means using, so I spun up power shell and did my commands to confirm a network connection. 

* “Hops”. Hops are basically the steps a packet takes through a network via the devices it passes through.

* “VLANs” While we did not configure any here, VLANs are virtual LANs, allowing us to split up 1 lan into many segments.


