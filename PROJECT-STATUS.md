# Project status

Last saved lab evidence: December 28, 2026.

## What is working

| Host / component | What I checked |
| --- | --- |
| SEC01 | The Wazuh manager, indexer and dashboard containers were all running version 4.14.11. |
| Docker storage | Docker uses `/mnt/docker-data` on a separate 60 GB disk. The filesystem was 28% full. |
| DC01 | Windows Server 2019 Standard, build 17763. Agent 001 was active, the Wazuh service was running, and TCP port 1514 was reachable. The log also shows the agent reconnecting after a failed connection. |
| WS01 | Windows 10 Education, build 19045. This will be the secretary's workstation. Agent 003 (XFTR-WS01) was disconnected in the earlier manager list. Later, the service was running, TCP 1514 was reachable and local security scans were finishing. I still need a fresh manager list to confirm it is active. |
| Filebeat | The output test reached the indexer over TLS 1.2 and verified its certificate. The keystore lists `ES_PASS`. |

There is no agent 002 in the saved list. A successful connection test does not tell me whether every alert is getting to the dashboard.

## Things I need to look into

| Priority | Issue | Next step |
| --- | --- | --- |
| High | I entered a password directly into commands while troubleshooting. | Rotate it if it is still in use. Check old commits and private logs before publishing. |
| High | Docker published the indexer (9200) and API (55000) ports on all host interfaces. | Check the firewall and which computers actually need access. A published port does not necessarily mean it is accessible from the internet. |
| Medium | WS01 was disconnected in the earlier agent list. | Check its computer name and agent 003's current manager status. |
| Medium | Filebeat works now in the saved test. | Check the configuration and make sure the password setup survives container recreation. |
| Medium | Both Windows agents recorded a security scan interval warning. | Check scan scheduling and collect the actual CIS check results. Verify the Windows 10 Enterprise policy is appropriate for Education. |
| Planned | Clinic-specific AD access, the database and incident procedures. | Set them up, test them and document what happens. |

## Next steps

- [ ] Review passwords, previous Git commits and network access.
- [ ] Get a fresh agent list on SEC01.
- [ ] List the current Active Directory OUs, groups and group policies before changing them.
- [ ] Draw the actual network and check firewall rules.
- [ ] Set up clinic roles and test access using non-admin accounts.
- [ ] Choose a SQL engine and host; create tables, fictional records and permissions.
- [ ] Capture a failed-login alert and check it in both the manager log and dashboard.
- [ ] Save the CIS results and test file integrity monitoring.
- [ ] Run an incident exercise and test restoring a backup.
- [ ] Update the HIPAA-related notes based on what I have actually tested.

I have seen alerts during earlier troubleshooting, but I still need to save an alert JSON entry or dashboard screenshot in this repo. I also have not saved my original agent enrollment steps, current Compose configuration or CIS scores yet.
