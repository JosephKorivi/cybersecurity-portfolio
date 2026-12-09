# Incident Investigation Report – Windows Failed Logon Detection

## 1. Incident Summary

| Field | Details |
|---|---|
| Incident ID | SOC-IR-001 |
| Incident Name | Repeated Windows Failed Network Logons |
| Detection Platform | Wazuh SIEM |
| Detection Rule | 100112 |
| Severity | Level 10 – High |
| Incident Date | 08 December 2026 |
| Status | Detection and investigation completed |
| Source System | Kali Linux |
| Target System | Windows 10 |

## 2. Incident Description

Repeated failed network authentication attempts were generated from the Kali Linux testing machine against the Windows 10 endpoint.

Windows Security Event ID 4625 recorded the failed logon attempts. The Windows Wazuh agent forwarded the events to the Wazuh Manager, where custom correlation rule 100112 identified repeated failures.

The rule generated a Level 10 alert after five matching events within the configured 120-second timeframe.

## 3. Lab Environment

| Component | IP Address |
|---|---|
| Kali Linux – Source | 192.168.14.131 |
| Windows 10 – Target | 192.168.14.135 |
| Ubuntu – Wazuh Server | 192.168.14.138 |

## 4. Evidence and Event Details

| Attribute | Observed Value |
|---|---|
| Windows Event ID | 4625 |
| Logon Type | 3 – Network |
| Authentication Package | NTLM |
| Logon Process | NtLmSsp |
| Source IP | 192.168.14.131 |
| Workstation Name | KALI |
| Target Username | win10kali |
| Target Domain | WORKGROUP |
| Failure Status | 0xC000006D |
| Failure Substatus | 0xC0000064 |

### Interpretation

- `0xC000006D`: Logon failure.
- `0xC0000064`: The specified username does not exist.

The username `win10kali` was used because of a command-formatting error during testing. Therefore, this incident demonstrates repeated invalid-username authentication attempts rather than incorrect-password attempts against a valid account.

## 5. Detection and Correlation

**Wazuh custom rule:** `100112`

| Detection Parameter | Configuration |
|---|---|
| Frequency | 5 events |
| Timeframe | 120 seconds |
| Source IP correlation | Same source IP |
| Username correlation | Same target username |
| Severity | Level 10 |

### Detection Outcome

- Five failed authentication events were generated.
- Windows recorded the events as Event ID 4625.
- The Wazuh agent forwarded the events.
- Wazuh correlated the matching events.
- Custom rule 100112 generated a Level 10 alert.

**Detection result: Successful.**

## 6. Investigation Findings

1. The source of the repeated failed logons was Kali Linux.
2. The destination was the Windows 10 endpoint.
3. The authentication attempts used NTLM over a network logon.
4. The target username was invalid.
5. Wazuh successfully correlated the repeated failures.
6. No successful authentication was established by this test.

## 7. Recommended SOC Response

The following actions are recommended during a real incident:

1. Validate whether the source IP belongs to an authorized testing system.
2. Identify the affected endpoint and targeted account.
3. Review authentication events before and after the alert.
4. Check for successful logons from the same source.
5. Investigate other suspicious activity associated with the source host.
6. If unauthorized activity is confirmed, restrict the source through the organization's incident-response process.
7. Preserve relevant Windows Security and Wazuh logs.

## 8. MITRE ATT&CK Mapping

**Potential technique:** T1110 – Brute Force.

This mapping is contextual: repeated failed authentication attempts are consistent with brute-force behavior, but the lab test used an invalid username and does not prove an actual password-guessing attack.

## 9. Final Assessment

The lab successfully demonstrated end-to-end detection of repeated Windows network authentication failures.

Windows Security auditing, Wazuh agent forwarding, custom correlation logic, and centralized alert monitoring worked as expected.

The test validates the detection pipeline and its ability to identify repeated authentication failures. It does not establish successful account compromise.

## 10. Evidence to Attach

- Windows Security Event ID 4625 screenshot.
- Wazuh event details screenshot.
- Wazuh custom rule 100112 alert screenshot.
- Windows endpoint and Kali network information.

## 11. Conclusion

This investigation demonstrates a practical SOC workflow involving event collection, authentication failure analysis, correlation-based detection, alert triage, and incident-response recommendations.
