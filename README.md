# wazuh-windows-fim-investigation
SOC Analyst Home Lab: Windows 11 File Integrity Monitoring and security alert investigation using Wazuh SIEM.
## Project Overview
 
This project demonstrates the configuration and investigation
of File Integrity Monitoring (FIM) alerts using Wazuh SIEM
and a Windows 11 endpoint.
 
The objective was to detect unauthorized file changes,
analyze security alerts, and practice SOC analyst
investigation procedures.
 
## Lab Environment
 
- SIEM: Wazuh
- Endpoint: Windows 11
- Monitoring Agent: Wazuh Agent
- Configuration: ossec.conf
- Detection Rule: 550
- Alert Severity: Level 7
 
## Project Objectives
 
1. Configure real-time File Integrity Monitoring.
2. Monitor a dedicated Windows test directory.
3. Generate an authorized file modification.
4. Investigate the resulting Wazuh alert.
5. Analyze file integrity changes.
6. Map the detection to MITRE ATT&CK.
 
## Investigation Summary
 
An authorized file modification was performed
inside the monitored directory.
 
Wazuh successfully detected the change and
generated Rule 550, a Level 7 alert.
 
The investigation examined:
 
- File size changes
- Modification timestamps
- MD5 hashes
- SHA-1 hashes
- SHA-256 hashes
 
## MITRE ATT&CK Mapping
 
Technique: T1565.001 - Stored Data Manipulation
 
The technique mapping provides context for
the type of activity detected.
 
The observed activity was authorized and did
not indicate a confirmed security compromise.
 
## Investigation Outcome
 
Status: Closed
 
Classification: Authorized Test Activity
 
Result: Successful File Integrity Monitoring Detection
 
## Skills Demonstrated
 
- SIEM Monitoring
- Windows Endpoint Security
- File Integrity Monitoring
- Security Alert Investigation
- Log Analysis
- MITRE ATT&CK Mapping
- Incident Documentation
 
## Evidence
 
Screenshots and supporting investigation details
are available in the screenshots and docs folders.
