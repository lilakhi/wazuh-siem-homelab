# Evidence index

I saved 15 command outputs and one filtered command history on December 28, 2026. Private details were removed. Some original command details and timezones are missing. This list explains what I checked and points to the saved files.

| ID | Evidence file | Source | Command used (shortened) | What it shows / what it doesn't show |
| --- | --- | --- | --- | --- |
| INF-001 | [docker-command-history-redacted.txt](01-Infrastructure/docker-command-history-redacted.txt) | SEC01 historical shell history | Filtered shell history (Wazuh/Docker/Filebeat) | Commands I tried, not proof they all worked. Times and results are missing; three password entries removed. |
| INF-002 | [docker-container-status.txt](01-Infrastructure/docker-container-status.txt) | SEC01 | `docker compose ps -a` | Which containers were running, their versions and published ports. |
| INF-003 | [docker-services.txt](01-Infrastructure/docker-services.txt) | SEC01 | `docker compose config --services` | Names of the three services. |
| INF-004 | [docker-storage.txt](01-Infrastructure/docker-storage.txt) | SEC01 | `docker info; df -h; lsblk` | Where Docker stores data and how the disks are set up. Reboot not tested. |
| INF-005 | [docker-resource-usage.txt](01-Infrastructure/docker-resource-usage.txt) | SEC01 | `docker stats --no-stream` | CPU, memory and I/O at the time of the check. IDs removed. |
| AGT-001 | [registered-agents.txt](02-Agent-Deployment/registered-agents.txt) | SEC01 manager | `agent_control -l` | 001 active; 003 disconnected at that time. Original enrollment dates unknown. |
| AGT-002 | [dc-agent-service.txt](02-Agent-Deployment/dc-agent-service.txt) | DC01 | `Get-Service WazuhSvc` | Windows Wazuh service was running. |
| AGT-003 | [dc-manager-connectivity.txt](02-Agent-Deployment/dc-manager-connectivity.txt) | DC01 | `Test-NetConnection ... -Port 1514` | DC01 could reach SEC01 on port 1514. Private addresses replaced. |
| AGT-004 | [dc-operating-system.txt](02-Agent-Deployment/dc-operating-system.txt) | DC01 | `Get-CimInstance Win32_OperatingSystem` | Windows Server 2019 Standard build 17763. |
| AGT-005 | [dc-agent-reconnection.txt](02-Agent-Deployment/dc-agent-reconnection.txt) | DC01 | `Get-Content ... ossec.log -Tail 100` | Failed connection, automatic reconnection and scans finishing. No SCA score. |
| MON-001 | [filebeat-output-test.txt](03-Security-Monitoring/filebeat-output-test.txt) | SEC01 manager | `filebeat test output` | Encrypted connection and server response worked; not proof of alert delivery. |
| MON-002 | [filebeat-keystore-keys.txt](03-Security-Monitoring/filebeat-keystore-keys.txt) | SEC01 manager | `filebeat keystore list` | Lists ES_PASS, not the password. |
| AGT-006 | [ws01-agent-service.txt](02-Agent-Deployment/ws01-agent-service.txt) | WS01 | `Get-Service WazuhSvc` | Windows Wazuh service was running. |
| AGT-007 | [ws01-manager-connectivity.txt](02-Agent-Deployment/ws01-manager-connectivity.txt) | WS01 | `Test-NetConnection ... -Port 1514` | WS01 could reach port 1514; the test does not show current manager status. |
| AGT-008 | [ws01-operating-system.txt](02-Agent-Deployment/ws01-operating-system.txt) | WS01 | `Get-CimInstance Win32_OperatingSystem` | Windows 10 Education build 19045. |
| AGT-009 | [ws01-agent-reconnection.txt](02-Agent-Deployment/ws01-agent-reconnection.txt) | WS01 | `Get-Content ... ossec.log -Tail 100` | Local file and configuration scans finished; interval warning. No reconnection or score shown. |

## File checksums

These SHA-256 checksums let me check whether the saved, cleaned-up files have changed. They are not the checksums of the private originals. If I replace a file, I need to update its checksum.

```text
49f1633918ab23103d47cfdc5d7bbcf1a232c9b864b482879bb757340a9fd1d4  01-Infrastructure/docker-command-history-redacted.txt
eca62da018014f8b31a31f8211e2569291c299fe669e54d59fe1ce051e495144  01-Infrastructure/docker-container-status.txt
c1def7a52b0d19fd8f4cfe25a12a99324505072432c2792dadfe24947256819e  01-Infrastructure/docker-services.txt
a293782286fc9a2fd334fcda8a5f6071450256e0a2c2230569c07990ae72e915  01-Infrastructure/docker-storage.txt
ef3d21f8143de864232fc827e5f265131bc204a2993eb9b175106e6e5eeac7dc  01-Infrastructure/docker-resource-usage.txt
e9f0b3433fca5cd49d1c67f96d0283764a57b01bba917b93d6be86f3f6e7b0cb  02-Agent-Deployment/registered-agents.txt
d4826d3f5c12c911513d21cee001618c1b3aec20e222d1cb4ec3a25c30591aea  02-Agent-Deployment/dc-agent-service.txt
53deff7bc33dd7b81750ba1215533dd18b9bfb9fae7fadb4bca4277831216a3d  02-Agent-Deployment/dc-manager-connectivity.txt
f4198ae0b00b8a009a273036e71f7a79def1ea9fc5be12151af6786de4212177  02-Agent-Deployment/dc-operating-system.txt
f890539373dcc245626bd8ef614afe4dbab08f527c1e22c3ea3530ec8005986e  02-Agent-Deployment/dc-agent-reconnection.txt
7eeb40dd5e2b41ee28e78dbd795bc1162d9a0bced06fe96d613d87d4cb96a494  03-Security-Monitoring/filebeat-output-test.txt
afb76e5b2cbc94efd80c172a7da8cc8476427795b5cd0ba3f16dace1cf9720c6  03-Security-Monitoring/filebeat-keystore-keys.txt
d4826d3f5c12c911513d21cee001618c1b3aec20e222d1cb4ec3a25c30591aea  02-Agent-Deployment/ws01-agent-service.txt
e4101cf34c2034948f8a030c012483e7da05f461675950a177f3667bd11c60fe  02-Agent-Deployment/ws01-manager-connectivity.txt
4ee507ab7e48366762159409a66fc963570e807e5be33f9b34ca586930169fb2  02-Agent-Deployment/ws01-operating-system.txt
5bc12995135d280b26c0cf3f08a00eff6df1df7a3c581514dddfd87618796134  02-Agent-Deployment/ws01-agent-reconnection.txt
```

The templates and written notes are not command output evidence.
