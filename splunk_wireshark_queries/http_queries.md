# Data Exfiltration via HTTP 

#  Wireshark queries

## Detection of HTTP POST Requests

http.request.method == "POST"

## Identification of Anomalous Packets

http.request.method == "POST" and frame.len > 500 

## Detection of Sensitive Data Exfiltration

http.request.method == "POST" and frame.len > 


# Splunk queries

## Raw Data Ingestion

index="data_exfil" sourcetype="http_logs"

## Output Stream Filtering

index="data_exfil" sourcetype="http_logs" method=POST

## Aggregate Behavior Analysis

index="data_exfil" sourcetype="http_logs" method=POST 
| stats count avg(bytes_sent) max(bytes_sent) min(bytes_sent) by domain
| sort – count 

## Anomaly Filter

index="data_exfil" sourcetype="http_logs" method=POST bytes_sent > 600 
| table _time src_ip uri domain dst_ip bytes_sent 
| sort - bytes_sent

