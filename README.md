# wazuh-siem-homelab
from SIEM to AI Security: The Journey

This project was designed and implemented as a hands-on learning exercise. I used AI assistance for technical guidance, troubleshooting, code generation, and documentation. Configurations were implemented in my homelab and personally validated where indicated. AI-generated scripts are identified separately from independently authored work.


Started: December 2026  
Status: Operational — ongoing development
Overview
This project documents the deployment, configuration, troubleshooting, and validation of a self-hosted Wazuh security information and event management (SIEM) environment. The objective is to develop practical experience with endpoint monitoring, centralized security logging, container administration, and security operations.
The environment is operational, with enrolled workstation agents, active alerts, and dashboard visualization. A beginner-oriented agent deployment tutorial is planned but has not yet been published.
Technologies
Wazuh Manager, Indexer, Dashboard and agents
Linux CLI
Docker and Docker Compose
Filebeat
YAML configuration, environment variables and Filebeat keystore
JSON security alert logs
Architecture
```mermaid
flowchart LR
    A[Workstation agents] --> B[Wazuh Manager]
    B --> C[alerts.json]
    C --> D[Filebeat]
    D --> E[Wazuh Indexer]
    E --> F[Wazuh Dashboard]
```
Logical alert flow; not a physical network diagram. Container names, versions and network topology are not documented here.
Implementation
1. SIEM deployment
Installed the Wazuh environment using Linux CLI and Docker commands.
Configured a custom dashboard password.
Established access to the dashboard and supporting services.
2. Endpoint enrollment
Installed Wazuh agents on workstations.
Verified agent enrollment and connectivity through both the dashboard and CLI.
Confirmed that monitored endpoints generated security alerts.
3. Log collection and visualization
Verified alert generation in the Wazuh Manager's JSON alert file:
```text
/var/ossec/logs/alerts/alerts.json
```
Compared locally generated alerts with dashboard events to validate the alert delivery pipeline. Failed authentication attempts produced visible alerts, including red-highlighted events in the dashboard.
4. Authentication and log-ingestion troubleshooting
During deployment, alerts were available locally but were not appearing in the dashboard. Investigation identified an HTTP 401 authentication error associated with Filebeat's connection to the indexing service.
The working diagnosis was that special characters in a plaintext password were being interpreted during configuration parsing. Credential handling was revised to reference `ES_PASS` instead of embedding the password directly in YAML configuration. The Filebeat keystore was also updated.
Following the changes, alert visibility was restored and verified in both the local JSON log and dashboard.
See Incident 001: Filebeat authentication and alert ingestion for the troubleshooting record and security considerations.
Validation results
Validation	Result
Wazuh environment deployed	Passed
Dashboard access configured	Passed
Workstation agents enrolled	Passed
Agent status verified via dashboard and CLI	Passed
Local JSON alerts generated	Passed
Filebeat authentication issue investigated and corrected	Passed
Alerts visible in dashboard after remediation	Passed
Failed authentication alerts observed	Passed
Agent deployment tutorial published	Pending
Results are based on hands-on lab observations. They do not establish comprehensive security coverage or production readiness.
Agent deployment tutorial
Status: Planned
The tutorial will demonstrate generating an installation command, installing and starting an agent, verifying its status, and confirming that security events reach the dashboard. A video link will be added after publication.
Roadmap
[x] Deploy Wazuh SIEM
[x] Establish active alert logging
[x] Visualize alerts in the dashboard
[x] Troubleshoot and restore alert ingestion
[x] Observe failed authentication alerts
[ ] Publish agent deployment tutorial
[ ] Expand Windows and Linux monitoring coverage
[ ] Evaluate pfSense syslog forwarding to Wazuh
[ ] Conduct additional controlled security validation in an isolated, authorized lab
[ ] Investigate and document security events
[ ] Configure and validate file integrity monitoring and vulnerability detection
[ ] Develop and test custom detection rules
[ ] Automate repeatable deployment tasks
Security and publication policy
All testing is restricted to systems I own or am explicitly authorized to test. Credentials, keystores, private keys, raw sensitive logs and unredacted infrastructure details are excluded from this repository. Configuration examples are illustrative and do not contain operational secrets.
References
Wazuh documentation
Docker Compose documentation
Filebeat documentation
