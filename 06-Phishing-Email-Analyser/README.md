# Phishing Email Analyser

## Project Overview

A Python-based cybersecurity tool designed to analyse suspicious email messages and identify common phishing indicators. This project simulates a basic SOC Analyst L1 email investigation workflow.

## Objectives

- Analyse email sender and Reply-To information.
- Extract URLs from email content.
- Identify suspicious subject lines and message content.
- Detect potential phishing indicators.
- Generate structured JSON investigation reports.

## Tools & Technologies

- Python 3
- Kali Linux
- Email Parser
- Regular Expressions (Regex)
- JSON

## Project Structure

```text
06-Phishing-Email-Analyser/
├── samples/
│   └── suspicious_email.eml
├── scripts/
│   └── phishing_analyser.py
├── output/
│   └── analysis.json
├── reports/
│   ├── 01-suspicious-email.png
│   ├── 02-phishing-analyser-code.png
│   ├── 03-detection-results.png
│   └── 04-analysis-report.png
└── README.md
```

## Detection Capabilities

1. Urgent subject line detection.
2. Account suspension threat detection.
3. Account verification request detection.
4. Sender and Reply-To mismatch detection.
5. Unencrypted HTTP URL detection.

## Sample Investigation Results

**Email Subject:** Urgent! Verify Your Account

**Verdict:** SUSPICIOUS

**Indicators Detected:** 5

- Urgent subject line
- Account suspension threat
- Account verification request
- Reply-To differs from sender
- Unencrypted HTTP URL

## Execution

```bash
python3 scripts/phishing_analyser.py
```

View the report:

```bash
cat output/analysis.json
```

## Evidence Screenshots

### 1. Suspicious Email Sample
<img width="498" height="319" alt="Screenshot_3" src="https://github.com/user-attachments/assets/678df8a1-fa90-46b9-916c-cc65062edce1" />




### 2. Python Analyser Code
<img width="1718" height="878" alt="Screenshot_4" src="https://github.com/user-attachments/assets/2f160427-7f11-4590-bead-3f90856b8fc9" />



### 3. Detection Results
<img width="517" height="312" alt="Screenshot_1" src="https://github.com/user-attachments/assets/33202ec7-7151-4fba-86c6-c3dc20aab1e6" />



### 4. JSON Analysis Report
<img width="460" height="310" alt="Screenshot_2" src="https://github.com/user-attachments/assets/5aaf8666-5b31-4daf-88c5-1b767f32926e" />



## Skills Demonstrated

- Email security analysis
- Phishing detection
- Python scripting
- IOC extraction
- Security investigation
- JSON report generation

## Limitations

This project uses basic heuristic-based detection. It does not independently validate SPF, DKIM or DMARC, establish URL reputation, or confirm malicious activity. Findings require further investigation.

## Disclaimer

Developed for educational and authorized cybersecurity lab purposes using fictional sample email data.
