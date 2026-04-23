# Security Lab Notes

> Personal cybersecurity lab notes, CTF writeups, penetration testing methodology references, and SIEM/detection setup guides. Built from hands-on practice across TryHackMe, HackTheBox, CyberDefenders, and real lab environments.

---

## Contents

### CTF Writeups
- TryHackMe room solutions and methodology notes
- HackTheBox machine walkthroughs
- CyberDefenders investigation writeups
- Unofficial CTF competition notes

### Penetration Testing Methodology
- Full pentest workflow (recon → exploitation → post-exploitation → reporting)
- Tool cheatsheets and command references
- Vulnerability research notes

### SIEM & Detection Lab
- Elastic Stack v7 setup for security monitoring
- Security Onion + pfSense deployment notes
- Detection rule examples and alert tuning

### Digital Forensics Notes
- Disk forensics workflow (Autopsy, FTK)
- Memory analysis (Volatility)
- Network forensics (Wireshark)
- Mobile forensics (Cellebrite)

---

## Tools Covered

| Category | Tools |
|----------|-------|
| Scanning & Enumeration | Nmap, Gobuster, enum4linux, Nikto |
| Exploitation | Metasploit, SQLmap, Hydra |
| Web Application | Burp Suite, OWASP ZAP |
| Wireless | Aircrack-ng, Kismet |
| Password Attacks | Hashcat, John the Ripper, Hydra |
| Post-Exploitation | Mimikatz, BloodHound, LinPEAS/WinPEAS |
| Network Analysis | Wireshark, tcpdump, Zeek |
| SIEM | Elastic Stack v7, Security Onion |
| Forensics | Autopsy, FTK, Volatility, Cellebrite |
| Platform | Kali Linux, ParrotOS |

---

## Methodology Reference

### Penetration Testing Phases

```
1. Reconnaissance
   ├── Passive: OSINT, Shodan, theHarvester, Maltego
   └── Active:  Nmap, Masscan, DNS enumeration

2. Scanning & Enumeration
   ├── Port/service scanning
   ├── Vulnerability scanning (Nessus, OpenVAS)
   └── Service enumeration (SMB, FTP, HTTP, LDAP)

3. Exploitation
   ├── Metasploit Framework
   ├── Manual exploitation
   └── Web app attacks (SQLi, XSS, SSRF, LFI/RFI)

4. Post-Exploitation
   ├── Privilege escalation (Linux/Windows)
   ├── Lateral movement
   ├── Credential harvesting
   └── Persistence

5. Reporting
   ├── Finding documentation
   ├── Risk rating (CVSS)
   └── Remediation recommendations
```

---

## CEH v12 Module Coverage

All 20 modules studied:

| Module | Topic |
|--------|-------|
| 01 | Introduction to Ethical Hacking |
| 02 | Footprinting and Reconnaissance |
| 03 | Scanning Networks |
| 04 | Enumeration |
| 05 | Vulnerability Analysis |
| 06 | System Hacking |
| 07 | Malware Threats |
| 08 | Sniffing |
| 09 | Social Engineering |
| 10 | Denial-of-Service |
| 11 | Session Hijacking |
| 12 | Evading IDS, Firewalls, and Honeypots |
| 13 | Hacking Web Servers |
| 14 | Hacking Web Applications |
| 15 | SQL Injection |
| 16 | Hacking Wireless Networks |
| 17 | Hacking Mobile Platforms |
| 18 | IoT and OT Hacking |
| 19 | Cloud Computing |
| 20 | Cryptography |

---

## Platforms

- [TryHackMe](https://tryhackme.com)
- [HackTheBox](https://hackthebox.com)
- [CyberDefenders](https://cyberdefenders.org)

---

## Disclaimer

All content in this repository is for **educational purposes only**. All labs and CTF challenges were conducted in legal, authorized environments. Never use these techniques against systems you do not own or have explicit permission to test.

---

*Notes compiled from CEH v12 coursework, penetration testing training, CTF competitions, and personal lab practice.*
