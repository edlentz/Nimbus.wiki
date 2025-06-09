The best way to use the Voicemail to Email function is to request an email account from the customer.  Using the built in system will work for a short time until the security of the recipients email system blockes our local email.  Using a Gmail account will work but you need to enable the APP password.

Step 1: Enable "App Passwords" in Gmail
Important: You must have 2-Step Verification enabled in your Google Account.

Go to: https://myaccount.google.com/apppasswords

Select Mail for the app, and Other for the device (enter FreePBX Server).

Click Generate.

Copy the 16-character app password. You'll need it.


Step 2 In the FreePBX admin interface:

Go to Admin → System Admin → Email Setup

Choose SMTP as the mail type.

Fill in the details:

SMTP Server: smtp.gmail.com

Port: 587

Username: your Gmail address

Password: the App Password

TLS: Yes

Submit and Apply Config.

You can go to the Debug tab and send a test email to check to see if the email is delivered.

Main Page:
![image](https://github.com/user-attachments/assets/e69cbdcb-03cb-4efc-8be1-2f56bc1c9c91)

Debug page:
This page will give you the last 50 entries in the email log.  You also can sent a test message to any email you want to make sure the system is working.
![image](https://github.com/user-attachments/assets/301370d5-b49f-494f-a7d2-bce9679922d6)



