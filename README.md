# Task-1
To discover open ports on devices within the local network using Nmap, and optionally analyze packet captures using Wireshark, in order to understand network exposure and identify potential security risks.

Tools Used:
Nmap Zenmap GUI
Wireshark – For capturing and analyzing network traffic

IP Range Scanned:
Local IP Address: 192.168.29.1


Command Used:

nmap -sS 192.168.29.1 

Key Findings:

2 devices responded within the scanned subnet.

Device 192.168.29.1 had several open ports, including:

PORT____           STATE_____       SERVICE

80/tcp__        open__          http

443/tcp__        open__          https

1900/tcp__       open__          upnp

7443/tcp__       open__          oracleas-https

8080/tcp__       open__          http-proxy

8443/tcp__       open__          https-alt

Other hosts had mostly filtered or closed ports with no significant exposure.

Analyzed Security Risks:-

80/tcp	http (lighttpd):
- HTTP traffic is unencrypted.
- May expose web app vulnerabilities 

443/tcp	(lighttpd w/ SSL):
- Encrypted, but security depends on TLS config.
- May be vulnerable to TLS downgrade attacks or misconfigurations.

1900/tcp (upnp):		
- UPnP is insecure by design when exposed.
- Often abused in DDoS reflection attacks.
- May expose internal services/devices.	

7443/tcp	(ssl):
- Unknown service, encrypted.
- Might be an admin interface or Oracle component.
- May expose sensitive APIs or config panels..

8080/tcp (http): 	
- May expose web management interface or proxy service.


8443/tcp	(ssl):
- Could expose login endpoints or sensitive data.


Wireshark SYN Packet Filter

Filter used:

tcp.flags.syn == 1 && tcp.flags.ack == 0

Conclusion:
This task provided hands-on experience in scanning a local network and analyzing the underlying traffic. It helped:

*Identify potentially vulnerable services.

*Understand how SYN scans operate at the packet level.

*Reinforce the importance of reducing exposed ports to enhance network security.

