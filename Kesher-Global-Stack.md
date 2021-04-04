The Kesher Global stack is a CDK app that you need to deploy once. if you try to deploy it a second time it will fail since the domain already exist. 

Before deploying the stack for the first time, review and update the `global-stack-settings.json` file and update the domain name that you wish to purchase and deploy. 

The code restricts the use of a .com domain which is one of the cheapest domain names (12$/year, the cheapest is .net with 11$).
Note that once you deploy this stack you actually purchase this domain name. 

Deploy by running:

`./deploy-global.py`

A registered domain name is required to send and receive email with the SES (simple email service).
See [Kesher Email Services wiki](https://github.com/CyberArkForTheCommunity/kesher-backend/wiki/Kesher-Email-Services) for more info.