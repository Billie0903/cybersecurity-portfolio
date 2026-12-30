# Cybersecurity Portfolio

**Bùi Minh Anh (Timmy)** · BSc (Hons) Computing, University of Greenwich · Aspiring SOC Analyst/Pen Tester

[![Google Cybersecurity Certificate](https://img.shields.io/badge/Google%20Cybersecurity%20Certificate-Completed-2E7D32)](https://coursera.org/verify/professional-cert/H3HDD6SEO1SD)

 timbui0309.prof@gmail.com ·  [github.com/Billie0903](https://github.com/Billie0903)

This portfolio contains incident reports, traffic analyses and security assessments that I completed for the **Google Cybersecurity Professional Certificate** (completed December 2026, [verify](https://coursera.org/verify/professional-cert/H3HDD6SEO1SD)). Each project is based on a realistic scenario and shows how I investigate security events, document findings and recommend fixes.

---

## Projects

| # | Project | What it shows | Skills and tools |
|---|---|---|---|
| 01 | [Incident Report Analysis: ICMP Flood DoS (NIST CSF)](01-nist-csf-incident-report/) | Analysed a DoS attack and built a full security plan using the 5 NIST CSF functions | NIST CSF, incident response, firewall rules, IDS/IPS, SIEM |
| 02 | [Network Traffic Analysis: DNS and ICMP](02-network-traffic-analysis-dns-icmp/) | Traced a website outage to a DNS failure ("UDP port 53 unreachable") using packet captures | tcpdump, DNS, UDP, ICMP, root cause analysis |
| 03 | [SYN Flood DoS Attack Analysis](03-syn-flood-dos-analysis/) | Identified a SYN flood in a Wireshark log and explained how it took down a web server | Wireshark, TCP three-way handshake, DoS vs DDoS |
| 04 | [Brute Force and Malware Redirect Incident](04-brute-force-malware-incident/) | Reconstructed a brute force attack that led to malware being spread through a company website | tcpdump, DNS, HTTP, incident documentation, MFA |
| 05 | [Network Hardening Risk Assessment](05-network-hardening-risk-assessment/) | Recommended hardening measures after a data breach at a social media company | Network hardening, MFA, NIST password guidance, port filtering |
| 06 | [Linux File Permissions](06-linux-file-permissions/) | Audited and corrected file and directory permissions for a research team | Linux, `ls -la`, `chmod`, least privilege |
| 07 | [SQL Login Investigation](07-sql-login-investigation/) | Used SQL filters to find failed after-hours logins, suspicious login locations and machines needing updates | SQL, `AND` / `OR` / `NOT`, `LIKE`, date and time filters |
| 08 | [Risk Register: Commercial Bank](08-risk-register-bank/) | Scored five risks to a bank's funds by likelihood and severity to set priorities | Risk assessment, risk matrix, NIST CSF (Identify) |
| 09 | [Data Leak Analysis: Least Privilege](09-data-leak-least-privilege/) | Investigated an accidental data leak and recommended access controls to prevent it | NIST SP 800-53 AC-6, least privilege, RBAC |
| 10 | [Home Asset Inventory](10-home-asset-inventory/) | Inventoried network devices and classified them by sensitivity | Asset management, data classification, CIA triad |
| 11 | [Vulnerability Assessment: Public Database Server](11-vulnerability-assessment-database/) | Assessed the risks of a publicly accessible database server and wrote a remediation plan | NIST SP 800-30, threat modelling, AAA framework, defense in depth |
| 12 | [Access Control Investigation: Payroll Fraud](12-access-control-investigation/) | Traced an unauthorized payroll payment to a former contractor's active account by cross-referencing event logs with the employee directory | Event log analysis, AAA framework, least privilege, offboarding |
| 13 | [USB Baiting Attack Analysis](13-usb-baiting-analysis/) | Analysed a USB drive found at a hospital from both the target's and the attacker's perspective | Attack vectors, social engineering, PII, technical/operational/managerial controls |
| 14 | [PASTA Threat Model: Sneaker Marketplace App](14-pasta-threat-model/) | Threat-modelled a new shopping app through all 7 PASTA stages before launch | PASTA, SQL injection, OWASP, PCI DSS, secure design |
| 15 | [Incident Handler's Journal](15-incident-handlers-journal/) | Documented four incident response activities: a ransomware attack, a VirusTotal malware investigation, a phishing alert escalation and a packet analyzer comparison | NIST incident response lifecycle, 5 W's, VirusTotal, Wireshark, tcpdump, playbooks |
| 16 | [Malware Hash Investigation: VirusTotal and Pyramid of Pain](16-virustotal-pyramid-of-pain/) | Confirmed a phishing attachment as Flagpro malware on VirusTotal and mapped its IoCs (hash, IP, domain, TTPs) to the Pyramid of Pain | VirusTotal, IoCs, Pyramid of Pain, MITRE ATT&CK |
| 17 | [Phishing Alert Triage and Escalation](17-phishing-alert-triage/) | Followed a phishing playbook to evaluate alert ticket A-2703 and escalated it to level-two SOC with evidence | Phishing analysis, playbooks, alert ticketing, SOC triage |
| 18 | [Wireshark vs tcpdump Comparison](18-wireshark-vs-tcpdump/) | Compared the features, filtering and use cases of two network protocol analyzers | Wireshark, tcpdump, BPF filters, packet analysis |
| 19 | [Python Allow List Automation](19-python-allow-list-automation/) | Wrote a Python algorithm that removes revoked IP addresses from a health care company's allow list file | Python, file handling, `.split()`, `for` loops, `.remove()`, least privilege |
| 20 | [Internal Security Audit: Botium Toys](20-botium-toys-security-audit/) | Audited a fictional retailer against 14 security controls and 12 compliance practices, then ranked the fixes by priority | NIST CSF, PCI DSS, GDPR, SOC 1/SOC 2, controls assessment, gap analysis |

## Tools I built

| Tool | What it does |
|---|---|
| [NetCap Analyzer](https://github.com/Billie0903/netcap-analyzer) | Python tool that reads packet captures and flags SYN floods, ICMP floods, port scans and DNS failures, with GitHub Actions CI |

---

## Skills demonstrated

- **Network traffic analysis:** reading tcpdump and Wireshark logs, spotting abnormal patterns
- **Networking:** TCP/IP model, TCP/UDP, DNS, HTTP/HTTPS, ICMP, ports
- **Attack identification:** DoS, SYN flood, ICMP flood, brute force, malware redirects
- **Incident response and reporting:** clear, evidence-based reports using the NIST CSF
- **Network hardening:** firewall rules, port filtering, MFA, password policies, IDS/IPS
- **Python automation:** parsing and updating files, loops and conditionals for security tasks
- **Linux:** file permissions, hidden files, the principle of least privilege
- **SQL:** filtering logs and employee records with `AND`, `OR`, `NOT` and `LIKE`
- **Security auditing and compliance:** controls assessments, gap analysis and prioritised recommendations against PCI DSS, GDPR and SOC 1/SOC 2
- **Risk and asset management:** risk registers, asset inventories, data classification, NIST SP 800-53
- **Vulnerability management:** qualitative vulnerability assessments with NIST SP 800-30, remediation planning
- **Threat modelling:** PASTA framework, attack trees, data flow diagrams, attacker mindset
- **Access control:** AAA framework, event log investigation, offboarding and account lifecycle

---

## Tools

`Wireshark` · `tcpdump` · `Linux (Bash)` · `SQL` · `Python` · `Nmap` · `Metasploit` · `VirtualBox` · `Git/GitHub`

---

*All scenarios are fictional and were provided as part of the Google Cybersecurity Professional Certificate (Coursera).*
