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
## Full Investigation Report

[Read the complete SOC Analyst Investigation Report](docs/investigation-report.md)
 
## Skills Demonstrated
 
- SIEM Monitoring
- Windows Endpoint Security
- File Integrity Monitoring
- Security Alert Investigation
- Log Analysis
- MITRE ATT&CK Mapping
- Incident Documentation
 
## Evidence
 
### Screenshot 1: Wazuh Agent Configuration and Connectivity

![Wazuh Active Agent](screenshots/screenshots/Screenshot%202026-12-21%20085348.png)

**Description:**

This screenshot shows the Wazuh SIEM endpoint management
dashboard displaying an active Windows 11 agent.

The monitored endpoint, SOC-SERVER (Agent ID: 001),
is running Wazuh Agent version 4.14.8.

The active status confirms that the agent is connected
to the Wazuh infrastructure and available for
security monitoring.

**SOC Analyst Skills Demonstrated:**
- Endpoint security monitoring
- Wazuh agent management
- Agent connectivity verification
- SIEM infrastructure validation
- ### Screenshot 2: Wazuh Security Rules and Alert Classification

![Wazuh Security Rules Dashboard](screenshots/screenshots/Screenshot%202026-12-21%20090509.png)

**Description:**

This screenshot displays the Wazuh SIEM rule management
dashboard, showing predefined security detection rules.

The dashboard provides visibility into rule IDs,
descriptions, associated rule groups, severity levels,
and XML configuration files.

The investigation included reviewing the Wazuh rule
structure to understand how security events are
categorized and assigned severity levels.

**SOC Analyst Skills Demonstrated:**

- SIEM detection rule analysis
- Security event classification
- Alert severity interpretation
- Wazuh rule management
- Security monitoring fundamentals
### Screenshot 3: File Integrity Monitoring Events and Registry Changes

[![Wazuh FIM Event Monitoring](screenshots/screenshots/Screenshot%202026-12-21%20090756.png)](screenshots/screenshots/Screenshot%202026-12-21%20090756.png)

**Description:**

This screenshot displays the Wazuh File Integrity
Monitoring (FIM) dashboard for the Windows 11
endpoint SOC-SERVER.

The dashboard shows 288 FIM events recorded during
the selected monitoring period.

The visible events include modifications to Windows
Registry entries under HKEY_LOCAL_MACHINE.

The displayed events have an alert severity of
Level 5.

The investigation demonstrates how Wazuh provides
visibility into monitored system changes and enables
security analysts to review file integrity events.

**SOC Analyst Skills Demonstrated:**
- File Integrity Monitoring (FIM)
- Windows Registry monitoring
- SIEM event analysis
- Security alert investigation
- Event timeline analysis
- Endpoint security monitoring
### Screenshot 4: Successful File Integrity Monitoring Detection

![Wazuh FIM File Modification Alert](screenshots/screenshots/Screenshot%202026-12-21%20101744.png)

**Description:**

This screenshot demonstrates the successful detection
of a file modification using Wazuh File Integrity
Monitoring (FIM).

During an authorized security test, the file
C:\SOC-Lab\config.txt was modified on the Windows 11
endpoint SOC-SERVER.

Wazuh recorded the file modification and generated
a security alert with severity Level 7.

The FIM dashboard displays the monitored file path,
the modification event, and the associated alert level.

This evidence validates Wazuh's ability to detect
changes to a monitored file and provide security
analysts with actionable monitoring information.

**Investigation Findings:**

- Monitored endpoint: SOC-SERVER
- Agent ID: 001
- Monitored file: C:\SOC-Lab\config.txt
- Event type: Modified
- Alert severity: Level 7
- Detection status: Successful
- Activity classification: Authorized Testing

**SOC Analyst Skills Demonstrated:**

- File Integrity Monitoring (FIM)
- Windows endpoint monitoring
- SIEM alert investigation
- File modification detection
- Security event validation
- Incident documentation

- ### Screenshot 5: File Modification and Integrity Analysis

![Wazuh File Modification Details](screenshots/screenshots/Screenshot%202026-12-21%20102443.png)

**Description:**

This screenshot displays the detailed Wazuh FIM
alert generated after an authorized modification
to C:\SOC-Lab\config.txt.

Wazuh detected the modification in real time.

The investigation identified a file size increase
from 56 bytes to 92 bytes.

Wazuh also identified changes to the file's
modification timestamp and cryptographic hashes,
including MD5, SHA-1, and SHA-256.

These findings demonstrate how file integrity
monitoring can help analysts identify and
investigate changes to monitored files.

**SOC Analyst Skills Demonstrated:**
- File integrity analysis
- Real-time security monitoring
- File metadata investigation
- Cryptographic hash analysis
- Security alert investigation
- ### Screenshot 6: Wazuh Rule 550 and MITRE ATT&CK Mapping

![Wazuh Rule 550 Investigation](screenshots/screenshots/Screenshot%202026-12-21%20102457.png)

**Description:**

This screenshot shows the detailed Wazuh FIM alert
generated following an authorized file modification.

The alert triggered Rule 550 with severity Level 7.

Wazuh mapped the event to MITRE ATT&CK technique
T1565.001 - Stored Data Manipulation.

The investigation identified changes to file size,
modification time, and cryptographic hashes.

**SOC Analyst Skills Demonstrated:**
- SIEM alert investigation
- MITRE ATT&CK mapping
- Cryptographic hash analysis
- Security event classification
- Incident documentation
- ### Screenshot 7: Wazuh File Integrity Monitoring Configuration

![Wazuh FIM Configuration](screenshots/screenshots/Screenshot%202026-12-21%20092928.png)

**Description:**

This screenshot displays the Wazuh agent configuration
file (ossec.conf) on the Windows 11 endpoint SOC-SERVER.

The File Integrity Monitoring (FIM) module is enabled
through the syscheck configuration section.

The C:\SOC-Lab directory is configured for real-time
monitoring with file attribute checking enabled.

The configuration also specifies a scheduled
integrity scan frequency of 43,200 seconds (12 hours).

This configuration demonstrates the setup of
endpoint file integrity monitoring within a
controlled SOC analyst lab environment.

**SOC Analyst Skills Demonstrated:**

- Wazuh agent configuration
- File Integrity Monitoring (FIM)
- Real-time endpoint monitoring
- XML configuration analysis
- Windows endpoint security
- Security monitoring implementation
