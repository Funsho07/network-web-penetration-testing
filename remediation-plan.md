# Remediation and Retest Plan

## 1. ProFTPD 1.3.3c — suspected historical backdoor exposure

**Asset:** VulnHub Basic Pentesting: 1 (`192.168.56.104`), TCP/21  
**Observed executable:** `/usr/local/sbin/proftpd`  
**Assessment:** Suspected exposure; backdoor not confirmed.

### Proposed actions
1. Restrict access to TCP/21 to authorised systems while the binary is investigated.
2. Preserve relevant logs, binary metadata, and a forensic copy/hash before making changes.
3. Establish the binary's provenance and integrity using trusted vendor or distribution records where possible.
4. If provenance cannot be established, stop and remove the unverified installation under an approved change process.
5. Replace it with a supported, trusted file-transfer service installed from an authenticated repository, or disable FTP if it is not required.
6. Prefer SFTP or appropriately configured FTPS where a file-transfer service is needed.
7. Restrict access to approved source addresses and least-privilege accounts; disable anonymous access unless explicitly required.

### Retest criteria
- A fresh TCP scan confirms that port 21 is closed if FTP is no longer required, or only accessible from approved source addresses if retained.
- The running service and executable path match the approved installation.
- Package ownership, repository provenance, and integrity can be verified.
- Unauthorised and anonymous access attempts are rejected.
- Approved file-transfer workflows function as expected.

## 2. SSH hardening

- Restrict TCP/22 to trusted management hosts or networks.
- Use key-based authentication where feasible.
- Disable direct root login where operationally appropriate.
- Keep OpenSSH and the operating system updated.
- Monitor authentication failures and review account access.

**Retest:** Verify the permitted source can connect, unauthorised sources cannot, and the intended authentication policy is enforced.

## 3. Apache hardening

- Upgrade Apache and related packages to supported security-maintained versions.
- Review the CVE-2019-0211 exposure against the exact distribution security guidance and deployed configuration.
- Disable unnecessary modules and functionality.
- Restrict administrative endpoints and application write locations.
- Use HTTPS where applicable and review upload/script execution controls.

**Retest:** Confirm the installed package revision, loaded MPM/modules, service health, and expected HTTP/HTTPS reachability after approved changes.

## Scope note

No remediation changes were made to the vulnerable target as part of this assessment. The actions above are recommendations and the retests are proposed acceptance criteria, not completed test results.
