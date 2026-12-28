# Incident 001 — Filebeat authentication and alert ingestion

**Category:** Infrastructure troubleshooting / authentication  
**Environment:** Self-hosted Docker-based Wazuh homelab  
**Status:** Resolved in lab  
**Date:** December 2026

## Symptoms and impact

Wazuh generated local alerts, but the dashboard did not display them. An HTTP 401 authentication error was observed in the ingestion pipeline. This impaired centralized visibility despite local alert generation.

## Investigation

1. Confirmed that agents were enrolled and visible through CLI and dashboard interfaces.
2. Inspected `/var/ossec/logs/alerts/alerts.json` to confirm local alert generation.
3. Investigated the authentication error and Filebeat configuration.
4. Identified special-character handling in a plaintext password as the working cause of the authentication failure.
5. Reviewed credential references in `filebeat.yml` and `docker-compose.yml`.

The presence of local alerts narrowed the investigation toward the forwarding and indexing stages rather than assuming endpoint collection had failed.

## Remediation

- Replaced inline plaintext password references in `filebeat.yml` and `docker-compose.yml` with references to `ES_PASS`.
- Updated the Filebeat keystore associated with `/var/filebeat/filebeat.keystore`.
- Used Filebeat configuration export during troubleshooting to inspect effective configuration and identify potential parsing or compatibility issues.

Illustrative configuration pattern (not a copy of the deployed configuration):

```yaml
password: "${ES_PASS}"
```

The exact secret injection method, keystore update command, service names and configuration flags depend on the deployed environment and are not reproduced here.

The reported configuration-export invocation was:

```bash
docker compose exec filebeat config export /etc/filebeat/filebeat.yml -e
```

This is recorded as reported, not as a verified portable command. Standard Filebeat syntax generally uses `filebeat export config -c /etc/filebeat/filebeat.yml -e` inside the appropriate container. Check the actual service name, executable and installed version before reproducing it. Configuration export may expose sensitive values; do not publish raw output.

## Verification

- Confirmed that local alerts continued to be generated.
- Confirmed that active alerts appeared in the dashboard after remediation.
- Observed alerts associated with failed authentication attempts, including red-highlighted dashboard events.

## Lessons learned

- A functioning endpoint agent does not guarantee successful downstream indexing.
- Validate each stage of the alert pipeline independently.
- HTTP 401 indicates an authentication problem; the status alone does not establish its root cause.
- Environment-variable substitution can reduce inline credential exposure, but it does not automatically prevent all parsing issues or secure secrets. Compose interpolation, quoting, access permissions and the secret injection mechanism still matter.
- A keystore can improve credential handling, but it must be protected and excluded from source control.
- Successful alert delivery demonstrates functionality, not exhaustive vulnerability testing or detection coverage.

## Evidence to add

- Redacted screenshot of the dashboard with active alerts.
- Sanitized excerpt of the original HTTP 401 error.
- Redacted before/after configuration diff.
- Sanitized example of a matching local and dashboard alert.

No raw evidence files are included yet. This report is based on the author's reported lab observations.
