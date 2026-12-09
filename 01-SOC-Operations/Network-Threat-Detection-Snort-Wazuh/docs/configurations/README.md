# SOC Lab Configuration

## 1. Environment

| Component | Configuration |
|---|---|
| Network | VMware NAT |
| Subnet | 192.168.14.0/24 |
| Ubuntu interface | ens33 |
| Snort version | 3.13.2.0 |
| Wazuh version | 4.14.10 |
| Windows monitoring | Wazuh Agent + Sysmon |
| Deployment | Virtualized SOC lab |

## 2. Snort 3 Configuration

Snort 3 is deployed on the Ubuntu server for network traffic inspection and custom signature-based detection.

**Configuration details:**

- Configuration file: `/etc/snort/snort.lua`
- Local rules: `/etc/snort/rules/local.rules`
- Log directory: `/var/log/snort`
- Alert output: `alert_json.txt`
- Network interface: `ens33`
- HOME_NET: `192.168.14.0/24`
- EXTERNAL_NET: `!$HOME_NET`

**Live monitoring command:**

```bash
sudo /usr/local/bin/snort -c /etc/snort/snort.lua -i ens33 --daq afpacket -A alert_json -l /var/log/snort
```

**Logging:**

Snort generates JSON-formatted alerts in:

`/var/log/snort/alert_json.txt`

These alerts are collected by Wazuh for centralized monitoring.

## 3. Wazuh Configuration

Wazuh is deployed as an all-in-one installation on the Ubuntu server.

**Components:**

- Wazuh Manager: Ubuntu Server
- Wazuh Indexer: Ubuntu Server
- Wazuh Dashboard: Ubuntu Server

**Custom configuration:**

- Custom rules: `/var/ossec/etc/rules/local_rules.xml`
- Custom decoder: `metasploitable-ssh-failed`
- Snort integration: JSON localfile collection
- Archives: `/var/ossec/logs/archives/archives.json`

**Integration workflow:**

1. Snort inspects network traffic.
2. Matching traffic generates JSON alerts.
3. Wazuh monitors the Snort alert file.
4. Wazuh processes the collected events.
5. Custom rules generate security alerts.

## 4. Windows Endpoint Configuration

Windows 10 is monitored using the Wazuh Agent and Sysmon.

**Configuration details:**

- Endpoint: Windows 10
- Wazuh Agent: Installed and active
- Sysmon: Installed and running
- Sysmon version: 15.22
- Sysmon configuration: `sysmonconfig-15.21.xml`

**Monitored event channels:**

- `Security`
- `Microsoft-Windows-Sysmon/Operational`

**Monitored security events include:**

- Windows Security Event ID 4625: Failed logon
- Sysmon Event ID 1: Process creation

These events are forwarded to Wazuh for centralized endpoint monitoring and investigation.

## 5. Metasploitable Configuration

Metasploitable is used as the intentionally vulnerable target machine for controlled security testing.

**Configuration details:**

- Syslog forwarding: Ubuntu Server
- Transport: UDP
- Destination port: 514
- Purpose: SSH authentication event monitoring
- Custom decoder: `metasploitable-ssh-failed`

SSH authentication failures are processed by Wazuh custom rules for individual and repeated failure detection.

## 6. Configuration Validation

The following configuration checks were performed.

### Snort Validation

```bash
sudo /usr/local/bin/snort -T -c /etc/snort/snort.lua
```

**Result:** Configuration validated successfully with zero warnings and 228 rules loaded.

### Wazuh Service Validation

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
```

**Result:** All three services returned `active`.

### Wazuh Rule and Decoder Validation

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

**Result:** Custom Wazuh rules and decoders passed validation.

### Windows Endpoint Validation

- Wazuh Agent service was confirmed running.
- Windows Security Event ID 4625 was received by Wazuh.
- Sysmon Event ID 1 process creation events were received by Wazuh.

## 7. Outcome

The lab configuration integrates network-based monitoring through Snort 3, centralized security event analysis through Wazuh, and endpoint monitoring through Windows Sysmon.

The configuration supports network traffic detection, authentication monitoring, event correlation, and security investigation in a controlled virtual environment.
