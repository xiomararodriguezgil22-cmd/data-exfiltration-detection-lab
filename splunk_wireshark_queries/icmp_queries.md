# Data exfiltration via ICMP

# Wireshark queries

## General ICMP Traffic Filtering

icmp.type == 8

## Identifying Anomalous Traffic Based on Size and data Payload Inspection

icmp.type == 8 and frame.len > 100



