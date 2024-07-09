Network Topology
Star topology according to Zenmap/Nmap command and the following screenshots. A star topology is a network structure where each device and connection point are connected to a central hub.(localhost)













Vulnerabilities in this sample network:
	-Open SSH(22) ports on 3 hosts 
		Open SSH ports, or secure shell ports, are particularly vulnerable to brute force attacks on the command line access which is typically used to login to a system 
	-Open FTP(21)ports on 1 host
		Regular FTP, or File transfer ports, do not encrypt data in motion, leading to potential data interception attacks. 
-HTTP(80) open port
	When a client wants to use a web resource, it sends an HTTP request to ta specific port (usually port 80 for HTTP or port 443 for HTTPS).   The system is using Port 80; the more vulnerable option, as it transfers unencrypted data. Port 80 is especially vulnerable to cross-site scripting, SQL injections, cross-site request forgeries and DDoS attacks.






C. Wireshark analysis
On PCAP FILE 1, The presence of Syn Packets with a destination of HTTP port 80  indicate a stealth scan against the unsecured vulnerable HTTP port. (TechTarget)
The presence of connections and packets to an exterior network outside of the typical IP range
(10.168.27.0/24) is typical
10.16.80.243 is not within this range

D. Implications of not addressing anomalies found in wireshark  
Stealth scans are techniques designed to evade detection by automated systems.This includes footprinting, figuring out the operating system and whether its out of date for example, and essentially, a stealth scan is performing reconnaissance on the network in preparation for a full blown attack and exploit on a vulnerability detected by said stealth scanning.
If the exterior network is not identified as friendly or authorized;(for example, singled out as  Pentester) it could be a part of a genuine issue of compromise. In fact, its likely this network(10.168.27.132) is the potential attacker.

E - Solutions to Wireshark Anomalies 
Wireshark Anomaly - Footprinting Attempt: To address the hostile scanning, the first thing to do is; Detect the presence of a possible attack. Detecting the fact that the network is under a preliminary recon attack; being footprinted and scanned, allows us to prepare our defenses and target what needs to be hardened on the network. Since Port 80 is the target of the reconnaissance scanning, we know where the attack is in the kill chain. (Reconnaissance). By DISABLING or MINIMIZING the use of unsecure HTTP connections, as based on the information provided the attack has not progressed further, we have addressed the issue before it progresses. (Lockheed Martin Kill Chain, 2011)

Wireshark Anomaly - Unauthorized External Connections To address the unauthorized connections to an exterior network; proper firewall settings could be implemented to filter TCP packets from this IP address to vulnerable unsecured ports, removing any potential for an attack before it begins. “Firewalls at the network perimeter should block all incoming traffic to networks and hosts that should not be accessible from external networks.” (National Institute of Standards and Technology, 2009, p. 4-1)

SSH Vulnerability Solution: Change the default SSH port. Reconfigure firewall to only allow SSH connections from authorized IP addresses and ranges. “.... permitting only authorized originators to attempt device management access. This ensures that the processing of access requests is restricted to an authorized source IP address, thus reducing the risk of unauthorized access and the exposure to other attacks, such as brute force, dictionary, or DoS attacks.” (Center for Internet Security, 2021, p. 72)

FTP Vulnerability Solution: Disable the use of unsecured FTP outright, and seek another solution such as SFTP.  “File Transfer Protocol (FTP), and peer-to-peer networking are examples of protocols organizations consider preventing the use of, restricting, or disabling.” (National Institute of Standards and Technology, 2020, p. 23)

HTTP Vulnerability Solution: Implement HTTPS supplemented by certificate-based security. The National institute of technology explicitly provides a Web Server Security Checklist, “….a combined version of the individual security checklists” found in the NIST document.  It recommends to use secure protocols whenever possible, including “..HTTPS.” (National Institute of Standards and Technology, 2012, p. 128)
F - Sources

Center for Internet Security. (2021, April 1). CIS Cisco Firewall v8.x Benchmark (Version 4.2.0). Retrieved from[ https://www.cisecurity.org/benchmark/cisco](https://www.cisecurity.org/benchmark/cisco)
Lockheed Martin Corporation. (n.d.). Cyber Kill Chain®. Retrieved from[ https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
Microsoft. (n.d.). Virus alert about the Win32/Conficker worm. Retrieved from[ https://support.microsoft.com/en-au/topic/virus-alert-about-the-win32-conficker-worm-73e7df59-ec59-d474-bbe8-1f06b7caef60](https://support.microsoft.com/en-au/topic/virus-alert-about-the-win32-conficker-worm-73e7df59-ec59-d474-bbe8-1f06b7caef60)
National Institute of Standards and Technology. (2009). Guidelines on Firewalls and Firewall Policy (NIST Special Publication 800-41 Rev. 1). Retrieved from[ https://csrc.nist.gov/pubs/sp/800/41/r1/final](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
National Institute of Standards and Technology. (2012). Guidelines on Securing Public Web Servers (NIST Special Publication 800-44 Revision 2). Retrieved from[ https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-44ver2.pdf](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-44ver2.pdf)
National Institute of Standards and Technology. (2020). NIST Special Publication 800-171 Revision 2. Retrieved from[ https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-171r2.pdf)
Netwrix. (2022, August 4). Open Port Vulnerabilities List. Netwrix Blog. Retrieved from[ https://blog.netwrix.com/2022/08/04/open-port-vulnerabilities-list/](https://blog.netwrix.com/2022/08/04/open-port-vulnerabilities-list/)
TechTarget. (n.d.). SYN Scanning. Retrieved from[ https://www.techtarget.com/searchnetworking/definition/SYN-scanning](https://www.techtarget.com/searchnetworking/definition/SYN-scanning)