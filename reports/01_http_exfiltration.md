# Data Exfiltration via HTTP

# Overview

This investigation focuses on detecting data exfiltration activity performed through the Hypertext Transfer Protocol (HTTP) using Wireshark and Splunk analysis.

HTTP is one of the most commonly abused protocols for data exfiltration because outbound web traffic is typically allowed through firewalls and proxy devices. Attackers frequently use HTTP POST requests, encoded payloads, and abnormal web communications to transfer sensitive data to external servers while blending in with legitimate traffic.

The purpose of this investigation is to identify suspicious outbound HTTP activity, unauthorized file transfers, and indicators associated with covert data exfiltration.

---

# MITRE ATT&CK

| Technique | Description |
|---|---|
| T1048 | Exfiltration Over Alternative Protocol |
| T1071.001 | Application Layer Protocol: Web Protocols |
| T1041 | Exfiltration Over C2 Channel |
| T1020 | Automated Exfiltration |

---

# Objective

The objective of this analysis was to identify indicators of HTTP-based data exfiltration by analyzing outbound web traffic, suspicious POST requests, abnormal payload sizes, and communications with external servers.

The investigation focused on:

- Detecting suspicious HTTP POST requests
- Identifying outbound transfers of sensitive data
- Monitoring unusual web traffic patterns
- Detecting abnormal payload sizes
- Identifying suspicious external destinations
- Investigating repetitive HTTP communications

---

# Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

- High volume of outbound HTTP POST requests
- Suspicious communications with external IP addresses
- Large HTTP payloads associated with data transfers
- Repeated connections to the same external destination
- Encoded or unusual HTTP parameters
- Abnormal User-Agent strings
- Outbound transmission of sensitive files or data
- Persistent web sessions used for data transfer
- HTTP traffic occurring outside normal business activity

# Wireshark Analysis

## Traffic Overview

![HTTP Wireshark Analysis](../screenshots/http/http_wireshark_overview.png)

 When the filter is applied, a steady stream of unfiltered HTTP (Hypertext Transfer Protocol) traffic is displayed. There is rhythmic activity from various internal hosts (10.10.10.x network) sending GET and POST requests to different external IP addresses.

## Detection of HTTP POST Requests

![HTTP Wireshark Analysis](../screenshots/http/http_wireshark_Requests.png)

Applying the filter `http.request.method == "POST"` identifies data being sent from the internal network to the outside. This reveals that the number of packets is significantly reduced, showing that several machines are sending information to endpoints such as `/v1/sync/upload` and `/index.html`.

## Identification of Anomalous Packets

Here, the search is refined by filtering POST packets longer than 500 bytes (frame.len > 500).

![HTTP Wireshark Analysis](../screenshots/http/http_wireshark_framelen500.png)

This is a key cybersecurity technique for detecting data exfiltration; while a status command is small, data theft typically generates larger packets. The image shows a group of suspicious packets (from 2047 to 2135) larger than 500 bytes that require in-depth inspection.

## Detection of Sensitive Data Exfiltration

When filtering for packets larger than 750 bytes, a critical frame (Frame 3589) is identified. When performing a “Follow TCP Stream,” a serious security incident is confirmed: the exfiltration of credentials in plain text.

![HTTP Wireshark Analysis](../screenshots/http/http_wireshark_framelen750.png)

The following information was found to have been leaked:
Usernames, administrator passwords (F!n@nc3#2025), SSH keys, VPN gateway routes, and database credentials.

In addition, traffic is directed to api.cloudsync-services.com, indicating that a synchronization service (possibly malicious or compromised) is being used to extract sensitive information from the Finance Department.

# Splunk Analysis

This image shows a steady stream of unfiltered HTTP (Hypertext Transfer Protocol) traffic. It shows rhythmic activity from various internal hosts (10.10.10.x network) sending GET and POST requests to different external IP addresses.

![HTTP Splunk Analysis](../screenshots/http/http_splunk_overview.png)

When refining the search with `method=POST`, the number of events is reduced by exactly half (3,075 events). This indicates that the network exhibits highly symmetrical behavior between read and write requests.

![HTTP Splunk Analysis](../screenshots/http/http_splunk_Request.png)

While well-known domains such as dropbox.com or github.com have hundreds of events with a maximum size of 450 bytes, the domain api.cloudsync-services.com appears with a single event of 654 bytes.

As a result, the low event count (frequency) combined with an unusual packet size (volume) flags this domain as highly suspicious of being an exfiltration channel.

![HTTP Splunk Analysis](../screenshots/http/http_splunk_bytes.png)

This filter accurately identified the source IP (192.168.1.103), the destination (185.203.119.12), the domain (api.cloudsync-services.com), and the endpoint (/v1/sync/upload).

![HTTP Splunk Analysis](../screenshots/http/http_splunk_bytes600.png)

Finally, this query in Splunk confirms exactly the same incident detected in Wireshark, revealing which internal machine was responsible and when the exfiltration of the finance credentials occurred.

## Identified Infrastructure

Suspicious Domain:
api.cloudsync-services.com

External IP:
185.203.119.12

Compromised Host:
192.168.1.103

# Conclusion

The investigation successfully identified HTTP-based data exfiltration activity involving sensitive financial and administrative credentials.

Analysis in Wireshark and Splunk revealed:
- Suspicious outbound HTTP POST requests
- Large anomalous payloads
- Communications with suspicious external infrastructure
- Exfiltration of plaintext credentials and SSH keys

The investigation demonstrates how attackers can abuse legitimate web protocols to covertly transfer sensitive organizational data outside the network perimeter.

# Mitigation Recommendations

- Restrict outbound HTTP and HTTPS communications to approved destinations only.

- Implement proxy filtering and web application monitoring to detect suspicious POST requests and abnormal upload behavior.

- Monitor outbound traffic for unusually large HTTP payloads and repetitive uploads to external domains.

- Configure SIEM alerts for:
  - High-volume HTTP POST requests
  - Large outbound HTTP packets
  - Communications with newly observed or rare domains
  - Abnormal User-Agent strings

- Use Data Loss Prevention (DLP) solutions to detect unauthorized transmission of sensitive files, credentials, and internal documentation.

- Inspect encrypted and unencrypted web traffic for suspicious exfiltration patterns.

- Block communication with suspicious external infrastructure such as:
    - `185.203.119.12`
    - `api.cloudsync-services.com`

- Enforce least-privilege access controls to reduce exposure of sensitive credentials and SSH keys.

- Implement network segmentation to isolate critical departments such as Finance from unrestricted outbound internet access.

- Conduct regular credential rotation and revoke compromised passwords immediately.

- Deploy Endpoint Detection and Response (EDR) solutions to identify compromised hosts involved in exfiltration activity.

- Monitor long-term web communication patterns to detect persistent outbound connections and covert data transfer channels.

