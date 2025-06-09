This VPN server page is for setting up an OpenVPN server that the phones can connect to the system.  At this point ClearlyIP phones can use this for our customers.  The firewall settings for a VPN like this only requires a single port to be open to the phone system.  The phones will get an IP from the phone system and connect.

![image](https://github.com/user-attachments/assets/89dac27b-2a71-4c77-b352-ce621766eb68)

Settings page:

![image](https://github.com/user-attachments/assets/4351ad09-8723-4acc-bdc9-e72ed9bbf4d9)

Here are the instructions for setting up the VPN for Clearly IP phones


1. Configure OpenVPN Server in FreePBX:
Navigate to System Admin: Access the System Admin module within FreePBX.
Configure OpenVPN: Within System Admin, locate the OpenVPN configuration options.
Set up Server Details: Configure the OpenVPN server's IP address, port, and other relevant settings.
Create/Upload Certificate: Generate or import the necessary SSL certificate for the OpenVPN server.
Enable the Service: Enable the OpenVPN service. 

2. Configure OpenVPN Clients in User Management:
Navigate to User Management: Access the User Management module. 
Create/Edit User: Create a new user or edit an existing one. 
Access VPN Tab: Go to the VPN tab within the user's configuration. 
Enable VPN: Enable VPN for the user. 
Configure Client: Choose to use a system-generated client or a custom client configuration URL (e.g., an .ovpn file). 
Set Custom Client Location (if applicable): Provide the URL where the OpenVPN configuration file is located, allowing you to use the [mac](https://www.google.com/search?rlz=1C1VDKB_enUS1050US1050&cs=1&sca_esv=a5f19cfa0813df82&sxsrf=AE3TifMPBnzsjPbZri7NOR5mC-YpNGWkAQ%3A1749493474629&q=mac&sa=X&ved=2ahUKEwiS68WI--SNAxXajYkEHTsfH0EQxccNegQINxAB&mstk=AUtExfAtyE4KdTquS1aTT8rumUQuCa0HsKB3SOZqYIL_YWWg20P7H3GY2q1bu0_EpdMfq2MClI50Sfd4JrXh-qWCRg0i7WYrwTB_-PiqzVnN2NtS_yq-OM1O7mwga9Xxa_7SfzimfsRMKo78HzRjgqzWErNeC2usJhlRdz8J1aZicrj4ouE&csui=3) variable to insert the phone's MAC address into the URL for dynamic configuration. 

3. Configure ClearlyIP Phones:
Access ClearlyIP Device Manager: Use the ClearlyIP Device Manager to configure the phone. 
Enable VPN: Enable VPN for the phone. 
Choose VPN Client: Select the OpenVPN client you configured in User Management. 
Specify VPN Profile: If using a custom client, specify the URL or path to the OpenVPN configuration file. 
Apply Configuration: Save the changes and apply the configuration to the phone. 

4. Verify Phone Connection:
Check VPN Status:
Verify that the phone is successfully connecting to the OpenVPN server and obtaining a VPN IP address. 
Test Connectivity:
Test your VoIP calls to ensure they are working correctly over the VPN connection. 
Important Considerations:
Firewall Configuration:
Ensure that your firewall allows traffic to and from the OpenVPN port. 
Sip Settings:
You may need to configure the SIP settings on your FreePBX system to handle calls from the VPN network. 
Autoprovisioning:
ClearlyIP phones can be configured to automatically provision their VPN settings from the OpenVPN server. 
Device-Specific Instructions:
Refer to the documentation for your specific ClearlyIP phone model for detailed instructions on configuring VPN.