Charles Brooks
C844

WLAN AND MOBILE SECURITY PLAN


A  Common vulnerabilities regarding Wireless Security in a Company environment

	1 .There are no mentions of the existing infrastructure involving VLANs, or network segmentation based on user role within the company, floor, etc
2. An outdoor patio wireless access point is vulnerable to physical tampering, as there is no mention of a gate, or camera to deter or physically prevent such acts. An outdoor access point can also propagate signals to a bad actor in the near vicinity.


B.  Vulnerabilities facing mobile devices

Theft and tampering. Both on the road, and in the shared space office; there are no mentioned controls for dealing with a stolen device. There is nothing stopping someone from taking a device from someone in another department or role while in the office, or having their device lost on the road.
There is nothing preventing or stopping the connection of company mobile device to an unsecured network while on the road, leading to possible exfiltration of data. Just because the device is company issued does not mean it has mobile device management, secure device configuration. There isn't any mention of any encryption technology while using a public network on the road.


C.  Solutions to wireless lan vulnerabilities:

WLAN Vulnerability Solution:Segmenting the network would be the first step to securing the network; and scaling for the company long-term. It is possible to use the already existing switch to do so. The company building is large enough and has enough floors, including an unused floor; that the departments could be organized in a way that each access point could use a different VLAN based on role.
WLAN Vulnerability Solution:To secure an outdoor wireless access point; gates, fences, and a camera could all be deterrence and physical controls that could outright deny unauthorized access to the AP. However, as an access point signal can propagate far outside the company premises if it is outdoors; designing the patio in a way that it is either enclosed and limits the signal projection is recommended or, if that is not possible, consider removing the outdoor access point altogether.
WLAN Vulnerability Solution: Mac Address filtering can address device creep. This is a form of device inventory checking; which accounts for what devices should be on the network at any given time; especially in a company.
WLAN Vulnerability Solution: Using the existing wireless controller to audit and detect rogue access points
Mobile Device Vulnerability Solution: To protect against theft, a mobile device management system, such as Microsoft Intune; usable on the mobile company devices,  could be used to lock, remote wipe, and track any stolen or unaccounted for device.
Mobile Device Vulnerability Solution:To protect against bad actor while using a mobile device on a unsecure network. An application such as Cisco Anyconnect can protect the corporate devices while they are on the move. As a VPN; it would encrypt traffic from mobile devices.

D. Preventative regulations for small medium enterprises:

Preventative Regulations that could be used by a SME like Alliyah include SOX, or Sarbanes-Oxley act. In preparation to become a publicly traded company in the future; it would be ideal for Aliahya to implement internal controls that relate to the auditing of IT systems, including infrastructure, WLANs, and mobile device management. Under SOX regulation. the company is required to retain relevant auditory records, “including electronic records.”(Sorbanes Oxley, 2003). This would mean the company needs it’s IT assets and their management to be in compliance. Financial information systems design is also referenced in the Sarbanes-Oxley act in section 201.  As SOX auditor and consultant Vice Vicente states; “..an Internal Control report that outlines management’s obligation to maintain an effective internal control framework, an evaluation of the framework’s effectiveness, and any gaps in those controls” (Vicente, 2023)  is an essential part of the auditing and compliance process. Additionally, independent external auditors must attest to the integrity of the company’s claim that effective internal controls are in place. 
Furthermore, a company like alliaha in the year 2024 most likely captures and holds financial data from consumers as a part of a monetization strategy; or may plan to. This would imply that PCI DSS would also be a regulation that influences the companies prevention strategy. PCI DSS compliance implies “Expanded multi-factor authentication requirements. • Updated password requirements. • New e-commerce and phishing requirements to address ongoing threats” (PCI DSS, 2022)


E. Mobile Device Management solutions

Mobile device management can be implemented even on BYOD devices to protect data and instill secure configuration. This would require employees to sign over the right for the company to wipe and track their BYOD device in the event it was lost for any reason. As NIST proclaims, “....enterprises established boundaries to separate their trusted internal IT network(s) from untrusted external networks. When employees consume and generate corporate information on mobile devices, this traditional boundary erodes. (NIST, 2014)
However, this shouldn't explicitly limit the ability to use BYOD from the company perspective; unless employee compliance with the rules was found to be an issue within this specific company. It is possible to “turn theoretical security controls into designs that ensure ease of use for both the employee and the enterprise..” by following the functional characteristics table found in “Mobile Device Security for Enterprises” by NIST.

Additionally, NIST recommends device enrollment; (NIST, 2014). This could include verifying BYOD enrolled devices against a mac address filter, designating pre-accepted devices to connect to the network. Combined with policies that ensure that the “...company should not be able to monitor and/or report personal activity or capture personal information such as non-corporate account authentication credentials, contacts, phone logs or text messages..” (NIST, 2014) with proper MDM solutions on designated BYOD devices; it means it's possible to continue to allow BYOD without compromising company security or scalability; but it would require employee consent. Restricting to company owned devices isn't totally necessary, and at the current juncture of the company, may not be as feasible as simply creating a proper plan for implementation of BYOD/
A full plan from NIST below(that the employee would have to agree to, and whatever MDM solution the company would use needs to be capable of is:
Data protection
Encryption and remote wipe
Data isolation
Sandboxing, trusted execution, virtualization of corporate apps
Device integrity
Application black and whitelisting
Boot validation 
Verified updates
Monitoring
Auditing and logging, compliance checks, jailbreak prevention, geofencing 
Identity and authorization
Authenticate the user remotely and locally
Device enrollment processes
Privacy
NOT MONITORING PERSONAL ACTIVITY OR INFORMATION(NIST, 2014)


F. Sources

AuditBoard. (2023). Vicente, Vice. SOX Compliance: Everything You Need to Know in 2022. Retrieved from[ https://www.auditboard.com/blog/sox-compliance/](https://www.auditboard.com/blog/sox-compliance/)
PCI Security Standards Council. (2022). PCI DSS v4.0 At-A-Glance. Retrieved from[ https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Supporting%20Document/PCI-DSS-v4-0-At-A-Glance.pdf](https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Supporting%20Document/PCI-DSS-v4-0-At-A-Glance.pdf)
Securities and Exchange Commission. (2003). Proposed rules: Security and Exchange Act Release No. 34-48745; File No. S7-40-02. Retrieved from[ https://www.sec.gov/files/rules/proposed/s74002/card941503.pdf](https://www.sec.gov/files/rules/proposed/s74002/card941503.pdf)