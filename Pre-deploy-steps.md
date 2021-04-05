First deploy the global stack. This will never be deployed more than once.

Run:

`cdk deploy --app cdk_global/app.py`

This will deploy MX records for your domain, which will allow us to send and receive emails using this domain name.
Since these are DNS records, they may take some time to propagate. 
