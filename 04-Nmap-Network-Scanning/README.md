# Project 01: Nmap Network Scanning and Service Enumeration

## Project Overview
Performed a local network scanning and service enumeration assessment using Nmap on Kali Linux.

**Target:** 127.0.0.1  
**Operating System:** Kali Linux  
**Tool:** Nmap 7.99  
**Assessment Type:** Localhost security assessment

## Objectives
- Identify open TCP ports.
- Detect running services.
- Inspect HTTP responses.
- Identify listening ports and associated processes.
- Understand basic network security observations.

## Tools Used
- Nmap 7.99
- Kali Linux
- curl
- ss

## Commands Executed

**1. Nmap version**
```bash
nmap --version
```

**2. Initial port scan**
```bash
nmap 127.0.0.1
```

**3. Service detection**
```bash
nmap -sV 127.0.0.1
```

**4. Extended service scan**
```bash
nmap -sV -p 22,443,3000,1514,1515,55000,9200,9300 127.0.0.1
```

**5. HTTP response inspection**
```bash
curl -I http://127.0.0.1:3000
curl -kI https://127.0.0.1
```

**6. Listening port identification**
```bash
ss -lntp
```

## Scan Findings

| Port | Service | Observation |
|---|---|---|
| 22 | OpenSSH | SSH service detected |
| 443 | HTTPS / Node | Application login redirect |
| 3000 | OWASP Juice Shop | Local web application |
| 1514 | Wazuh remoted | Wazuh service |
| 1515 | Wazuh authd | Agent enrollment service |
| 9200 | OpenSearch | REST API |
| 9300 | OpenSearch | Transport service |
| 55000 | Wazuh API | Python process |

## HTTP Analysis
- Port 3000 returned HTTP 200 OK.
- Port 443 returned HTTP 302 Found.
- The web application on port 3000 was identified as OWASP Juice Shop.
- The HTTPS endpoint redirected to an application login page.

## Security Observations
- Restrict SSH access to authorized users.
- Protect Wazuh API and enrollment services.
- Keep OpenSearch access restricted.
- Avoid exposing training applications to untrusted networks.
- Review firewall rules for services listening on all interfaces.

## Conclusion
This practical exercise provided experience in network scanning, service detection, HTTP response inspection, and process identification.

The scan identified several services running on the local Kali Linux machine. No confirmed security vulnerability was established through these scans alone.

## Screenshots
The `screenshots/` folder contains the evidence captured during this assessment.

## Disclaimer
This assessment was performed against the local machine (127.0.0.1) in a controlled lab environment. Only systems owned by the tester or covered by explicit authorization should be scanned.
