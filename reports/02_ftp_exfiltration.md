# Data Exfiltration via FTP

# Overview

This investigation focuses on detecting data exfiltration activity performed through the File Transfer Protocol (FTP) using Wireshark.

FTP is an insecure protocol that transmits authentication credentials and file contents in plaintext. Attackers commonly abuse FTP to transfer sensitive files outside the network because many legacy environments still allow outbound FTP communications.

The objective of this investigation is to identify suspicious FTP behavior, unauthorized file uploads, and indicators associated with data exfiltration attempts.

---

# MITRE ATT&CK

| Technique | Description |
|---|---|
| T1048 | Exfiltration Over Alternative Protocol |
| T1020 | Automated Exfiltration |
| T1071 | Application Layer Protocol |
| T1041 | Exfiltration Over C2 Channel |

---

# Objective

The objective of this analysis was to identify indicators of FTP-based data exfiltration by analyzing authentication activity, file transfer operations, and abnormal outbound traffic patterns.

The investigation focused on:
- Detecting FTP login attempts
- Identifying uploaded files
- Monitoring outbound file transfers
- Detecting suspicious data movement through FTP sessions

---

# Indicators of Compromise (IOCs)

The following indicators were identified during the investigation:

- FTP authentication attempts transmitted in plaintext
- Use of FTP commands such as `USER`, `PASS`, and `STOR`
- Outbound file uploads to external systems
- Transfer of sensitive `.csv` files
- Large FTP packets associated with file movement
- Repeated FTP sessions from internal hosts
- Abnormal outbound traffic volume over port 21

# Wireshark Analysis

## Detection of Plaintext FTP Credentials

![FTP Wireshark Analysis](../screenshots/ftp/ftp_wireshark_overview.png)

The filter shows login traffic. Multiple login attempts were observed from various internal IP addresses (.104, .106, .103) to external destinations. Additionally, usernames such as admin, backup, and dev were detected. This proves that anyone who intercepts the traffic can see who is logging in and where.

## Login attempts

![FTP Wireshark Analysis](../screenshots/ftp/ftp_wireshark_credentials.png)

If we look at the source IP addresses (.104, .106, .103, .101), it is not a single machine that is attacking. The attack is distributed across several machines on the internal network, all targeting the same destination (185.203.119.12).

Looking at the “Time” column, there are entries from 2025-09-01, then from the 18th, and then from the 24th. This means that the network compromise was not a one-day event, but a persistent intrusion that lasted for weeks.

## Detection of FTP File Upload Activity

![FTP Wireshark Analysis](../screenshots/ftp/ftp_wireshark_file_upload.png)

The STOR command in FTP is used to upload files. Even though the filter is applied, the information column shows USER commands, suggesting constant login activity prior to file transfers.

## Exfiltration of a specific file.

![FTP Wireshark Analysis](../screenshots/ftp/ftp_wireshark_csv_transfer.png)

The “Follow TCP Stream” feature was used here. On the right (point 5), the theft is clearly visible:

Username: user

Password: user123

Uploaded file: report_454.txt

This confirms the successful exfiltration of a sensitive document. When the attacker successfully transfers a document.

## Exfiltration of Sensitive Credential Files

![FTP Wireshark Analysis](../screenshots/ftp/ftp_wireshark_large_frames.png)

This is the most relevant image. The filter searches for CSV files. If you look closely, the command in the lower panel reads:
STOR internal_passwords.csv

The attacker is uploading a file named “internal_passwords.csv” to the external server 185.203.119.12. You can even see the password used for that session: toor.

# Mitigation Recommendations

The investigation revealed multiple indicators of FTP-based data exfiltration, including plaintext credential exposure, unauthorized file uploads, and theft of sensitive data. The following security measures are recommended to reduce the risk of similar incidents:

- Disable legacy FTP services whenever possible and replace them with secure alternatives such as SFTP or FTPS.

- Restrict outbound FTP traffic at the firewall level to prevent unauthorized file transfers to external servers.

- Implement network segmentation to isolate sensitive systems and reduce lateral movement between internal hosts.

- Monitor FTP commands such as `USER`, `PASS`, and `STOR` for suspicious authentication attempts and file upload activity.

- Configure SIEM alerts for:
  - Multiple FTP login attempts
  - Repeated connections to external IP addresses
  - Large outbound file transfers
  - Uploads of sensitive file types such as `.csv`, `.txt`, or database exports

- Enforce strong password policies and prohibit the use of weak credentials such as `user123` or `toor`.

- Use Data Loss Prevention (DLP) solutions to detect and block unauthorized transfers of sensitive files.

- Monitor long-term connection patterns to identify persistent exfiltration attempts occurring over days or weeks.

- Conduct regular audits of FTP servers, user accounts, and transferred files.

- Block communication with suspicious external IP addresses such as `185.203.119.12`.

- Encrypt sensitive data both in transit and at rest to reduce the impact of interception.

- Implement endpoint detection and response (EDR) solutions to identify compromised internal hosts participating in exfiltration activity.

```md
# Conclusion

The investigation successfully identified FTP-based data exfiltration activity involving multiple compromised internal hosts communicating with the external IP address `185.203.119.12`.

Analysis revealed:
- Plaintext credential exposure
- Repeated FTP authentication attempts
- Unauthorized file uploads
- Exfiltration of sensitive credential databases

The findings demonstrate how insecure legacy protocols such as FTP can be abused by attackers to steal sensitive organizational data.