# Today we will set up a simple web server using apache:

## Step 1 Install apache
We can install apache using the command:

`yum install httpd -y`

and enable the service by using the command

`systemctl enable hhtpd`

## Step 2 Firewall rules:

In order to access our webserver, we need to allow the traffic through our firewall.

We can do this by using the commands:

`firewall-cmd --permanent --add-service=http`

`firewall-cmd --permanent --add-service=https`

`firewall-cmd --reload`


## We can now navigate to the ip of our apache server to see the test page!

![](https://i.imgur.com/AlBS49y.png)


