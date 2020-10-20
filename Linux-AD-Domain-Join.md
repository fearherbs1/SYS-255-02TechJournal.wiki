# Using the power of realmd we can join our Domain with our linux box.
## Step 1:
Install realmd and a few other tools by using:

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

## Step 2 Join Domain:
After making sure our dns server is set to our Domain controller we join the domain with this command:

`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
