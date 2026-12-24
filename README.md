# Network and Web Penetration Testing

**Cybersecurity Capstone Project | Practical Security Assessment**

## Project Overview

This project documents a hands-on security assessment conducted in an isolated VirtualBox lab environment. It covers network reconnaissance, service enumeration, vulnerability assessment, security configuration reviews, and web application security testing.

The project is divided into two parts:

- **Part A — Network and Service Assessment:** Assessment of vulnerable Linux systems, exposed services, and potential security weaknesses.
- **Part B — Web Application Assessment:** Security testing of a web application, including access control, input handling, authentication, and file upload functionality.

## Lab Environment

| Component | Purpose |
|---|---|
| Kali Linux | Security assessment workstation |
| pfSense | Network firewall |
| VulnHub Basic Pentesting: 1 | Primary assessment target |
| Metasploitable 2 | Reference vulnerable target |
| VirtualBox | Lab virtualisation |
| Burp Suite | Web application testing |

## Part A — Network and Service Assessment

**Targets assessed**

- VulnHub Basic Pentesting: 1 — `192.168.56.104`
- Metasploitable 2 — `192.168.56.103`

**Tools:** Nmap, Linux command-line utilities, package inspection and service configuration checks.

### Key findings

- Three open TCP ports identified on VulnHub Basic Pentesting: 1.
- Thirty open TCP ports identified on Metasploitable 2.
- ProFTPD 1.3.3c identified on the VulnHub target, requiring further provenance and integrity verification.
- SSH package reviewed against CVE-2016-6210.
- Apache packages reviewed against CVE-2017-9798 and CVE-2019-0211.
- SSH and HTTP listening interfaces and internal network reachability examined.

### Assessment evidence

### 1. Target connectivity
![Target connectivity](Evidence%20part%20A/01-Target-Connectivity.png)

### 2. Full TCP port scan
![Full TCP scan](Evidence%20part%20A/02-full-tcp-port-scan.png.png)

### 3. ProFTPD version confirmation
![ProFTPD version](Evidence%20part%20A/03-proftpd-version-confirmation.png)

### 4. ProFTPD package ownership
![ProFTPD ownership](Evidence%20part%20A/04-proftpd-package-ownership.png)

### 5. Metasploitable service inventory
![Service inventory](Evidence%20part%20A/05-metasploitable-service-inventory.png)

### 6. Metasploitable full TCP scan
![TCP scan 1](Evidence%20part%20A/06-metasploitable-full-tcp-scan-1.png)

![TCP scan 2](Evidence%20part%20A/07-metasploitable-full-tcp-scan-2.png)

### 7. SSH package verification
![SSH package](Evidence%20part%20A/08-openssh-package-version.png)

### 8. Apache package verification
![Apache package](Evidence%20part%20A/09-apache-package-version.png)

### 9. Apache MPM configuration
![Apache MPM](Evidence%20part%20A/10-apache-mpm-configuration.png)

### 10. Apache loaded modules
![Apache modules](Evidence%20part%20A/11-apache-loaded-modules.png)

### 11. SSH and HTTP listening interfaces
![Listening interfaces](Evidence%20part%20A/12-ssh-http-listening-interfaces.png)

### 12. SSH and HTTP network reachability
![Network reachability](Evidence%20part%20A/13-ssh-http-network-reachability.png)

## Detailed Part A documentation

- [Network Assessment Report](network-assessment-report.md)
- [Service Inventory](service-inventory.md)
- [Vulnerability Assessment](vulnerability-assessment.md)
- [Remediation Plan](remediation-plan.md)
- [Part A Evidence](Evidence%20part%20A/)


## Part B – Web Application Security Assessment

A hands-on security assessment of the TCM Specialty Coffee Review application using Burp Suite Community Edition.

**Assessment coverage:**
- Application mapping and HTTP traffic analysis.
- Authentication and access-control testing.
- Reflected XSS and stored HTML injection.
- SQL injection testing and database input handling.
- Password policy and session-cookie security.
- Remediation recommendations.

### Part B – Project Evidence

The Part B folder contains the full visual assessment, including screenshots of the application, Burp Suite traffic analysis, testing activities and security findings.

[View Part B Assessment and Evidence](Part%20B%20-%20Web%20Application%20Assessment/README.md)

---

## Project Status

| Project component | Status |
|---|---|
| Part A – Network and Service Assessment | Completed |
| Part B – Web Application Assessment | Completed |
| Evidence documentation | Published |
| Combined instructor submission | Prepared separately |

---

**Disclaimer:** All testing was conducted within an isolated, controlled lab environment against intentionally vulnerable systems. The findings are for educational and defensive security purposes.
