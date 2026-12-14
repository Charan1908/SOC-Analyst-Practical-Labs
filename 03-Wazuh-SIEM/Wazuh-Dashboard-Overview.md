# Wazuh SIEM – Complete Practical Lab

## 1. Objective

To gain hands-on experience with Wazuh SIEM for security monitoring, endpoint monitoring, alert investigation, file integrity monitoring, and vulnerability detection.

## 2. Lab Environment

- Operating System: Kali Linux
- SIEM Tool: Wazuh
- Dashboard: Wazuh Web Dashboard
- Environment: Virtual Machine

## 3. Wazuh Dashboard Overview

Explored the Wazuh dashboard and reviewed its security monitoring features.

### Alert Summary – Last 24 Hours

| Severity | Rule Level | Alerts |
|---|---|---:|
| Critical | 15 or higher | 0 |
| High | 12–14 | 0 |
| Medium | 7–11 | 305 |
| Low | 0–6 | 94 |
| **Total** | | **399** |

### Dashboard Features

- Agents Summary
- Security Events
- File Integrity Monitoring
- Vulnerability Detection
- Threat Hunting
- MITRE ATT&CK
- Configuration Assessment

### Screenshot – Wazuh Dashboard

![Wazuh Dashboard](Screenshots/01-wazuh-dashboard.png)

## 4. Agent Monitoring

Agent monitoring helps security analysts check endpoint connectivity and monitor the security status of connected systems.

## 5. Security Alert Analysis

Security alert analysis helps identify and investigate events based on severity, rule IDs, timestamps, and affected endpoints.


## 6. File Integrity Monitoring (FIM)

File Integrity Monitoring monitors file changes, including modifications to file content, permissions, ownership, and attributes.

### Screenshot – File Integrity Monitoring

![Wazuh File Integrity Monitoring](Screenshots/02-file-integrity-monitoring.png)

## 7. Vulnerability Detection

Wazuh vulnerability detection helps identify software vulnerabilities affecting monitored endpoints.


## 8. MITRE ATT&CK

Explored the MITRE ATT&CK module to understand how security alerts can be mapped to adversary tactics and techniques.

### Screenshot – MITRE ATT&CK

![Wazuh MITRE ATT&CK](Screenshots/03-mitre-attck.png)

## 9. Configuration Assessment

Configuration Assessment helps evaluate system security configurations against security policies and hardening recommendations.

### Screenshot – Configuration Assessment

![Wazuh Configuration Assessment](Screenshots/04-configuration-assessment.png)

## 10. Key Learning

- Understanding SIEM dashboards and alert severity.
- Monitoring endpoints using Wazuh.
- Reviewing and investigating security alerts.
- Understanding file integrity monitoring.
- Exploring MITRE ATT&CK mappings.
- Understanding security configuration assessments.
- Learning the importance of vulnerability detection.

## 11. SOC Analyst Relevance

Wazuh helps SOC analysts centralize security events, monitor endpoints, prioritize alerts, investigate suspicious activity, identify vulnerabilities, and support incident response.

## 12. Conclusion

Explored the Wazuh SIEM dashboard and its major security monitoring modules through a practical lab environment. This exercise helped develop an understanding of endpoint monitoring, security alerts, file integrity monitoring, threat intelligence mapping, and security configuration assessment.

## 13. Screenshots Directory

All practical screenshots are stored in:

`03-Wazuh-SIEM/Screenshots/`

- `01-wazuh-dashboard.png`
- `02-file-integrity-monitoring.png`
- `03-mitre-attck.png`
- `04-configuration-assessment.png`
