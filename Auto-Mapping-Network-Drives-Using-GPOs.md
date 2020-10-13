# Today we will be using GPOs to have a network drive connected on login!

## Step 1: Create The GPO
**First We create the GPO under our SYS 255 OU**


![](https://i.imgur.com/ntzTA1a.png)


## Step 2: Edit GPO
**Next we Edit our GPO To Connect the Sales Drive.**

![](https://i.imgur.com/mGVtLk4.png)
![](https://i.imgur.com/cByZxcR.png)


**Then we set this GPO to only the Sales-Users Group using targeting:**

![](https://i.imgur.com/I8uvHTh.png)


## Step 3 Update Group Policy and Check Results
**To Apply the Policy we run gpupdate /force on the workstation**

![](https://i.imgur.com/jC4qKyG.png)


**Then We can login as a member of the sales-users group and see the drive!**

![](https://i.imgur.com/MlA3t59.png)

**We can also see the GPO being applied using gpresult /Scope user /v**

![](https://i.imgur.com/LScD4Xe.png)




