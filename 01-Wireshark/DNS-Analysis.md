# DNS Traffic Analysis Using Wireshark

## 1. Objective
To capture and analyze DNS traffic and understand how domain names are resolved into IP addresses.

## 2. Lab Environment
- Operating System: Kali Linux
- Tool: Wireshark 4.6.6
- Interface: eth0
- DNS Server: 192.168.10.2
- Test domains: google.com and youtube.com

## 3. Practical Activities

### Activity 1: DNS Lookup
Used nslookup to resolve domain names.

Commands:
```bash
nslookup google.com
nslookup youtube.com
```

### Activity 2: DNS Packet Capture
Captured DNS traffic using Wireshark.

Display filter:
```text
dns
```

### Activity 3: DNS Record Analysis
Observed the following record types:

- A: IPv4 address record.
- AAAA: IPv6 address record.

### Activity 4: DNS Response Analysis
Observed DNS query and response packets.

Example:
- Source: 192.168.10.128
- Destination: 192.168.10.2
- DNS service port: 53
- Query: A google.com
- Response: A 142.250.67.46

### Activity 5: NXDOMAIN Analysis

Command:
```bash
nslookup nonexistent-domain-123456.example
```

Observed result:
```text
server can't find nonexistent-domain-123456.example: NXDOMAIN
```

NXDOMAIN means the requested domain name does not exist.

## 4. Key Learning
- Understanding DNS query and response packets.
- Identifying A and AAAA records.
- Understanding DNS port 53.
- Identifying failed DNS lookups.
- Using Wireshark display filters.

## 5. SOC Relevance
Repeated suspicious DNS queries, unusual domain patterns and frequent NXDOMAIN responses can help SOC analysts investigate possible malware activity, DNS tunnelling or domain-generation activity. A single NXDOMAIN response is not sufficient evidence of malicious activity.

## 6. Conclusion
Successfully performed DNS traffic analysis using Wireshark and Kali Linux.
