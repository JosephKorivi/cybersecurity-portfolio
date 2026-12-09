
# SOC Lab – Test Results and Validation

## 1. Overview

This document records the security monitoring tests performed in the VMware-based SOC lab using Kali Linux, Metasploitable, Ubuntu Server, Windows 10, Snort 3, Sysmon, and Wazuh.

All tests were conducted in the isolated lab network `192.168.14.0/24`.

## 2. Test Environment

| System | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.14.131 | Security testing |
| Metasploitable | 192.168.14.139 | Vulnerable target |
| Ubuntu Server | 192.168.14.138 | Snort 3 and Wazuh |
| Windows 10 | 192.168.14.135 | Endpoint monitoring |

## 3. Test Cases

### Test 01 – ICMP Traffic Detection

**Objective:** Verify that Snort detects ICMP echo request traffic.

**Test command (Kali):**

```bash
ping -c 5 192.168.14.139
```

**Expected observation:**
- ICMP echo request traffic is detected by Snort.
- Corresponding events are forwarded to Wazuh.

**Result:** Passed. ICMP detection was observed.

### Test 02 – Nmap SYN Scan Detection

**Objective:** Identify TCP SYN scanning activity against Metasploitable.

**Test command (Kali):**

```bash
sudo nmap -sS -Pn -p 1-1000 192.168.14.139
```

**Expected observation:**
- Nmap identifies open ports.
- Snort detects scanning activity.
- Wazuh generates the corresponding SYN scan alert.

**Result:** Passed. The scan identified 12 open ports and detection was verified.

**Wazuh rule:** `100103`

### Test 03 – DNS Detection

**Objective:** Validate DNS traffic monitoring.

**Test command (Kali):**

```bash
nslookup example.com 192.168.14.2
```

**Expected observation:**
- DNS query traffic is generated.
- Snort detects the DNS activity.
- Wazuh receives the corresponding event.

**Result:** Passed. DNS detection was verified.

**Wazuh rule:** `100105`

### Test 04 – HTTP Traffic Detection

**Objective:** Verify HTTP traffic monitoring.

**Test command (Kali):**

```bash
curl -v http://192.168.14.139/
```

**Expected observation:**
- HTTP traffic is detected by Snort.
- JSON alerts are collected by Wazuh.

**Result:** Passed. HTTP detection and alert filtering were verified.

**Wazuh rule:** `100106`

### Test 05 – Metasploitable SSH Authentication Monitoring

**Objective:** Detect repeated failed SSH authentication attempts.

**Test activity:**

Controlled SSH authentication failures were generated from Kali against Metasploitable.

**Expected observation:**
- Individual SSH failures are detected.
- Five or more failures within 120 seconds from the same source IP trigger correlation.

**Result:** Passed. Wazuh custom rule `100109` generated a Level 10 alert.

**Related rules:**
- `100108` – Individual SSH authentication failure.
- `100109` – Repeated SSH authentication failures.

### Test 06 – Windows Security Event Monitoring

**Objective:** Verify collection of Windows failed logon events.

**Test activity:**

Five controlled failed SMB authentication attempts were generated against the Windows 10 endpoint.

**Windows event:** `4625 – An account failed to log on`

**Expected observation:**
- Windows records failed authentication events.
- The Wazuh agent forwards the events to the Wazuh Manager.
- The events are available for investigation.

**Result:** Passed. Five Event ID 4625 events from Kali were verified in Wazuh archives.

### Test 07 – Sysmon Process Creation Monitoring

**Objective:** Verify Sysmon process creation event collection and forwarding.

**Test activity (Windows PowerShell):**

```powershell
Start-Process notepad.exe
```

**Expected observation:**
- Sysmon generates Event ID 1.
- The Wazuh agent forwards the event.
- Process image, parent image, user and hash information are available.

**Result:** Passed. Sysmon Event ID 1 for `notepad.exe` was verified in Wazuh archives.

### Test 08 – Windows Repeated Failed-Logon Correlation

**Objective:** Validate custom Wazuh correlation for repeated Windows network authentication failures.

**Test source:** Kali Linux – `192.168.14.131`

**Target:** Windows 10 – `192.168.14.135`

**Observed event details:**
- Windows Event ID: `4625`
- Logon type: `3`
- Authentication: `NTLM`
- Target username: `win10kali`
- Failure status: `0xC000006D`
- Failure substatus: `0xC0000064`

**Correlation configuration:**

| Parameter | Value |
|---|---|
| Wazuh rule | 100112 |
| Frequency | 5 |
| Timeframe | 120 seconds |
| Severity | Level 10 |

**Result:** Passed. Five repeated failed network logons triggered Wazuh rule `100112`.

**Testing limitation:** The test used an invalid username (`win10kali`) because of a command-formatting error. It validated repeated failed-logon detection, not password guessing against a valid account.

## 4. Additional Signature Validation

### SQL Injection Pattern

A controlled HTTP request containing a `UNION SELECT` pattern was sent to the test target.

**Result:** The SQL injection detection signature triggered. Successful SQL injection was not demonstrated.

### Directory Traversal Pattern

A controlled HTTP request containing directory traversal sequences was sent to the test target.

**Result:** The directory traversal detection signature triggered. The server returned HTTP 400, and successful file access was not demonstrated.

## 5. Wazuh Service Health Check

**Validation command (Ubuntu):**

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
```

**Observed output:**

```text
active
active
active
```

**Result:** Passed. All three core Wazuh services were active.

## 6. Overall Test Summary

| Test | Result |
|---|---|
| ICMP detection | Passed |
| Nmap SYN scan detection | Passed |
| DNS detection | Passed |
| HTTP detection | Passed |
| SSH authentication monitoring | Passed |
| Windows Event ID 4625 monitoring | Passed |
| Sysmon Event ID 1 forwarding | Passed |
| Windows repeated failed-logon correlation | Passed |
| SQL injection pattern detection | Signature triggered |
| Directory traversal pattern detection | Signature triggered |
| Wazuh service health | Passed |

### Test Case: TCP SYN Scan Detection

**Objective:** Verify detection and centralized monitoring of TCP SYN scanning activity.

**Source:** Kali Linux (`192.168.14.131`)

**Target:** Metasploitable (`192.168.14.139`)

**Command:**
```bash
sudo nmap -sS -Pn -p 1-1000 192.168.14.139
```

**Detection Results:**

- Snort SID: `1000003`
- Snort alert: Possible TCP SYN Scan Detected
- Wazuh rule ID: `100103`
- Wazuh severity: Level 10
- Log collection: Successful

**Result:** SUCCESS

**Conclusion:** Snort successfully identified the TCP SYN scanning activity and generated an alert. Wazuh successfully collected the Snort JSON event and generated a Level 10 security alert.

## Test Case 1: ICMP Echo Request Detection

**Objective:** Verify that Snort detects ICMP echo requests generated from Kali Linux to the Metasploitable target.

**Lab Configuration:**
- Source: Kali Linux (`192.168.14.131`)
- Destination: Metasploitable (`192.168.14.139`)
- Protocol: ICMP

**Test Command:**
```bash
ping -c 4 192.168.14.139
```

**Snort Detection:**
- Rule SID: `1000001`
- Alert: `ICMP Echo Request Detected`
- Protocol: ICMP
- Action: Allow

**Observed Result:**

Snort successfully identified ICMP echo request traffic originating from Kali Linux and directed towards Metasploitable.

**Result:** SUCCESS

**Conclusion:** The custom ICMP detection signature successfully identified the network traffic and generated corresponding JSON alerts.


## 7. Conclusion

The test results demonstrate successful integration of network intrusion detection, endpoint monitoring, authentication event collection, and custom alert correlation.

Snort 3 detected configured network traffic patterns, while Wazuh centralized and correlated security events from the lab environment.

The project successfully demonstrates practical SOC monitoring and alert investigation workflows.
