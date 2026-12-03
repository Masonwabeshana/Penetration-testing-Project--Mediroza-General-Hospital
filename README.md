# Penetration-testing-Project--Mediroza-General-Hospital
Penetration testing and ethical hacking
| Field | Detail |
|---|---|
| **Pentester Name (Cybersecurity Professional)** | **Masonwabe Manana** |
| **Program** | B084-Networkwalks |
| **Date** | 30 November 2026 |
| **Modules completed** | W4  Black-box Penetration test|
| **Client** | Mediroza General Hospital (https://medirozahospital.com)
| **Permission secured from client?** | Yes |
| **Phases covered** | Full Pentest Reoprt |

#  Liability Disclaimer

This penetration test was conducted to assess the external security posture of Mediroza Hospital's public website(medirozahospital.com). A written permission to conduct this cyberattack was granted by the Mediroza general hospital. 


**Scope:**  Identify vulnerabilities on Medirozahospital.com, exploit them to demonstrate real impact, and document all findings in a professional report, all in the following manner;

Milestone 1: Attack the website and retrieve 3 confidential patient pdf reports. 

Milestone 2: Crack the encryption on all 3 retrieved files.

Milestone 3: Find staff salaries and shareholder details of the hospital.

Milestone 4: Write a professional penetration testing report for the client.

The assessment followed the agreed scope for milestones 1 to 5, focusing on initial access, data extraction, data exploiting/attacking, and the full pentest report.


# Introduction

Penetration testing is a simulated cyberattack used to find and exploit security weaknesses in systems, networks, applications, or physical enviroments. Continuous assessment and monitoring of systems, finding weaknesses before attackers use them, making sure they get fixed is important, as there are new threats arising day-by-day, this is what we call Vulnerability management.  Without a structured process, a single unpatched weakness can lead to the exposure of sensitive information, reputational damage, operational disruption, financial loss or even lead to legal and compliance problems. 

Penetration testing covers five core phases; reconnaissance, scanning, vulnerability assessment, exploitation and reporting. 


(i) *Reconnaissance* :  Involves passive or active gathering of information on target; including domains, network layout, operating systems, applications, and accounts.

(ii) *Scanning* :  Involves finding live hosts, open ports on networks, active services and network traffic patterns.

(iii) *Vulnerability assessment* : Analyse gathered data and scan to identify weaknesses.

(iv) *Exploitation*  :  Safely attempt to exploit confirmed flaws.

(v) *Reporting*  : Proving a full technical report, including proof of concept, risk ratings, and remedial steps. 


**Tools:** | ( whois,curl, dig, whatweb, nslookup, wafw00f, maltego)- for reconnaissance, ( nmap, Wireshark, nikto)- for scanning

( metasploit, SQL injection, Network hashing tool, Networkwalks password cracker, robots.txt, metadata )- for exploitation   
( google hacking database) - for vulnerability assessment



# Result Analysis

*Reconnaissance* : Information gathered


*whois Screenshots* : The domain medirozahospital.com was registered on 14 August 2026 thorugh NameCheap. It expires on the 14 August 2027, and is hosted on NameCheap's DNS servers with Domain Name System Security Extensions (DNSSEC) unsigned which means no protection against spooning, an attacker given a chance can redirect the visitors to a fake copy of the site. 


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/1248377cbf7bed8781dfb0ca2cf793dcbdbe165b/Screenshot%202026-11-30%20001922.png)



![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/a91a6cefb5ce02da1124a374775688e5d0385041/Screenshot%202026-11-30%20004045.png)


*dig screenshot* : The dig query for medirozahospital.com shows an IP address of 199.188.201.16 with TTL of 14400, using NameCheap's nameservers; dns1.namecheapphosting.com and dns2.namecheapphosting.com. Here, there is no proxy hiding it, meaning an attacker can target the IP directly with port scans, DDoS, or exploit scans, bypassing the website firewall. The TTL also takes long hours to update and poses as a dangerous vulnerability in cases of DNS cache poisoning, considering the unsigned DNSSEC.

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/c364881531463ef8d31745299b0287f9edd2c1bb/Screenshot%202026-11-30%20004531.png)


*whatweb Screenshot* : Although the website is secured by the firewall LiteSpeed, the fact that it shown in plain site, this gives an attacker a headstart, and will know what server software to search exploits for.


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/631beec23d499097dc0ba35950ee80b5ee2f76b3/Screenshot%202026-11-30%20005209.png)


*curl screenshot* :

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/f9d5d55c1f44bcd3d06f1ad6c61cc94e83d3fe5d/Screenshot%202026-12-03%20123238.png)




*nslookup Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/5ec15eaf616126a5a2af59332fc68b3130efa18b/Screenshot%202026-11-30%20005835.png)


*wafw00f Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/65c4bd4a96594cc42db33afe9551c676563c815f/Screenshot%202026-11-30%20010933.png)


*maltego Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/c82c80d5d98689e4ad96db1b5beec09d971b3f18/Screenshot%202026-11-30%20031539.png)


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/edca6eded88433f34545f20266b7b5fb46803aa8/Screenshot%202026-11-30%20034448.png)


*Scanning*: What ports are opened

*nmap Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/bc384ae91ebef386877097a9504e7c78f88495f5/Screenshot%202026-11-30%20044522.png)

*nikto Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/e5ad8e0fc202ab830a1f429e3c1dc76ac6cb03d7/Screenshot%202026-11-30%20041902.png)


*wireshark Screenshot* :


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/eadad858e88f2f14a69646082ca94c37f7a3d563/Screenshot%202026-11-30%20053237.png)


*Exploitation* : Using vulnerabilities found

*SQL injection Screenshot* :

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/caab5a2bbfeca8ffc248b1d2248ac64a021f4e3a/Screenshot%202026-11-30%20060933.png)


*Google hacking database screenshot* :

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/c176de75f754ca3d8feeb8b44e93cfbe8d6b93d7/Screenshot%202026-11-30%20064620.png) 


# Discussion





# Conclusion 




















