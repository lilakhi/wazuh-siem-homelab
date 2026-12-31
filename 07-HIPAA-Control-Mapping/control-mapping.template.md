# Security measures and how I plan to test them

**Working draft — partial evidence only.** These are examples of security measures I want to practice. This is not a legal analysis or a HIPAA compliance checklist.

| Security area | My lab notes/evidence | What I still need to check |
| --- | --- | --- |
| Access control / least privilege | [AD roles](../04-Active-Directory/role-access-matrix.template.md), [database permissions](../05-Database/database-permissions.template.md) | Planned; test allowed and denied access. |
| Activity logging and monitoring | [DC01 registration](../02-Agent-Deployment/registered-agents.txt), [Filebeat connection test](../03-Security-Monitoring/filebeat-output-test.txt) | Check which events are recorded and whether alerts reach the dashboard. |
| File and data integrity | [DC01 scan log](../02-Agent-Deployment/dc-agent-reconnection.txt) | Scan finished; still need a file-change alert and database integrity tests. |
| Protecting data in transit | [TLS 1.2 certificate verification](../03-Security-Monitoring/filebeat-output-test.txt) | One connection worked; other connections and encryption of stored data not checked. |
| Login and password safety | [Keystore key names](../03-Security-Monitoring/filebeat-keystore-keys.txt) | Check that settings survive a restart/recreation and old passwords have been handled. |
| Responding to incidents and recovery | [Response plan](../06-Incident-Response/incident-response-plan.template.md), [restore test](../06-Incident-Response/backup-restore.template.md) | Plans only; drills and restoration not tested. |

Later I will add references to the actual applicable requirements, who is responsible, what is covered, test dates and results, and any problems still open, after reviewing current official guidance. None of these rows are proof of HIPAA compliance.
