# Detecting Suspicious Account Activity in Active Directory Logs

## Overview
This project simulates identity-based attack activity in a Windows Active Directory environment and demonstrates how authentication logs can be analyzed to identify suspicious behavior.

Controlled attack scenarios were generated, including unauthorized account creation, privilege escalation, and repeated failed login attempts. Windows Security Event logs were collected and analyzed to identify patterns consistent with potential attacker activity.

The goal of this lab was to develop practical experience investigating authentication telemetry.

---

## Skills Demonstrated

- Windows Security Event log analysis
- detection of suspicious authentication patterns
- investigation of privilege escalation activity
- threat simulation methodology
- log triage and anomaly identification
- documentation of investigative findings

---

## Lab Environment

| Component | Technology |
|----------|------------|
| Domain Controller | Windows Server (Active Directory) |
| Analysis System | Windows 10 VM |
| Virtualization | VirtualBox |
| Log Source | Windows Security Event Logs |
| Analysis Tool | Excel |
| Attack Simulation | Manual account creation, privilege modification, failed logins |

---

## Lab Architecture
Attacker Simulation VM
|

Active Directory Domain Controller
|

Windows Security Logs
|

Export EVTX → Parse → Analyze in Excel


---

## Threat Simulation

To generate realistic security telemetry, suspicious identity behaviors were simulated:

- bulk user account creation
- privilege escalation via group membership modification
- repeated failed authentication attempts
- creation of accounts outside expected provisioning workflow
- sequential account naming patterns

Example simulated attacker accounts:
attacker21
attacker22
attacker23
attacker24
attacker25


These behaviors are commonly associated with persistence and privilege escalation activity.

---

## Data Collection

Windows Security logs were exported from Event Viewer in `.evtx` format and structured into an analysis dataset.

### Key Event IDs Investigated

| Event ID | Description | Security Significance |
|---------|-------------|----------------------|
| 4720 | User account created | Potential persistence mechanism |
| 4728 | Member added to security-enabled group | Possible privilege escalation |
| 4625 | Failed login attempt | Possible brute force activity |
| 4732 | User added to privileged local group | Elevated permissions assigned |
| 4672 | Special privileges assigned to logon | Administrative logon indicator |

---

## Analysis Methodology

Logs were evaluated for anomalies based on:

- high frequency account creation events within short time intervals
- accounts created with sequential naming conventions
- privilege changes occurring shortly after account creation
- repeated failed authentication attempts
- activity inconsistent with normal administrative workflows

### Example suspicious activity pattern

| Timestamp | Event ID | Username | Event Type | Risk Indicator |
|----------|----------|---------|-----------|---------------|
| 4/6/2026 16:01 | 4720 | attacker25 | Account Created | bulk provisioning |
| 4/6/2026 16:01 | 4720 | attacker24 | Account Created | bulk provisioning |
| 4/6/2026 16:01 | 4720 | attacker23 | Account Created | bulk provisioning |
| 4/6/2026 15:58 | 4728 | test123 | Privilege Escalation | unauthorized group modification |

---

## Findings

Analysis identified patterns consistent with suspicious identity activity:

- burst of account creation events within a narrow timeframe
- accounts granted elevated privileges shortly after creation
- naming conventions inconsistent with enterprise standards
- privilege escalation events lacking corresponding change documentation

These patterns may indicate attempts to establish persistence or escalate privileges.

---

## Security Insights

Authentication logs provide valuable visibility into identity-based attack techniques.

Even simple log analysis workflows can detect:

- anomalous account provisioning
- suspicious privilege escalation
- brute-force login attempts
- attacker naming conventions

These indicators are commonly used in SIEM detection rules.

---

## Limitations

This lab used Excel rather than a SIEM platform, limiting:

- automated alert generation
- correlation across multiple hosts
- integration with threat intelligence feeds

---

## Future Improvements

Potential enhancements:

- ingest logs into Splunk 
- create automated detection queries
- enrich logs with additional context
- correlate identity events with network activity
- develop dashboards to visualize suspicious trends
- map activity to MITRE ATT&CK techniques

---

## MITRE ATT&CK Mapping

| Technique | Description |
|----------|-------------|
| T1136 | Create Account |
| T1098 | Account Manipulation |
| T1078 | Valid Accounts |
| T1110 | Brute Force |

---

## Project Outcome

This project demonstrates how authentication telemetry can be analyzed to identify suspicious activity within an Active Directory environment. The lab replicates investigative workflows commonly performed when reviewing identity-related alerts.

---
