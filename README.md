# Vulnerability Assessment & Penetration Testing — Metasploitable 2

![License](https://img.shields.io/badge/license-Educational-blue)
![Tools](https://img.shields.io/badge/tools-Kali%20Linux%20%7C%20Nmap%20%7C%20Metasploit%20%7C%20Burp%20Suite%20%7C%20Nessus-red)
![Status](https://img.shields.io/badge/status-Completed-brightgreen)

> **Disclaimer:** This project was conducted in a fully isolated VirtualBox lab environment against an intentionally vulnerable machine (Metasploitable 2). All activities were performed ethically for educational and internship purposes only. Never perform these activities against systems you do not own or have explicit permission to test.

---

## Objective

Perform a complete Vulnerability Assessment and Penetration Test (VAPT) against a Metasploitable 2 virtual machine — covering reconnaissance, vulnerability scanning, exploitation, web application testing, and professional reporting.

---

## Lab Environment

| Component | Details |
|-----------|---------|
| Attacker | Kali Linux (192.168.137.133) |
| Target | Metasploitable 2 (192.168.137.132) |
| Network | VirtualBox Host-Only + NAT (isolated) |
| OS (Target) | Linux 2.6.x / Ubuntu 8.04 |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Nmap | Port scanning, service enumeration, vuln scripts |
| Nessus Essentials | Automated vulnerability scanning with CVSS scoring |
| Metasploit Framework | Exploitation of identified vulnerabilities |
| Burp Suite | Web application interception and testing |
| Netcat | Manual shell interaction and verification |

---

## Repository Structure

```
vapt-metasploitable2/
│
├── README.md                          ← This file
│
├── scans/
│   ├── metasploitable_full.txt        ← Nmap full port scan
│   └── metasploitable_vuln.txt        ← Nmap vuln script scan
│
├── exploits/
│   ├── 01_vsftpd_backdoor.md
│   ├── 02_samba_usermap_script.md
│   ├── 03_unrealircd_backdoor.md
│   ├── 04_distccd_rce.md
│   └── 05_tomcat_default_creds.md
│
├── web-testing/
│   ├── 01_sql_injection_dvwa.md
│   └── 02_xss_mutillidae.md
│
└── report/
    └── VAPT_Report_Metasploitable2.pdf
```

---

## Findings Summary

| # | Vulnerability | CVE | CVSS | Severity | Port |
|---|--------------|-----|------|----------|------|
| 1 | vsftpd 2.3.4 Backdoor | CVE-2011-2523 | 10.0 | 🔴 Critical | 21 |
| 2 | Samba usermap_script RCE | CVE-2007-2447 | 10.0 | 🔴 Critical | 139/445 |
| 3 | UnrealIRCd 3.2.8.1 Backdoor | N/A | 10.0 | 🔴 Critical | 6667 |
| 4 | distccd Remote Code Execution | CVE-2004-2687 | 9.3 | 🔴 Critical | 3632 |
| 5 | Metasploitable Root Bindshell | N/A | 10.0 | 🔴 Critical | 1524 |
| 6 | Apache Tomcat Default Credentials | N/A | 8.5 | 🟠 High | 8180 |
| 7 | MySQL No Root Password | N/A | 7.5 | 🟠 High | 3306 |
| 8 | NFS World-Readable Share | N/A | 7.5 | 🟠 High | 2049 |
| 9 | SQL Injection (DVWA) | CWE-89 | 8.8 | 🟠 High | 80 |
| 10 | Stored XSS (Mutillidae) | CWE-79 | 6.1 | 🟡 Medium | 80 |
| 11 | Reflected XSS (Mutillidae) | CWE-79 | 6.1 | 🟡 Medium | 80 |
| 12 | SSL POODLE (SMTP/PostgreSQL) | CVE-2014-3566 | 6.5 | 🟡 Medium | 25/5432 |
| 13 | Telnet Plaintext Protocol | N/A | 5.9 | 🟡 Medium | 23 |
| 14 | SMB Signing Disabled | N/A | 5.3 | 🟡 Medium | 445 |

---

## Phase 1 — Reconnaissance & Scanning

### Nmap Full Port Scan
```bash
nmap -sV -sC -O -p- -T4 --min-rate=1000 -oN scans/metasploitable_full.txt 192.168.137.132
```
- Discovered **30 open TCP ports**
- OS fingerprinted as Linux 2.6.x
- Services include FTP, SSH, Telnet, HTTP, SMB, MySQL, PostgreSQL, IRC, VNC

### Nmap Vulnerability Script Scan
```bash
nmap -A --script vuln -oN scans/metasploitable_vuln.txt 192.168.137.132
```
- Confirmed vsftpd backdoor exploitable (uid=0 returned by script)
- Identified POODLE, Logjam, CCS injection on SSL services
- Discovered SQL injection points in Mutillidae
- Identified UnrealIRCd as trojaned version

### Nessus Essentials Scan
- Full authenticated scan against 192.168.137.132
- Generated structured report with CVSS scores
- Corroborated all Nmap findings with additional CVE detail

---

## Phase 2 — Exploitation

Five critical vulnerabilities were exploited using Metasploit Framework.  
See the [exploits/](exploits/) directory for detailed walkthroughs of each.

---

## Phase 3 — Web Application Testing

SQL injection and XSS vulnerabilities were identified and tested using Burp Suite.  
See the [web-testing/](web-testing/) directory for detailed walkthroughs.

---

## Skills Demonstrated

- Network reconnaissance and service enumeration
- Automated and manual vulnerability assessment
- Exploitation of real-world CVEs using Metasploit
- Web application security testing (OWASP Top 10)
- Professional penetration testing report writing
- CVSS scoring and risk classification

---

## Full Report

The complete professional VAPT report with all findings, evidence, and remediation recommendations is available in [report/VAPT_Report_Metasploitable2.pdf](report/VAPT_Report_Metasploitable2.pdf)

---

*Completed as part of cybersecurity internship at Codec Technologies*
