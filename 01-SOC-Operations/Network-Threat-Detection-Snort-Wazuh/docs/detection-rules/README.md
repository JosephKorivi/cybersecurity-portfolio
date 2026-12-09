# Detection Rules and Correlation Logic

## 1. Overview

This document describes the custom Snort 3 signatures and Wazuh detection rules implemented in the SOC monitoring lab.

The rules monitor network activity, suspicious traffic patterns, Linux authentication failures, and Windows endpoint authentication events.

## 2. Snort 3 Custom Signatures

The following nine custom Snort signatures were implemented in:

`/etc/snort/rules/local.rules`

| Snort SID | Detection | Purpose |
|---|---|---|
| 1000001 | ICMP Echo | Detect ICMP echo request activity |
| 1000002 | TCP SYN | Detect generic TCP SYN activity |
| 1000003 | SYN Scan | Identify potential TCP SYN scanning behavior |
| 1000004 | UDP Traffic | Detect non-DNS UDP traffic |
| 1000005 | DNS Query | Detect DNS queries directed to HOME_NET |
| 1000006 | HTTP Traffic | Monitor HTTP traffic |
| 1000007 | SSH Connection | Detect SSH connection attempts |
| 1000008 | SQL Injection Pattern | Detect UNION SELECT patterns in HTTP URIs |
| 1000009 | Directory Traversal Pattern | Detect directory traversal patterns in raw HTTP URIs |

### Snort Detection Tuning

- SYN scan detection uses a threshold of 20 events within 10 seconds per source IP.
- Generic HTTP alerts are limited to one alert per source IP within 10 seconds.
- Attack-specific SQL injection and directory traversal signatures are retained separately from generic HTTP alert suppression.

## 3. Custom Wazuh Detection Rules

Custom Wazuh rules are maintained in:

`/var/ossec/etc/rules/local_rules.xml`

| Wazuh Rule ID | Detection | Severity |
|---|---|---|
| 100101 | ICMP activity | As configured |
| 100102 | Generic TCP SYN activity | Level 3 |
| 100103 | Possible SYN scan | Level 10 |
| 100104 | UDP activity | Level 3 |
| 100105 | DNS query activity | Level 3 |
| 100106 | HTTP activity | Level 4 |
| 100107 | SSH connection activity | Level 5 |
| 100108 | Individual SSH authentication failure | Level 5 |
| 100109 | Repeated SSH authentication failures | Level 10 |
| 100110 | Possible SQL injection pattern | Level 10 |
| 100111 | Possible directory traversal pattern | Level 10 |
| 100112 | Repeated Windows failed logons | Level 10 |

## 4. Authentication Correlation

### 4.1 Metasploitable SSH Monitoring

A custom decoder named `metasploitable-ssh-failed` was implemented to identify SSH authentication failure messages.

- Rule 100108 detects individual SSH authentication failures.
- Rule 100109 correlates five or more failures within 120 seconds from the same source IP.

### 4.2 Windows Failed Logon Monitoring

Windows Security Event ID 4625 is collected through the Wazuh agent.

Custom rule 100112 correlates repeated authentication failures using:

- Frequency: 5 events
- Timeframe: 120 seconds
- Same source IP address
- Same target username
- Severity: Level 10

## 5. Snort and Wazuh Integration

Snort JSON alerts are collected by Wazuh through its localfile monitoring configuration.

The detection workflow is:

1. Network traffic is generated from a lab machine.
2. Snort inspects the traffic against custom signatures.
3. Matching traffic generates a JSON alert.
4. Wazuh collects the Snort alert log.
5. Wazuh applies the corresponding custom detection rule.
6. The resulting security event is available for centralized monitoring.

### Example: TCP SYN Scan Detection

| Component | Detection |
|---|---|
| Snort SID | 1000003 |
| Snort alert | Possible TCP SYN Scan Detected |
| Wazuh Rule ID | 100103 |
| Wazuh Severity | Level 10 |
| Source | Kali Linux |
| Target | Metasploitable |

**Verified result:** On December 9, 2026, an Nmap TCP SYN scan generated a Snort alert under SID 1000003. Wazuh successfully collected the event and generated a Level 10 alert under custom rule 100103.

## 6. Detection Validation

The following detection scenarios were tested during the lab exercises:

| Test | Detection Result |
|---|---|
| ICMP traffic | Verified |
| TCP SYN activity | Verified |
| Nmap SYN scan | Verified |
| UDP traffic | Verified |
| DNS queries | Verified |
| HTTP traffic | Verified |
| SSH activity | Verified |
| SSH authentication failures | Verified |
| Repeated SSH failures | Verified |
| SQL injection pattern | Signature triggered; exploitation not demonstrated |
| Directory traversal pattern | Signature triggered; file access not demonstrated |
| Windows Event ID 4625 | Verified |
| Repeated Windows failed logons | Rule 100112 triggered at Level 10 |

## 7. Important Notes and Detection Limitations

Detection signatures identify patterns of interest and do not independently prove successful exploitation or malicious intent.

- ICMP and generic TCP SYN alerts may include legitimate network activity.
- UDP and HTTP signatures can generate alerts for normal traffic.
- SQL injection and directory traversal signatures identify suspicious request patterns, not confirmed exploitation.
- Authentication failures require investigation to distinguish mistakes, invalid usernames, and actual password-guessing attempts.

The Windows brute-force correlation test used five failed network logons with an invalid username (`win10kali`) from Kali Linux. This validated repeated failed-logon detection, but did not demonstrate password guessing against a valid account.

## 8. Outcome

The custom detection logic demonstrates network event monitoring, authentication failure detection, threshold-based correlation, and centralized security alerting through Wazuh.

The verified Nmap detection demonstrates successful integration between Snort network monitoring and Wazuh centralized alerting.
