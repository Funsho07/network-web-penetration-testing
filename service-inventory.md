# Service Inventory

## VulnHub Basic Pentesting: 1 — `192.168.56.104`

| Port | Protocol | Service | Observed product/version |
|---:|---|---|---|
| 21 | TCP | FTP | ProFTPD 1.3.3c |
| 22 | TCP | SSH | OpenSSH 7.2p2 Ubuntu 4ubuntu2.2 |
| 80 | TCP | HTTP | Apache httpd 2.4.18 (Ubuntu) |

Recorded full TCP scan: 3 open ports and 65,532 closed ports.

## Metasploitable 2 — `192.168.56.103`

| Port | Protocol | Service | Observed product/version |
|---:|---|---|---|
| 21 | TCP | FTP | vsftpd 2.3.4 |
| 22 | TCP | SSH | OpenSSH 4.7p1 |
| 23 | TCP | Telnet | Linux telnetd |
| 25 | TCP | SMTP | Postfix |
| 80 | TCP | HTTP | Apache 2.2.8 |
| 2121 | TCP | FTP | ProFTPD 1.3.1 |
| 3306 | TCP | Database | MySQL 5.0.51a |
| 5432 | TCP | Database | PostgreSQL 8.3.0–8.3.7 |
| 5900 | TCP | VNC | Protocol 3.3 |
| 8180 | TCP | HTTP | Apache Tomcat/Coyote |

The recorded full TCP scan identified 30 open ports and 65,505 closed ports. The table above lists the services retained in the assessment notes; it is not a complete 30-port inventory. Add the remaining scan-identified services before treating this document as a complete inventory.
