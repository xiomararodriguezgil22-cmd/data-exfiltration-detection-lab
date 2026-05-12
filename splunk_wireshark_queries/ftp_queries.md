# Data Exfiltration via FTP 

# Wireshark queries

## capture of plaintext credentials.

ftp || ftp-data

## Login attempts

ftp.request.command == "USER" || ftp.request.command == "PASS"

## Detection of attempts to upload files to the server.

ftp contains "STOR"

## Exfiltration of a specific file.

ftp contains "csv"

ftp && frame.len > 90  
Check the TCP transmission content; traffic with large payloads is observed.

