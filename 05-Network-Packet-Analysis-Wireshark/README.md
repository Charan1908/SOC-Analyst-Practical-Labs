# Network Packet Analysis Using Wireshark

## Project Overview
This project demonstrates practical network traffic capture and packet analysis using Wireshark and TShark on Kali Linux.

The objective was to capture network traffic, identify communication protocols, inspect TCP connections, analyze IP endpoints, and understand basic network behavior from a SOC Analyst perspective.

## Tools Used
- Kali Linux
- Wireshark 4.6.6
- TShark 4.6.6

## Environment
- Operating System: Kali Linux
- Capture Interface: eth0
- Local IP Address: 192.168.10.128
- Capture File: `traffic-capture.pcap`

## Practical Activities

### 1. Network Traffic Capture
Captured network packets on the `eth0` interface using TShark.

### 2. Packet Inspection
Inspected captured packets to identify source and destination IP addresses, protocols, ports, and packet information.

### 3. TCP Connection Analysis
Analyzed TCP SYN, SYN-ACK, and ACK flags to understand TCP three-way handshakes.

### 4. Protocol Hierarchy Analysis
Identified the following protocols:
- TCP
- UDP
- TLS
- DNS
- NTP
- ARP

The capture contained 103 packets.

### 5. TCP Conversation Analysis
Examined communication between internal and external endpoints, including HTTPS traffic over port 443 and internal communication over port 1514.

### 6. IP Endpoint Analysis
Identified communicating IP addresses and examined packet and byte statistics for each endpoint.

### 7. TCP Reliability Checks
Checked for TCP retransmissions, fast retransmissions, and TCP reset packets. No matching packets were detected by the applied filters.

### 8. TLS Handshake Analysis
Identified a TLS Client Hello containing the SNI `example.com` and a corresponding Server Hello.

### 9. UDP Conversation Analysis
Examined UDP conversations involving DNS traffic on port 53 and NTP traffic on port 123.

## Key Findings
- Captured and analyzed 103 network packets.
- Identified TCP and UDP communication.
- Observed successful TCP three-way handshakes.
- Identified DNS resolution activity.
- Observed NTP time synchronization traffic.
- Identified TLS communication with `example.com`.
- Examined internal and external IP endpoint communication.
- No TCP retransmissions or reset packets matched the applied analysis filters.

## Project Files
- `traffic-capture.pcap` – Captured network traffic.
- `Screenshots/` – Practical evidence screenshots.

## Learning Outcomes
- Network packet capture and inspection.
- TCP/IP communication analysis.
- Protocol identification.
- TCP handshake investigation.
- IP endpoint and conversation analysis.
- Basic network troubleshooting.
- Practical use of Wireshark and TShark.

## Conclusion
This project provided hands-on experience in network traffic analysis and protocol investigation. These skills are useful for SOC monitoring, network troubleshooting, and security incident investigation.

**Project Type:** Cybersecurity Practical Lab  
**Focus Area:** Network Analysis / SOC Analyst  
**Status:** Completed
