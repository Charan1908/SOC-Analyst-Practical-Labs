# Python Log Analyser – SOC L1 Practical Lab

## Project Overview
A Python-based log analysis tool designed to examine authentication logs, identify suspicious login activity, detect repeated failed login attempts, and generate a JSON security report.

This project demonstrates basic SOC Analyst L1 skills in log monitoring, security event analysis, threat detection, and reporting.

## Objectives
- Analyse Linux authentication logs.
- Detect failed and successful login attempts.
- Identify suspicious source IP addresses.
- Detect repeated failed login attempts.
- Monitor sudo activity.
- Generate a structured JSON security report.

## Tools & Technologies
- Kali Linux
- Python 3
- Regular Expressions
- JSON
- Linux Authentication Logs

## Project Structure
```text
07-Python-Log-Analyser/
│
├── README.md
├── Screenshot_1.png
├── Screenshot_2.png
├── Screenshot_3.png
├── Screenshot_4.png
│
├── samples/
│   └── auth.log
│
├── scripts/
│   └── log_analyser.py
│
├── output/
│   └── log_report.json
│
└── reports/
```

## Detection Capabilities

| Detection | Description |
|---|---|
| Failed Logins | Identifies unsuccessful SSH login attempts |
| Successful Logins | Extracts successful authentication events |
| Repeated Failures | Detects source IPs with 3 or more failed attempts |
| Sudo Activity | Identifies sudo command execution |
| JSON Reporting | Generates a structured analysis report |

## Lab Results

The sample authentication log produced the following results:

- Total failed login attempts: **4**
- Total successful logins: **1**
- Total sudo events: **1**
- Suspicious source IP: `192.168.10.50`
- High-severity alerts generated: **1**

The analyser identified three failed login attempts from `192.168.10.50`, triggering a HIGH-severity alert based on the configured detection threshold.

## How to Run

Navigate to the project directory:

```bash
cd /root/Python-Log-Analyser
```

Run the analyser:

```bash
python3 scripts/log_analyser.py
```

View the generated JSON report:

```bash
cat output/log_report.json
```


## Evidence Screenshots

### Screenshot 1 – Sample Authentication Logs
<img width="1071" height="155" alt="Screenshot_2026-12-22_03_29_01" src="https://github.com/user-attachments/assets/f9f1b516-3785-45c9-9f42-31c5f46eebc5" />


### Screenshot 2 – Python Log Analyser Script
<img width="1718" height="878" alt="Screenshot_2026-12-22_03_30_09" src="https://github.com/user-attachments/assets/6ca0b9e2-f744-40bb-998f-c9eb4bf10c52" />


### Screenshot 3 – Log Analysis Results
<img width="734" height="460" alt="Screenshot_2026-12-22_03_31_29" src="https://github.com/user-attachments/assets/65666025-0b29-4ffa-8d56-336d53d4c6b8" />


### Screenshot 4 – Generated JSON Report
<img width="813" height="418" alt="Screenshot_2026-12-22_03_31_43" src="https://github.com/user-attachments/assets/1cdee022-3d72-4ca9-a387-069c87cd39f0" />


## Skills Demonstrated
- Linux log analysis
- Authentication event monitoring
- Suspicious IP identification 
- Basic brute-force detection logic
- Python scripting for security automation
- JSON report generation
- SOC L1 security monitoring fundamentals

## Disclaimer
This project uses fictional sample authentication logs for educational and lab purposes. The detection logic is rule-based and intended for basic security monitoring demonstrations. It does not establish that an actual attack occurred.
