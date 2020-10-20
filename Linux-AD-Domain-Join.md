# Using the power of realmd we can join our Domain with our linux box.
## Step 1:
Install realmd and a few other tools by using:

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

## Step 2 Join Domain:
After making sure our dns server is set to our Domain controller we join the domain with this command:

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

We can check our results by running:

`realm list`

![](https://i.imgur.com/FE5Ctro.png)


### We can also see our server in our Windows AD domain tool aswell.

![](https://i.imgur.com/s9bYF3U.png)


