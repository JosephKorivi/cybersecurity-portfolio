# SOC Lab Network Architecture

## 1. Overview

The project uses a VMware NAT-based virtual network to simulate a small enterprise security monitoring environment.

All four virtual machines communicate through the `192.168.14.0/24` network.

## 2. Infrastructure Components

| System | IP Address | Responsibility |
|---|---|---|
| Kali Linux | 192.168.14.131 | Security testing and traffic generation |
| Metasploitable | 192.168.14.139 | Vulnerable target and SSH authentication testing |
| Ubuntu Server | 192.168.14.138 | Snort 3 and Wazuh monitoring infrastructure |
| Windows 10 | 192.168.14.135 | Endpoint and Windows Security monitoring |

## 3. Monitoring Architecture

### Network Detection
Snort 3 runs on Ubuntu Server and monitors the lab network interface `ens33`. It generates JSON alerts for configured network detection rules.

### Centralized SIEM
Wazuh Manager receives and analyzes Snort alerts and endpoint security events. Wazuh Indexer stores the indexed alerts, while Wazuh Dashboard provides the investigation interface.

### Windows Endpoint Monitoring
The Wazuh agent on Windows 10 forwards Windows Security and Sysmon events to the Wazuh Manager.

### Linux Authentication Monitoring
Metasploitable forwards SSH authentication log events to the Wazuh infrastructure using Syslog over UDP port 514.

## 4. Event Flow

1. Kali Linux generates controlled network and authentication test traffic.
2. Snort 3 inspects network traffic and generates detection alerts.
3. Snort JSON alerts are collected by Wazuh.
4. Windows forwards Security and Sysmon events through its Wazuh agent.
5. Metasploitable forwards SSH authentication logs through Syslog.
6. Wazuh Manager processes events and applies custom detection rules.
7. Wazuh Indexer stores alerts for investigation.
8. Wazuh Dashboard displays the security events and correlated alerts.

## 5. Network Configuration

- Network mode: VMware NAT
- Network subnet: `192.168.14.0/24`
- Ubuntu monitoring interface: `ens33`
- Metasploitable Syslog destination: Ubuntu Server
- Windows monitoring: Wazuh Agent

## 6. Architecture Source

The corresponding Mermaid architecture diagram is maintained in:

`network-architecture.mmd`
