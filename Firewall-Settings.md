### Firewall settings.

Remote phones:
tcp 80 -2580  This is for the provisioning of CQ phones.
udp 5060 - 20000  This includes ports for signalling either SIP or PJsip and the ports for audio.
tcp 56222  >>>  port 22 Outside port 56222 to port 22 on th ephone system.  SSH access for CQ Simple LLC  Open to 66.188.45.2 (CQ Simple WAN IP)
4445 TCP FoP2 dashboard, Only if there are remote users for the dashboard.

If possible open these ports ONLY to the distant network WAN IP.  This would only work if the distant WAN is a static IP.