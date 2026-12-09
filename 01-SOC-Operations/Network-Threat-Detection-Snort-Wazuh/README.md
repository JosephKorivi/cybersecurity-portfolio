# Network Threat Detection and Security Monitoring using Snort 3 and Wazuh

## 1. Project Overview

This project implements a virtual cybersecurity monitoring environment to detect, investigate, and monitor suspicious network activity and endpoint security events.

The lab integrates Snort 3 as a Network Intrusion Detection System (NIDS), Wazuh as a Security Information and Event Management (SIEM) platform, and Sysmon for Windows endpoint telemetry.

The environment simulates security events using Kali Linux and Metasploitable to validate detection rules, event collection, alert correlation, and security monitoring.

## 2. Objectives

- Monitor network traffic for suspicious activity.
- Detect network scans and suspicious connection patterns.
- Integrate Snort 3 alerts with Wazuh.
- Monitor Linux authentication failures.
- Collect Windows Security events and Sysmon telemetry.
- Detect repeated Windows authentication failures.
- Investigate security alerts through a centralized dashboard.

## 3. Architecture

| Component | Role | IP Address |
|---|---|---|
| Kali Linux | Security testing and attack simulation | 192.168.14.131 |
| Metasploitable | Vulnerable target system | 192.168.14.139 |
| Ubuntu Server | Snort 3 and Wazuh server | 192.168.14.138 |
| Windows 10 | Endpoint monitoring | 192.168.14.135 |

All virtual machines operate in a VMware NAT network.

## 4. Technologies Used

- Snort 3
- Wazuh SIEM
- Sysmon
- Wireshark
- Kali Linux
- Ubuntu Server
- Windows 10
- Metasploitable
- VMware Workstation

## 5. Detection Capabilities Implemented

### Network Monitoring
- ICMP traffic detection
- TCP SYN activity detection
- SYN scan detection
- UDP traffic monitoring
- DNS query detection
- HTTP traffic monitoring
- SSH connection monitoring
- SQL injection pattern detection
- Directory traversal pattern detection

### Authentication Monitoring
- Metasploitable SSH authentication failure monitoring
- Windows Security Event ID 4625 monitoring
- Repeated failed Windows network logon detection

### Endpoint Monitoring
- Sysmon process creation event collection
- Windows Security event collection
- Centralized endpoint event forwarding to Wazuh

## 6. Custom Wazuh Detection Rules

| Rule ID | Detection |
|---|---|
| 100101 | ICMP activity |
| 100102 | Generic TCP SYN activity |
| 100103 | Possible SYN scan |
| 100104 | UDP activity |
| 100105 | DNS query activity |
| 100106 | HTTP activity |
| 100107 | SSH activity |
| 100108 | SSH authentication failure |
| 100109 | Repeated SSH authentication failures |
| 100110 | Possible SQL injection pattern |
| 100111 | Possible directory traversal pattern |
| 100112 | Repeated Windows failed logons |

## 7. Validation and Results

The following activities were tested in the lab:

- Nmap SYN scan against Metasploitable, with Snort and Wazuh detection verified.
- ICMP traffic detection between lab machines.
- DNS and HTTP traffic detection.
- SSH authentication failure monitoring.
- Repeated SSH authentication failure correlation.
- Windows Security Event ID 4625 collection.
- Sysmon Event ID 1 forwarding to Wazuh.
- Five repeated Windows network authentication failures from Kali, triggering custom Wazuh rule 100112 at Level 10.
- Wazuh Manager, Indexer, and Dashboard service health verification.

## 8. Important Testing Limitations

The SQL injection and directory traversal test requests triggered their respective detection signatures. However, successful exploitation was not demonstrated.

The Windows repeated failed-logon test used an invalid username. The result validates repeated authentication failure detection, not successful password guessing against a valid account.

## 9. Project Outcome

The lab demonstrates an integrated security monitoring pipeline combining network intrusion detection, endpoint telemetry, centralized event collection, custom detection rules, and alert correlation.

## 10. Disclaimer

This project was conducted in an isolated virtual lab environment for educational and defensive cybersecurity purposes. Testing was limited to systems configured for this lab.

## 11. Author

**Joseph Korivi**

Cybersecurity | SOC Operations | Network Security | Vulnerability Assessment and Penetration Testing
