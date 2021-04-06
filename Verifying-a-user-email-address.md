You need to run this procedure when creating the admin user. 
This is required so that we can email this address. 
Alternatively an account can be ["Moved out of SES sandbox"](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html) and email unverified addresses.

1. Log in to the AWS console
1. Open the SES service page (click the "services" drop-down and search for SES (Simple Email Service)
1. Click on "Email Addresses" and then "Verify a New Email Address"
1. Enter the admin email and click "Verify Email Address"
1. You can review the verification status. make sure the admin click the verification link and then the status should change to "Verified"
1. If you need to, after you did this, you can resend the link from the same page

