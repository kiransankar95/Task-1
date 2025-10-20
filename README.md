# Task-1
To discover open ports on devices within the local network using Nmap, and optionally analyze packet captures using Wireshark, in order to understand network exposure and identify potential security risks.

Tools Used:
Nmap Zenmap GUI
Wireshark – For capturing and analyzing network traffic

IP Range Scanned:
Local IP Address: 192.168.37.136
Subnet Range: 192.168.37.0/24

Command Used:
ifconfig 192.168.37.136
nmap -sS 192.168.37.0/24 

Key Findings:
2 devices responded within the scanned subnet.
Device 192.168.29.1 had several open ports, including:
PORT     STATE  SERVICE
80/tcp   open   http
443/tcp  open   https
1900/tcp open   upnp
7443/tcp open   oracleas-https
8080/tcp open   http-proxy
8443/tcp open   https-alt

Other hosts had mostly filtered or closed ports with no significant exposure.

Analyzed Security Risks:-

80/tcp	http (lighttpd):
- HTTP traffic is unencrypted.
- May expose web app vulnerabilities 

443/tcp	(lighttpd w/ SSL):
- Encrypted, but security depends on TLS config.
- May be vulnerable to TLS downgrade attacks or misconfigurations.	- Use strong ciphers, TLS 1.2/1.3 only.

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
- Custom app could be vulnerable to known or 0-day attacks.
- Potential for proxy abuse or RCE.	- Identify app origin/version.
- Restrict access to known IPs.
- Review code/config if custom-built.

8443/tcp	(ssl):
- Common for admin panels, APIs, or Tomcat/JBoss.
- Could expose login endpoints or sensitive data.


Wireshark SYN Packet Filter
Filter used:
tcp.flags.syn == 1 && tcp.flags.ack == 0

Conclusion:
This task provided hands-on experience in scanning a local network and analyzing the underlying traffic. It helped:

*Identify potentially vulnerable services.

*Understand how SYN scans operate at the packet level.

*Reinforce the importance of reducing exposed ports to enhance network security.

