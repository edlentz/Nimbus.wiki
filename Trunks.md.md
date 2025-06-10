Trunks are usually SIP or IAX (IAX trunks are special trunks to connect two Asterisk systems together so they can intercom between themselves and also share resources).  These trunks are in addition to trunks from the DAHDI cards.
![image](https://github.com/user-attachments/assets/d990bd79-aa78-4537-883d-11eefe1be21e)

The trunk name and the Outbound CallereID are important.  There ia also a Disable trunk.  This is handy when you want to force the trunk to reconnect to the provider.
![image](https://github.com/user-attachments/assets/75648dce-77ad-4b24-b7a8-1ab65b7d9c0e)

The trunk setting for outgoing and incoming are similar in some instances.  These peer details are extremely important without even one of these entries the trunk will fail.  Each provider requires different settings.  So if you need to setup a trunk you are unfamiliar with, seek out the trunk provider tech supprt for an example setup for Freepbx.
![image](https://github.com/user-attachments/assets/6225fa30-609b-44fd-8dc8-7196e22973db)

![image](https://github.com/user-attachments/assets/5de5876f-fc25-4c6b-aa99-8a5611fd2af4)

There are two different connections for SIP trunks as far as security is concerned.  The first is Registration based.  For the peer details a username and password are used to authenticate to the provider.  This method allows the WAN address of the local network to change and the trunks will connect.  The second is called Ip Authentication.  The WAn of the system is a static IP address.  The provider is given this IP and will only allow a conection from that address.  This is the type of connection the example is using above. 



