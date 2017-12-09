First register for Atlas usage.Create a new group.Once created create a new cluster.

Free tier is free ie select M0.
Entering your user name and password you will be able to deploy your cluster.

Click on the security tab to make it accessible from anywhere.
once clicked then on the IP whitelist create new IP list.And select allow access from everywhere.
Please note that, while we've labeled this as a lab, it is ungraded. This writeup is here simply to get you started on creating an Atlas cluster.

Go to https://cloud.mongodb.com/links/registerForAtlas and complete the account creation form you see on that page. Please make sure you see the message "Sign up for MongoDB Atlas" at the top of the page.
Once you have completed the registration form, in the next page that appears, you will be asked to choose a new group name. We use groups to manage access to Atlas clusters. Please use the name, m001-sandbox.
Once you have created a group, in the next page, enter the name, Sandbox for your cluster.
On the same page, select the M0 instance size. Note that the "Pricing" now changes to say "$0.00/forever". You do NOT need to enter a credit card to create a free-tier Atlas cluster (M0). They are free.
Scroll to the bottom of the cluster-creation form and enter an administrative username and password. Please enter the username, m001-student and the password, m001-mongodb-basics
Once you've entered your username and password, click Confirm & Deploy. You will need to wait a few minutes for your cluster to be spun up.
Once your cluster is ready, click on the Security tab and then on the IP Whitelist tab. Click the ADD IP ADDRESS button and, then, in the modal that pops up, click ALLOW ACCESS FROM ANYWHERE. Click the CONFIRM button and wait while the security settings for your cluster are configured.
Note that we do not generally recommend opening an Atlas cluster to allow access from anywhere. We do that for this class to minimize network issues that you might run into.


