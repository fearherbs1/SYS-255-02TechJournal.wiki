# Here we will Secure SSH by preventing the root user from login in remotely.
## Step 1:
First we use sudo and our fav text edditor to open the SSH config file located at `/etc/ssh/sshd_config `
## Step 2:
Next we uncomment the `PermitRootLogin` setting and set it to no
## Step 3:
Finally we add a newline to the config with our username to allow us to login
`AllowUsers thomas`
## Step 4:
Save and exit our config and restart the ssh service using `sudo service sshd restart'

The root user can no login remotely as we can see from the logs!


![](https://i.imgur.com/Y7DrUqa.png)