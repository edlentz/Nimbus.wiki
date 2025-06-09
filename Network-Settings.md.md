This is where th elocal address for the Nimbus is programmed.  For the Cloud systems   ***  DO NOT MAKE CHANGES HERE! ***.  On prem systems have a default of 192.168.1.245/24
The network Interface is always eth0
Ip assignment is alwways static
Start Automatically is always YES

Unless you REALLY know what you are doing DO NOT create a Wireless interface or Create a new Interface.

![image](https://github.com/user-attachments/assets/20ce4e8d-4f95-41b0-aa95-e2d9bfc542fe)


Notice the IP, subnet mask, and gateway are greyed out?  That is because this system is a cloud system and you cannot change those settings.  With an On Prem system you can change those all you like.  Just make sure you have it right before you click submit!  It is also set to DHCP which an On Prem is set to static.