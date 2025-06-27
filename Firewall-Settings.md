### Firewall settings.

Remote phones:
tcp 80 -2580  This is for the provisioning of CQ phones.
udp 5060 - 20000  This includes ports for signalling either SIP or PJsip and the ports for audio.

If possible open these ports ONLY to the distant network WAN IP.  This would only work if the distant WAN is a static IP.