# Penetration Test Report: Hack The Box "Bashed"

##  The target of this assessment was **"Bashed,"** a retired, intentionally vulnerable virtual machine hosted on the **Hack The Box** platform.

All findings are from a retired machine created by Hack The Box for security training, skill development, and CTF-style challenges.

* **Platform:** Hack The Box ([https://www.hackthebox.com](https://www.hackthebox.com))
* **Machine:** Bashed
* **Purpose:** To demonstrate a multi-stage penetration test, including web reconnaissance, initial exploitation, and Linux privilege escalation.

---

## Project Overview

This project documents a simulated penetration test against the "Bashed" machine. The objective was to gain an initial foothold on the web server and escalate privileges to gain full `root` access.

### Methodology

The assessment followed a standard penetration testing methodology:

1.  **Reconnaissance:** Scanning the target to identify open ports and services.
2.  **Web Enumeration:** Using directory brute-forcing to find hidden web pages and directories.
3.  **Initial Exploitation:** Leveraging a discovered web shell to gain a low-privilege user shell.
4.  **Post-Exploitation & Privilege Escalation:** Enumerating the local system, identifying a cron job vulnerability, and exploiting it to gain `root`.
5.  **Reporting:** Documenting all findings, their business impact, and clear remediation steps.

### Tools Used

* **Nmap:** For port scanning and service identification.
* **GoBuster:** For web directory enumeration.
* **Netcat:** For establishing a reverse shell.
* **LinEnum.sh / pspy:** (Or manual enumeration) for identifying privilege escalation vectors.

---

## Report

The full, detailed findings and remediation recommendations are available in the main report file:

➡️ **[View the Full Penetration Test Report (REPORT.md)](REPORT.md)**
