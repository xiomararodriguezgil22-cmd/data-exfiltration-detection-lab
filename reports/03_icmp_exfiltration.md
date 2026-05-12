# Data exfiltration via ICMP

# Overview

This investigation focuses on detecting data exfiltration activity performed through the Internet Control Message Protocol (ICMP) using Wireshark analysis.

ICMP is a network protocol commonly used for diagnostic and troubleshooting purposes, such as the `ping` command. Because ICMP traffic is often trusted and allowed through firewalls, attackers may abuse it as a covert communication channel to transfer sensitive data outside the network.

In ICMP-based exfiltration attacks, malicious actors can embed encoded or fragmented data inside ICMP Echo Request and Echo Reply packets, allowing information to leave the network while blending in with normal network diagnostics traffic.

The purpose of this investigation is to identify suspicious ICMP behavior, abnormal packet sizes, repetitive communication patterns, and indicators associated with covert data exfiltration activity.

# MITRE ATT&CK

| Technique | Description |
|---|---|
| T1048 | Exfiltration Over Alternative Protocol |
| T1095 | Non-Application Layer Protocol |
| T1041 | Exfiltration Over C2 Channel |
| T1001 | Data Obfuscation |

---

# Objective

The objective of this analysis was to identify indicators of ICMP-based data exfiltration by analyzing suspicious ICMP traffic patterns, abnormal packet sizes, repetitive echo requests, and covert communications between internal and external systems.

The investigation focused on:

- Detecting abnormal ICMP Echo Request activity
- Identifying unusually large ICMP packets
- Monitoring repetitive ICMP communications
- Detecting covert outbound data transfers
- Identifying suspicious external destinations
- Investigating encoded or fragmented payloads within ICMP traffic

---

# Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

- High volume of ICMP Echo Request packets
- Repetitive ICMP communications between internal and external hosts
- ICMP packets with unusually large payload sizes
- Continuous ICMP traffic inconsistent with normal network diagnostics
- Encoded or fragmented data embedded within ICMP packets
- Persistent outbound ICMP communications to a single external destination
- Abnormal frequency of ping requests
- ICMP traffic occurring outside normal administrative activity
- Suspicious data transfer patterns using ICMP as a covert channel

# Wireshark Analysis

## General ICMP Traffic Filtering

![ICMP Wireshark Analysis](../screenshots/icmp/filter_icmp_request.png)

In this screenshot, the filter `icmp.type == 8` was applied, which displays only Echo (ping) requests. There is constant ping activity sent from various local IPs (range 192.168.1.x) to different destinations. A key detail is the label (no response found!), which indicates that the destination devices are not responding, possibly because they are turned off or have an active firewall.

## Identifying Anomalous Traffic Based on Size

![ICMP Wireshark Analysis](../screenshots/icmp/filtering_large_anomalous_packets.png)

By refining the search with the filter `icmp.type == 8 and frame.len > 100`, we have identified packets larger than the standard size (148 bytes versus the usual 32 bytes). All of these packets are directed to an external or management IP address (10.0.0.254). This size discrepancy is a clear sign of data exfiltration or an ICMP tunnel, as the ping data field is being used to carry additional information.

## Data Payload Inspection

![ICMP Wireshark Analysis](../screenshots/icmp/payload_exfiltration_inspection.png)

This image confirms the suspicion raised by the previous capture. Upon inspecting packet 8392, the hex dump (Data) reveals that the ICMP traffic contains readable text rather than random padding data. A “Flag” and references to a “File Hash” and a backup.tar file can be clearly identified. This demonstrates that the ICMP protocol was used to conceal and extract sensitive information from the network.

# Mitigation Recommendations

The investigation revealed indicators of ICMP-based data exfiltration involving abnormal ping activity, oversized ICMP packets, and embedded sensitive data within ICMP payloads. The following security measures are recommended to reduce the risk of similar attacks:

- Restrict outbound ICMP traffic to only systems and administrators that require it for legitimate network diagnostics.

- Block unnecessary ICMP Echo Request and Echo Reply traffic at network firewalls and perimeter devices.

- Monitor ICMP packet sizes and generate alerts for unusually large payloads or abnormal traffic patterns.

- Configure SIEM detections for:
  - High-frequency ICMP Echo Requests
  - Oversized ICMP packets
  - Continuous ICMP communications to external hosts
  - ICMP traffic containing readable or encoded payloads

- Inspect ICMP payload data for signs of embedded text, encoded content, file names, hashes, or suspicious strings.

- Implement network segmentation to prevent compromised internal systems from communicating freely with external infrastructure.

- Use Intrusion Detection and Prevention Systems (IDS/IPS) capable of detecting ICMP tunneling behavior.

- Establish baseline ICMP activity to identify deviations from normal network diagnostic usage.

- Block or monitor communication with suspicious external or management IP addresses such as `10.0.0.254`.

- Deploy Endpoint Detection and Response (EDR) solutions to identify hosts generating abnormal ICMP traffic.

- Conduct regular threat hunting activities focused on covert channels and non-standard protocol usage.

- Limit outbound network communications to approved destinations through egress filtering policies.

- Encrypt and securely store sensitive files to reduce the impact of potential data theft.

- Continuously monitor for signs of covert communication channels using protocols not typically associated with data transfer.