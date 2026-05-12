# DNS Tunneling Detection Analysis

## Overview

This investigation focuses on detecting DNS tunneling activity through network traffic analysis and SIEM correlation using Wireshark and Splunk.

DNS tunneling is commonly used by attackers to exfiltrate data while bypassing traditional network security controls. The technique abuses DNS queries by embedding encoded data inside subdomains.

---

# MITRE ATT&CK

| Technique | Description |
|---|---|
| T1071.004 | Application Layer Protocol: DNS |
| T1048 | Exfiltration Over Alternative Protocol |

---

# Objective

The objective of this analysis was to identify indicators of DNS-based data exfiltration by analyzing suspicious DNS traffic patterns.

---

# Indicators of Compromise (IOCs) 

The following indicators were identified during the investigation:

- High volume of outbound DNS requests from multiple internal hosts
- Long and randomized DNS subdomains associated with `tunnelcorp.net`
- DNS queries directed to the external DNS server `8.8.8.8`
- DNS packets with abnormal frame sizes greater than 70 bytes
- Repeated DNS requests generated at a high frequency
- Multiple compromised internal hosts communicating with the same suspicious domain
- Unique subdomains observed in nearly every DNS request, indicating fragmented data transfer
- Encoded-looking strings embedded within DNS query names
- Persistent DNS tunneling activity occurring over an extended period of time
- DNS traffic patterns inconsistent with legitimate browsing behavior

Suspicious internal IP addresses identified:

192.168.1.101
192.168.1.102
192.168.1.103
192.168.1.104
192.168.1.105

# Wireshark Analysis

## High volume of DNS queries

The DNS display filter has been applied. This means that Wireshark is hiding all other traffic (TCP, HTTP, etc.).

![DNS Wireshark Analysis](../screenshots/dns/dns_wireshark_overview.png)

When reviewing the list of packets, a very specific and suspicious pattern becomes apparent:

Source and Destination: Several internal devices (IPs in the range 192.168.1.101 to 105) are sending queries to Google’s DNS server (8.8.8.8).

 Legitimate traffic to domains such as github.com, google.com, and wikipedia.org is also observed.

Suspicious Activity (DNS Tunneling): There are multiple queries to subdomains of tunnelcorp.net

## Long and randomized subdomains
 
A filter was used to display only the queries. In other words, the packets sent from the user's computer to the DNS server asking, “What is the IP address of this domain?”

![DNS Wireshark Analysis](../screenshots/dns/dns_wireshark_queries.png)

While queries to google.com or wikipedia.org have a normal structure, queries to tunnelcorp.net use extremely long subdomains composed of seemingly random characters (e.g., g5ft5ma3dtbl14q7im4r...)

Analysis indicates that the attacker is using port 53 (DNS) because they know that most firewalls leave it open so users can browse the web. When using the filter, it is confirmed that traffic is leaving the network to the outside (8.8.8.8), indicating that data is “leaking” from the internal network.

## Detecting Oversized DNS Packets

A filter was applied to display only packets with a frame size greater than 70 bytes, since common domains typically range from 55 to 65 bytes.

![DNS Wireshark Analysis](../screenshots/dns/dns_wireshark_large_packets.png)

As a result, it can be seen that the suspicious domain has an extremely long name and a frame size of 81, which is an indicator of DNS exfiltration.

Finally, we monitored the traffic leaving the internal network to the domain tunnelcorp.net to determine when the malware began attempting to communicate with its server and how frequently it does so; we were also able to identify the internal IP addresses being used to extract data.

![DNS Wireshark Analysis](../screenshots/dns/dns_wireshark_tunnelcorp_filter.png)

The DNS tunneling attempt was successfully identified. Analysis of the network traffic reveals the following:
•    Several internal hosts have been compromised.
•    All of these hosts are sending data in fragments using tunneling techniques.
•    Only one external domain has been identified as the recipient of DNS queries.

# Splunk Analysis

Splunk performs the same analysis as Wireshark, but while Wireshark shows what was captured at a specific moment, Splunk allows you to see whether that tunnel from tunnelcorp.net has been active over the past 30 days, for example.

![DNS Splunk Analysis](../screenshots/dns/dns_splunk_overview.png)

The compromised addresses are now being identified.

![DNS Splunk Analysis](../screenshots/dns/dns_splunk_src_ip_stats.png)

The image shows that all packets are grouped by their source IP address and indicates how many DNS requests each one made.

In this case, you can see that the IP addresses .104 and .101 have a much higher packet count than the others. This helps determine which computer to disconnect from the network first.

By identifying the frequency of the attack, you can determine how often the DNS request occurs.

![DNS Splunk Analysis](../screenshots/dns/dns_splunk_query_frequency.png)

Standard domains (such as google.com) will show a high count because many devices access them.

Tunnel domains (...tunnelcorp.net) typically show a count of 1, because each subdomain is a unique and distinct piece of data. This confirms that it is not repetitive traffic, but a constant stream of new data.

Finally, only the domain length is filtered; this filter is similar to the one in Wireshark, but in Splunk, the number of characters in the domain is used for the query.

![DNS Splunk Analysis](../screenshots/dns/dns_splunk_long_domains.png)

By filtering to show only queries longer than 30 characters, normal traffic (google.com, github.com) was automatically filtered out, leaving only the long, encoded strings that are sending information to the attacker.

# Mitigation Recommendations

- Restrict outbound DNS traffic
- Monitor DNS query length anomalies
- Alert on high-frequency DNS requests
- Use internal DNS resolvers only
- Implement DNS security monitoring
- Block suspicious external domains

Suspicious domain observed:

```text
tunnelcorp.net

