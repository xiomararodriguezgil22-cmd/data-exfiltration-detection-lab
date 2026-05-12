# DNS Tunneling - Splunk Queries

## View DNS Logs

index="data_exfil" sourcetype="dns_logs"

## - Count DNS Requests Per Host

index="data_exfil" sourcetype="dns_logs"
| stats count by src_ip

## Detect Suspicious Domains

index="data_exfil" sourcetype="dns_logs" 
| stats count by query 
| sort -count

## Detect Long DNS Queries

index="data_exfil" sourcetype="dns_logs"
| where len(query) > 30

