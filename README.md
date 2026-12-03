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


**Tools:** | ( whois,curl, dig, whatweb, nslookup, wafw00f, maltego)- for reconnaissance, 

(  curl robots.txt) -for scanning

(  SQL injection, Network hashing tool, Networkwalks password cracker, robots.txt, metadata )- for exploitation   




# Result Analysis

*Reconnaissance* : Information gathered


*whois Screenshots* : The domain medirozahospital.com was registered on 14 August 2026 thorugh NameCheap. It expires on the 14 August 2027, and is hosted on NameCheap's DNS servers with Domain Name System Security Extensions (DNSSEC) unsigned which means no protection against spooning, an attacker given a chance can redirect the visitors to a fake copy of the site. 


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/1248377cbf7bed8781dfb0ca2cf793dcbdbe165b/Screenshot%202026-11-30%20001922.png)



![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/a91a6cefb5ce02da1124a374775688e5d0385041/Screenshot%202026-11-30%20004045.png)


*dig screenshot* : The dig query for medirozahospital.com shows an IP address of 199.188.201.16 with TTL of 14400, using NameCheap's nameservers; dns1.namecheapphosting.com and dns2.namecheapphosting.com. Here, there is no proxy hiding it, meaning an attacker can target the IP directly with port scans, DDoS, or exploit scans, bypassing the website firewall. The TTL also takes long hours to update and poses as a dangerous vulnerability in cases of DNS cache poisoning, considering the unsigned DNSSEC.

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/c364881531463ef8d31745299b0287f9edd2c1bb/Screenshot%202026-11-30%20004531.png)


*whatweb Screenshot* : Although the website is secured by the firewall LiteSpeed, the fact that it shown in plain site, this gives an attacker a headstart, and will know what server software to search exploits for.


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/631beec23d499097dc0ba35950ee80b5ee2f76b3/Screenshot%202026-11-30%20005209.png)


*curl screenshot* : The curl of robots.txt reveals that medirozahospital.com blocks all bots from patient/staff/old, and discloses its sitemap. However, the robots.txt is public so anyone can see that the patient/ and staff/ exist, and those may be targeted, since they are high-value for patient/staff portals for entry. This is what we will exploit.

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/f9d5d55c1f44bcd3d06f1ad6c61cc94e83d3fe5d/Screenshot%202026-12-03%20123238.png)



*Exploitation* : Gaining access

*SQL injection* screenshot

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/ab20b543b779d2d3731020897eb9c8164442111a/Screenshot%202026-12-03%20124603.png)


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/c7d3621178c7d41f8cfcc3ae37bd6ff927dfc732/Screenshot%202026-12-03%20125551.png)

*Cracking passworod* : for patient1_report

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/08322a656eebf0a63cbd73fbb2ff1d49208bb4fb/Screenshot%202026-12-03%20131756.png)

*Cracking password* : for patient2_report


![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/488232319179e9699784438c313a4e6e1deffa8a/Screenshot%202026-12-03%20131932.png)

*Cracking password* : for patient3_report

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/895b4107f94d54292d64d1b7fad77fb95dba57ff/Screenshot%202026-12-03%20145750.png)


*Metadata for patient1 report* : Nothing found that could be exploited.

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/5d1fcdb70189840eb25b8b9c6080c001752caff2/metadata%20for%20report1.png)

*Metadata for patient2 report* : Nothing found that could be exploited

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/7cae6919f68dbf83c1a85450e8fe57896f84bdd0/metadata%20for%20report2.png)


*Metadata for patient3 report* : Here there was an internal patient leak in the comments. This tells an attacker where to look and access the database backup, which most likely contains everything, from the whole patient database to staff logins. This is the route we will use to gain access to the database to obtain information of the shareholders and staff salaries.

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/d96606d2c5e925f2ac3b13ccc279e678c4f6307d/metadata%20for%20report3.png)

*A list of mediroza hospital's shareholder details with staff salaries exposed*

![image alt](https://github.com/Masonwabeshana/Penetration-testing-Project--Mediroza-General-Hospital/blob/19c5f4a0d76c5299c8ec6786952c20a0e2434cfa/Screenshot%202026-12-03%20161332.png)

# Discussion and Conclusion


A passive penetration test was done on medirozahospital.com. Findings are based on publicly available information only. Permission was granted by the Mediroza hospital to conduct this vulnerability assessment of the website. This site is not hacked yet, but it is leaking everything an attacker needs to exploit a system; the patient data, staff username, Content Management System (CMS) version, and the exposed database backup location.

Medirozahospital.com was the target for this project, with IP address 199.188.201.16. The tools that were used during this conduct included; whois, dig, whatweb, curl, Exiftool.

Upon analysis, the IP address for the target was exposed, with no DNSSEC. This means the server is directly reachable.
I have discovered that the website is indeed protected by a firewall named LiteSpeed, however, this alerts the attacker which software server to attack first. This can be avoided by using a reverse proxy or hiding the version headers.  
Curl displayed the robots.txt used by the website, giving attackers a nmap. The ExifTool for patient 3 pdf plainly shows where the database backup can be found, very critical for data exfiltration. This makes it so easy for attackers to exploit and break into the system; steal data, locking it for ransomeware, taking over accounts, planting a backdoor, destroying/ changing data or shutting the system all together. Again, this may negatively impact the hospital, causing financial constraint, a bad reputation or can even be fined.

Pdf metadata plus database backup in /old/- is critical, as it can lead to full patient database breach and Protection of Personal Information Act (POPIA) violation. The exposed IP with no DNSSEC can be rated as medium risk, as it allows direct attack and DNS spoofing. While the server headers plus robots.txt are medium risk, since they give the attacker target information and hidden paths.

I recommend that the following be done;
Strip all metadata from PDF's before publishing. Remove BD backup from /old/immediately and delete /old/ folder. Hide real IP behind WAF / Cloudflare and enable DNSSEC. Remove patient /patient/and staff/ from robots.txt. Hide server version headers and update mediroza CMS. Change or reset staff account j.malik and enforce strong passwords. If the recommendations above are applied, the risk could drop from critical to low.


It is evident that the hospital's main risk is information disclosure, not a firewall failure. A leak of sensitive information can crack open the door for attackers to exploit. 






























