# 03 — Security monitoring

Wazuh helps me monitor the computers in my lab. The manager receives and processes agent events, Filebeat sends alert data to the indexer, and the dashboard lets me search and view the results.

I spent a lot of time working on the Filebeat connection. The latest saved test shows that Filebeat could reach the indexer and verify its certificate over TLS 1.2. I have also seen alerts during troubleshooting, but I still need to save proof of the same alert in both the manager and dashboard.

## What I saved

- [Filebeat output test](filebeat-output-test.txt) — DNS, network connection, TLS and server response worked. The endpoint reported version 7.10.2.
- [Keystore key names](filebeat-keystore-keys.txt) — ES_PASS is listed; the password is not shown.
- [DC01 agent log](../02-Agent-Deployment/dc-agent-reconnection.txt) — reconnection, rootcheck, file integrity and security configuration scans.
- [WS01 agent log](../02-Agent-Deployment/ws01-agent-reconnection.txt) — file and configuration scans finished, with an interval warning.

## Notes and tests to finish

- [How I fixed Filebeat authentication](filebeat-authentication.md)
- [Failed-login alert](failed-login-alert.template.md)
- [CIS security configuration checks](cis-assessment.template.md)
- [Dashboard screenshot](dashboard-overview.template.md)
- [File integrity monitoring](fim-validation.template.md)

## Commands I use on SEC01

```bash
docker compose exec -T wazuh.manager filebeat test output
docker compose exec -T wazuh.manager filebeat keystore list
```

The first tests communication with the indexer. The second lists the names of the saved secrets, not their values. Manager alerts are stored in `/var/ossec/logs/alerts/alerts.json`. I review the alerts locally and only export specific cleaned-up entries.
