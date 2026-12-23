# Part A — Network and Service Assessment

This section documents the network and service assessment of two intentionally vulnerable lab targets.

## Scope
- VulnHub Basic Pentesting: 1 — `192.168.56.104`
- Metasploitable 2 — `192.168.56.103`
- Assessment workstation: Kali Linux
- Network: isolated VirtualBox lab network (`192.168.56.0/24`)

## Contents
- `network-assessment-report.md` — assessment narrative and conclusions
- `service-inventory.md` — observed service and port inventory
- `vulnerability-assessment.md` — evidence-led vulnerability review
- `remediation-plan.md` — proposed remediation and retest steps
- `evidence/` — add the numbered screenshots listed in the report

## Evidence handling
Copy the corresponding screenshots into `evidence/` using the filenames listed in the report. Review screenshots for credentials, tokens, personal information, or other sensitive content before publishing this repository.

## Assessment limitation
This is a controlled lab assessment. Findings describe reachability from the Kali assessment host on the internal lab network; they do not establish internet exposure. The ProFTPD finding is classified as suspected exposure, not confirmed compromise.
