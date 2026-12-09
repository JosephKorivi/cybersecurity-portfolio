# Network Threat Detection and Security Monitoring using Snort 3 and Wazuh

## 1. Project Overview

This project implements a virtual cybersecurity monitoring environment to detect, investigate, and monitor suspicious network activity and endpoint security events.

The lab integrates:

- **Snort 3:** Network Intrusion Detection System (NIDS).
- **Wazuh:** Security Information and Event Management (SIEM).
- **Sysmon:** Windows endpoint telemetry collection.

Kali Linux and Metasploitable are used to generate controlled security testing activity. The project demonstrates network monitoring, endpoint event collection, custom detection rules, alert correlation, and security investigation.

## 2. Objectives

- Monitor network traffic for suspicious activity.
- Detect network scans and suspicious connection patterns.
- Integrate Snort 3 alerts with Wazuh.
- Monitor Linux authentication failures.
- Collect Windows Security events and Sysmon telemetry.
- Detect repeated Windows authentication failures.
- Investigate security alerts through a centralized dashboard.

## 3. Lab Architecture

The project uses four virtual machines connected through a VMware NAT network.

| Component | Role | IP Address |
|---|---|---|
| Kali Linux | Security testing and traffic generation | 192.168.14.131 |
| Metasploitable | Vulnerable target system | 192.168.14.139 |
| Ubuntu Server | Snort 3 and Wazuh infrastructure | 192.168.14.138 |
| Windows 10 | Endpoint monitoring | 192.168.14.135 |

**Architecture diagram:** [View Network Architecture](docs/architecture/network-architecture.mmd)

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

Detailed documentation: [Detection Rules and Correlation Logic](docs/detection-rules/README.md)

## 7. Validation and Results

The following activities were tested:

| Test Scenario | Result |
|---|---|
| Nmap SYN scan against Metasploitable | Snort detection and Wazuh collection verified |
| ICMP traffic detection | Snort detection verified |
| DNS and HTTP traffic detection | Previously tested |
| SSH authentication failure monitoring | Previously tested |
| Repeated SSH authentication failure correlation | Previously tested |
| Windows Security Event ID 4625 | Collection verified |
| Sysmon Event ID 1 | Forwarding to Wazuh verified |
| Repeated Windows failed network logons | Custom rule 100112 triggered at Level 10 |

### Confirmed Detection Pipeline

A controlled Nmap SYN scan from Kali Linux against Metasploitable generated a Snort alert:

- Snort SID: `1000003`
- Detection: Possible TCP SYN Scan
- Wazuh Rule ID: `100103`
- Wazuh Severity: Level 10
- Source: Kali Linux
- Destination: Metasploitable

The corresponding alert was observed in Wazuh archives, demonstrating the Snort-to-Wazuh detection pipeline.

## 8. Important Testing Limitations

- SQL injection and directory traversal test requests triggered their respective detection signatures. Successful exploitation was not demonstrated.
- The Windows repeated failed-logon test used an invalid username. It validates repeated authentication failure detection, not password guessing against a valid account.
- ICMP detection was confirmed in Snort. Fresh Wazuh collection of that specific ICMP test was not established.

## 9. Documentation

| Document | Description |
|---|---|
| [Network Architecture](docs/architecture/README.md) | Lab topology and event flow |
| [SOC Lab Configuration](docs/configurations/README.md) | Snort, Wazuh and endpoint configuration |
| [Detection Rules](docs/detection-rules/README.md) | Custom Snort signatures and Wazuh rules |
| [Test Results](docs/test-results/README.md) | Detection validation results |
| [Incident Investigation](docs/incident-reports/windows-failed-logon-investigation.md) | Windows failed-logon investigation |

## 10. Project Outcome

The lab demonstrates an integrated security monitoring pipeline combining:

- Network intrusion detection using Snort 3.
- Centralized security event collection using Wazuh.
- Windows endpoint telemetry using Sysmon.
- Custom detection rules and threshold-based correlation.
- Authentication failure investigation.
- Alert analysis through a centralized SIEM dashboard.

## 11. Disclaimer

This project was conducted in an isolated virtual lab environment for educational and defensive cybersecurity purposes. Testing was limited to systems configured for this lab.

## 12. Author

**Joseph Korivi**

Cybersecurity | SOC Operations | Network Security | Vulnerability Assessment and Penetration Testing
