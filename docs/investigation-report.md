# SOC Investigation Report: Windows File Integrity Monitoring with Wazuh

## 1. Executive Summary

This report documents an **authorized file modification test** conducted in a Windows 11 home lab monitored by Wazuh SIEM. The monitored file, `C:\SOC-Lab\config.txt`, was modified and Wazuh generated a **File Integrity Monitoring (FIM)** event. The detailed alert identifies **Rule 550**, **severity Level 7**, and the description **"Integrity checksum changed."**

**Disposition:** Closed as authorized test activity. The event demonstrates successful detection of the controlled file change; it is not evidence of a confirmed compromise.

## 2. Lab Environment and Scope

| Component | Observed configuration |
| --- | --- |
| SIEM and endpoint monitoring | Wazuh |
| Windows endpoint | `SOC-SERVER` |
| Agent ID | `001` |
| Operating system | Windows 11 Home |
| Wazuh agent version | 4.14.8 |
| Agent configuration file | `ossec.conf` |
| Monitored directory | `C:\SOC-Lab` |
| Test file | `C:\SOC-Lab\config.txt` |

The `ossec.conf` screenshot shows FIM enabled under `<syscheck>` and the monitoring entry:

```xml
<directories realtime="yes" check_all="yes">C:\SOC-Lab</directories>
```

The same configuration view shows a scan frequency of `43200` seconds (12 hours). The realtime setting applies to the test directory; the scheduled scan frequency is a separate configuration setting.

## 3. Investigation Objective

Validate that the Wazuh agent detects an authorized change to a file in the monitored Windows directory, and review the resulting event metadata, rule classification, and integrity indicators.

## 4. Evidence and Investigation Sequence

1. **Endpoint connectivity verified.** The Wazuh Endpoints page displayed `SOC-SERVER`, agent `001`, as active. [Agent screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20085348.png).
2. **Detection rules reviewed.** The Wazuh rule listing displayed rule IDs, groups, descriptions, severity levels, and XML rule files. This screen is configuration context, not proof that a listed rule fired. [Rules screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20090509.png).
3. **Existing monitoring events reviewed.** A FIM dashboard view showed 288 hits over its selected time range, with visible Level 5 Windows Registry modification entries. These entries are separate from the `config.txt` test alert. [FIM event overview](../screenshots/screenshots/Screenshot%202026-12-21%20090756.png).
4. **Monitoring settings documented.** The agent configuration displayed realtime monitoring and attribute checks for `C:\SOC-Lab`. [Configuration screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20092928.png).
5. **Test modification detected.** In the Wazuh FIM Events view, `C:\SOC-Lab\config.txt` appeared with event type `modified` and a Level 7 alert. The selected 15-minute window displayed one matching event. [Detection screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20101744.png).
6. **Alert detail examined.** The document detail showed the file modification in realtime mode, reported changes to size, modification time and file hashes, and described the alert as `Integrity checksum changed.` [Detailed event screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20102443.png).
7. **Rule and technique metadata reviewed.** The detailed record showed Rule 550, Level 7 and MITRE ATT&CK mapping T1565.001, `Stored Data Manipulation` under the `Impact` tactic. [Rule metadata screenshot](../screenshots/screenshots/Screenshot%202026-12-21%20102457.png).

## 5. Key Technical Findings

| Indicator | Observation |
| --- | --- |
| Windows host | `SOC-SERVER` |
| Agent ID | `001` |
| Target file | `C:\SOC-Lab\config.txt` |
| FIM event | `modified` |
| Detection mode | `realtime` |
| Alert description | `Integrity checksum changed.` |
| Wazuh rule | `550` |
| Rule severity | `7` |
| File size before / after | `56` bytes / `92` bytes |
| Attributes reported changed | `size`, `mtime`, `md5`, `sha1`, `sha256` |
| MITRE ATT&CK mapping in alert | `T1565.001` — Stored Data Manipulation (`Impact`) |

The before-and-after MD5 values visible in the alert are different. Alongside the changed size and modification timestamp, this supports that the monitored file changed. The available screenshots do not establish who made the change beyond the documented authorized lab test.

## 6. Analyst Assessment

The evidence links a known, authorized change to a specific monitored file with an indexed Wazuh FIM event and Rule 550 alert. The event is **consistent with successful file integrity monitoring**. A rule-to-MITRE mapping categorizes the type of behavior a rule may detect; **it does not, by itself, establish malicious intent**.

The Level 5 Windows Registry events in the earlier FIM overview provide additional context about endpoint monitoring but should not be counted as part of the `config.txt` modification event.

## 7. Disposition and Outcome

- **Classification:** Authorized test activity
- **Investigation status:** Closed
- **Detection outcome:** Successful detection of the test file modification
- **Confirmed compromise:** None established by the collected evidence

## 8. Lessons Learned and Future Improvements

- Correlate alert metadata with the exact monitored file path rather than treating unrelated FIM events as confirmation of the test.
- Preserve the full event detail, including the rule ID, timestamps, changed attributes and hashes, when documenting investigations.
- Where possible, capture the action timestamp and alert timestamp together for a more precise detection timeline.
- Use clear labels to separate **observed facts**, **authorized test context**, and **analyst assessment**.

## Evidence Index

The seven supporting screenshots are stored in [`screenshots/screenshots/`](../screenshots/screenshots/). This report references each image at the relevant investigation step.

