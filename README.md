# Enterprise Active Directory Security Lab

## Overview

This project simulates an enterprise Windows domain environment and demonstrates how identity infrastructure can be administered and monitored for suspicious activity.

A multi-server lab was built using Windows Server 2022 Active Directory, DNS, and SMB file services to replicate centralized identity and access management workflows. Role-based access control (RBAC) was implemented using organizational units and security groups, and Group Policy was used to automate resource access across domain users.

Controlled attack scenarios were generated, including privilege escalation, abnormal account creation, repeated failed login attempts, and unauthorized file access. Windows Security Event logs were analyzed to identify authentication anomalies and permission changes indicative of potential attacker activity.

The goal of this lab was to develop practical experience administering identity infrastructure while investigating security-relevant telemetry.

---

## Skills Demonstrated

- Active Directory administration
- RBAC design using security groups
- Group Policy configuration and deployment
- identity lifecycle management
- Windows Security Event log analysis
- detection of suspicious authentication behavior
- privilege escalation investigation
- file access auditing
- enterprise troubleshooting methodology
- documentation of operational procedures

---

## Lab Environment

| Component | Technology |
|----------|------------|
| Domain Controller | Windows Server 2022 (Active Directory, DNS) |
| File Server | Windows Server 2022 (SMB shares, NTFS permissions) |
| Domain Workstation | Windows 10 |
| Virtualization | VirtualBox |
| Identity Platform | Active Directory Domain Services |
| Log Source | Windows Security Event Logs |
| Analysis Tool | Event Viewer, Excel |
| Attack Simulation | manual account creation, privilege modification, failed logins, file access activity |

---

## Lab Architecture
WS01 (Domain Workstation)
|
Active Directory Domain (DC01)
|
File Server (FS01)
|
Windows Security Logs
|
Event Analysis


---

## Infrastructure Configuration

The domain environment was configured to simulate enterprise identity infrastructure:

- created structured OU hierarchy for user and group organization
- implemented RBAC using security groups for HR, Finance, IT, and Public resource access
- deployed Group Policy to automatically map network drives based on group membership
- configured SMB file shares with NTFS permissions aligned to least privilege principles
- joined Windows workstation to domain to simulate real user authentication workflows
- implemented file system auditing to log access to sensitive resources

### Example Access Model

| Resource | Access Group |
|---------|--------------|
| Public Share | Domain Users |
| HR Share | HR Access |
| Finance Share | Finance Access |
| IT Share | IT Privileged Access |

---

## Threat Simulation

To generate realistic identity telemetry, common attack patterns were simulated:

- bulk user account creation
- privilege escalation via group membership modification
- repeated failed authentication attempts
- account lockout events
- unauthorized file access attempts
- abnormal changes to group privileges

### Example simulated attacker accounts

attacker21,
attacker22,
attacker23,
attacker24,
attacker25

These behaviors are commonly associated with persistence and privilege escalation techniques.

---

## Data Collection

Windows Security logs were analyzed using Event Viewer and exported for structured review.

### Key Event IDs Investigated

| Event ID | Description | Security Significance |
|---------|-------------|----------------------|
| 4624 | Successful logon | authentication tracking |
| 4625 | Failed logon attempt | possible brute force activity |
| 4659 | Delete attempt | potential data tampering |
| 4663 | Object access | file interaction monitoring |
| 4720 | User account created | persistence mechanism |
| 4728 | Member added to privileged group | privilege escalation indicator |
| 4740 | Account locked out | suspicious authentication activity |

---

## Analysis Methodology

Logs were reviewed to identify anomalies based on:

- abnormal volume of account creation events
- sequential account naming patterns
- privilege changes occurring shortly after account creation
- repeated failed authentication attempts
- unauthorized access attempts to restricted file shares
- file modification activity inconsistent with assigned roles

### Example suspicious activity pattern

| Timestamp | Event ID | Username | Event Type | Risk Indicator |
|----------|----------|---------|-----------|---------------|
| 4/6/2026 16:01 | 4720 | attacker25 | Account Created | abnormal provisioning |
| 4/6/2026 15:58 | 4728 | test123 | Privilege Escalation | unauthorized group modification |
| 4/6/2026 15:45 | 4625 | jsmith | Failed Logon | repeated authentication failure |
| 4/6/2026 15:50 | 4663 | jsmith | File Access | unauthorized resource interaction |

---

## Findings

Analysis identified patterns consistent with suspicious identity activity:

- burst of account creation events within short time intervals
- privilege escalation events lacking change justification
- repeated failed logins indicative of password guessing activity
- unauthorized file interaction attempts outside assigned access roles
- naming conventions inconsistent with enterprise provisioning standards

These patterns may indicate attempts to establish persistence or escalate privileges within a domain environment.

---

## Security Insights

Identity infrastructure provides valuable telemetry for detecting attacker behavior.

Analysis of authentication and authorization logs can reveal:

- anomalous account provisioning activity
- suspicious privilege escalation attempts
- brute-force login behavior
- unauthorized access to sensitive resources

These indicators are commonly used when developing SIEM detection rules and investigating identity-related alerts.

---

## Limitations

This lab used native Windows logging tools and Excel rather than a full SIEM platform, limiting:

- automated alerting workflows
- cross-host correlation capabilities
- integration with threat intelligence feeds
- real-time detection capabilities

---

## Future Improvements

Potential enhancements:

- ingest logs into Splunk or Elastic
- correlate identity events with network telemetry
- automate detection queries using PowerShell
- integrate Suricata alerts for cross-layer analysis
- build dashboards to visualize suspicious behavior patterns
- map detection logic to MITRE ATT&CK techniques

---

## MITRE ATT&CK Mapping

| Technique | Description |
|----------|-------------|
| T1136 | Create Account |
| T1098 | Account Manipulation |
| T1078 | Valid Accounts |
| T1110 | Brute Force |
| T1070 | Indicator Removal |

---

## Project Outcome

This project demonstrates how enterprise identity infrastructure can be administered and monitored for suspicious activity. The lab replicates common system administration and security analysis workflows performed when investigating authentication-related alerts.
