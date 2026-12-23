# Part A — Network and Service Assessment

## 1. Assessment overview

This assessment reviewed the network services exposed by two intentionally vulnerable virtual machines in an isolated VirtualBox lab: VulnHub Basic Pentesting: 1 (`192.168.56.104`) and Metasploitable 2 (`192.168.56.103`). Kali Linux was used as the assessment workstation.

The work focused on host reachability, TCP service discovery, service/version identification, and a targeted review of FTP, SSH, and HTTP exposure. The findings below are based on the recorded scan output and host-level package/process evidence.

## 2. Target identification and connectivity

Kali successfully communicated with both target systems on the internal lab network. The targets were:
- VulnHub Basic Pentesting: 1 — `192.168.56.104`
- Metasploitable 2 — `192.168.56.103`

The observed connectivity confirms that the targets were reachable from the assessment workstation within the lab. It does not demonstrate that either target was reachable from the public internet.

**Evidence:** `01-target-connectivity.png`

## 3. Service discovery and comparison

A full TCP port scan identified three open TCP ports on VulnHub Basic Pentesting: 1 and 30 open TCP ports on Metasploitable 2.

### VulnHub Basic Pentesting: 1
- TCP/21 — FTP — ProFTPD 1.3.3c
- TCP/22 — SSH — OpenSSH 7.2p2 Ubuntu 4ubuntu2.2
- TCP/80 — HTTP — Apache httpd 2.4.18 (Ubuntu)

### Metasploitable 2
The recorded scan identified 30 open TCP ports. Relevant comparison services included:
- TCP/21 — FTP — vsftpd 2.3.4
- TCP/22 — SSH — OpenSSH 4.7p1
- TCP/23 — Telnet — Linux telnetd
- TCP/25 — SMTP — Postfix
- TCP/80 — HTTP — Apache 2.2.8
- TCP/2121 — FTP — ProFTPD 1.3.1
- TCP/3306 — MySQL 5.0.51a
- TCP/5432 — PostgreSQL 8.3.0–8.3.7
- TCP/5900 — VNC — protocol 3.3
- TCP/8180 — HTTP — Apache Tomcat/Coyote

The comparison shows a substantially larger exposed TCP service surface on Metasploitable 2. VulnHub Basic Pentesting: 1 exposed three TCP services in the recorded scan, whereas Metasploitable 2 exposed 30.

The FTP implementations differed: VulnHub exposed ProFTPD 1.3.3c on port 21, while Metasploitable 2 exposed vsftpd 2.3.4 on port 21 and ProFTPD 1.3.1 on port 2121. The SSH and HTTP banners also indicated different software versions. A version banner is useful for identifying areas for review, but does not alone prove that a particular vulnerability is exploitable.

**Evidence:** `02-full-tcp-port-scan.png`, `05-metasploitable-service-inventory.png`, `06-metasploitable-full-tcp-scan-1.png`, `07-metasploitable-full-tcp-scan-2.png`

## 4. FTP assessment — ProFTPD 1.3.3c

Nmap identified ProFTPD 1.3.3c on TCP/21 of the VulnHub target. Host-level checks provided the following evidence:
- The running process was `proftpd` (PID 847).
- The executable resolved to `/usr/local/sbin/proftpd`.
- Running the executable's version command reported ProFTPD 1.3.3c.
- The binary was owned by `root:root` and had executable permissions.
- `dpkg -S` did not identify a Debian package owning this path, and the installed package query did not show a ProFTPD package.

This indicates that the running binary was not identified as being managed by the system's Debian package database. Its installation provenance and integrity could not be established from the evidence collected.

CVE-2010-20103 is associated with a malicious backdoor inserted into a ProFTPD 1.3.3c source distribution during a specific historical compromise period. The version banner alone does not establish that this particular binary came from the compromised distribution. Therefore, this assessment records **suspected exposure**, not confirmed backdoor presence or compromise.

**Evidence:** `03-proftpd-version-confirmation.png`, `04-proftpd-package-ownership.png`

## 5. SSH assessment

The VulnHub target reported OpenSSH 7.2p2 Ubuntu 4ubuntu2.2 on TCP/22. A package query confirmed the installed `openssh-server` package revision as `1:7.2p2-4ubuntu2.2`.

The review considered CVE-2016-6210, an SSH username-enumeration issue. The installed Ubuntu package revision is later than the stated Xenial fixed revision `1:7.2p2-4ubuntu2.1`, indicating that the relevant Ubuntu fix is present, assuming the package is authentic and the host is using the queried package.

The evidence does not establish that SSH is free of all vulnerabilities; it supports only the conclusion about the specific CVE reviewed.

**Evidence:** `08-openssh-package-version.png`

## 6. HTTP assessment

The VulnHub target reported Apache 2.4.18. Package queries showed:
- `apache2 2.4.18-2ubuntu3.5`
- `apache2-bin 2.4.18-2ubuntu3.5`

The review considered two Apache issues:

### CVE-2017-9798 (Optionsbleed)
The recorded Ubuntu package revision, `2.4.18-2ubuntu3.5`, is the stated fixed revision for this issue. The package evidence therefore indicates that the Ubuntu fix is present.

### CVE-2019-0211
The recorded Apache package revision predates the stated Ubuntu Xenial fixed revision `2.4.18-2ubuntu3.10`. Host checks also showed the `prefork` MPM and `php7_module` loaded.

CVE-2019-0211 is a privilege-escalation issue affecting specified Apache versions and MPM configurations under particular conditions. The package and MPM evidence indicate a potentially affected configuration, but do not prove that the required exploitation conditions are present or that exploitation occurred. This is classified as **suspected conditional exposure**, not confirmed exploitation.

**Evidence:** `09-apache-package-version.png`, `10-apache-mpm-configuration.png`, `11-apache-loaded-modules.png`

## 7. SSH and HTTP exposure review

A host-level listening-socket check showed SSH listening on wildcard IPv4 and IPv6 addresses (`*:22` and `:::22`) and Apache listening on an IPv6 wildcard address (`:::80`). A scan from Kali confirmed that TCP/22 and TCP/80 were reachable on the VulnHub target over the internal lab network.

This establishes service reachability from the Kali assessment host on the lab network. It does not establish exposure to the internet or to networks outside the tested segment.

SSH may be required for administration, but access should be limited to trusted management hosts. Recommended controls include key-based authentication, disabling direct root login where operationally appropriate, and monitoring authentication failures.

HTTP may be required for application access. Recommended controls include restricting administrative endpoints, using HTTPS where applicable, disabling unnecessary modules, applying security updates, and controlling upload and script execution paths.

**Evidence:** `12-ssh-http-listening-interfaces.png`, `13-ssh-http-network-reachability.png`

## 8. Conclusion

The assessment identified a smaller TCP service footprint on VulnHub Basic Pentesting: 1 than on Metasploitable 2. The ProFTPD 1.3.3c binary on VulnHub requires further provenance and integrity validation because it was not identified as package-managed; the available evidence does not confirm the historical backdoor. The SSH package evidence indicates the fix for the specific CVE-2016-6210 issue reviewed. The Apache package evidence indicates the fix for CVE-2017-9798, while the older package revision and observed MPM configuration warrant remediation review for CVE-2019-0211.

No remediation changes were made to the assessment targets. Proposed actions and retest criteria are documented separately in `remediation-plan.md`.
