# Data Exfiltration Detection Lab

This project demonstrates the investigation and detection of multiple data exfiltration techniques through network traffic analysis, threat hunting methodologies, and SIEM correlation using Wireshark and Splunk.

The project focuses on identifying covert channels, suspicious outbound communications, protocol abuse, and indicators of compromise associated with data theft activities.

---

# Exfiltration Workflow

Common phases related to data exfiltration:

1. Discovery / Collection  
   Attackers identify and collect sensitive organizational data.

2. Preparation / Compression  
   Data is aggregated, compressed, encoded, or encrypted using formats such as ZIP, RAR, 7z, tar, or Base64.

3. Exfiltration Transport  
   Data is transferred through network protocols, cloud services, removable media, or covert channels.

4. Command and Control (C2) Coordination  
   Attackers coordinate transfers and confirm successful delivery of stolen information.

---

# Investigation Scenarios

| Technique | Analysis Platform |
|---|---|
| HTTP Exfiltration | Wireshark + Splunk |
| FTP Exfiltration | Wireshark |
| ICMP Exfiltration | Wireshark |
| DNS Tunneling | Wireshark + Splunk |

---

# Tools Used

- Wireshark
- Splunk
- Network Traffic Analysis
- Threat Hunting Methodologies
- MITRE ATT&CK Framework

---

# Skills Demonstrated

- Network Traffic Analysis
- SIEM Investigation
- Threat Hunting
- Detection Engineering
- IOC Identification
- Log Correlation
- Packet Inspection
- Protocol Analysis
- Detection Rule Development
- Security Monitoring

---

# MITRE ATT&CK Techniques

| Technique ID | Description |
|---|---|
| T1048 | Exfiltration Over Alternative Protocol |
| T1041 | Exfiltration Over C2 Channel |
| T1071.001 | Application Layer Protocol: Web Protocols |
| T1071.004 | Application Layer Protocol: DNS |
| T1095 | Non-Application Layer Protocol |
| T1020 | Automated Exfiltration |
| T1001 | Data Obfuscation |

---

# Repository Structure

```text
data-exfiltration-detection-lab/
|__ logs/
│
├── reports/
│   ├── http_exfiltration.md
│   ├── ftp_exfiltration.md
│   ├── icmp_exfiltration.md
│   └── dns_tunneling.md
│
├── screenshots/
│
├── splunk_wireshark_queries/
│
└── README.md
```

---

# Investigation Reports

| Report | Description |
|---|---|
| HTTP Exfiltration | Detection of suspicious HTTP POST requests and credential theft |
| FTP Exfiltration | Detection of plaintext credentials and unauthorized file uploads |
| ICMP Exfiltration | Detection of covert ICMP tunnels and embedded payload data |
| DNS Tunneling | Detection of DNS-based covert communication channels |

---

# Detection Techniques

The project includes detection methodologies based on:

- Packet size anomalies
- Traffic frequency analysis
- Protocol abuse detection
- Payload inspection
- Suspicious domain analysis
- Encoded data detection
- SIEM correlation
- Behavioral threat hunting

---

# Key Findings

The investigations successfully identified multiple forms of covert data exfiltration involving:

- Plaintext credential theft
- Suspicious outbound communications
- Large anomalous payloads
- Protocol tunneling
- Encoded data transfers
- Compromised internal hosts
- Persistent exfiltration channels

The project demonstrates how attackers abuse trusted protocols such as HTTP, FTP, ICMP, and DNS to bypass traditional network security controls and exfiltrate sensitive organizational data.