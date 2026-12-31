# WS01 — checking the Wazuh agent

Date: December 28, 2026. Exact capture time and log timezone not recorded.

WS01 will be my secretary's workstation. It runs Windows 10 Education (version 10.0.19045, build 19045) and is registered as XFTR-WS01, agent 003. I have not assigned its clinic-specific groups or permissions yet.

- WazuhSvc was running.
- The connection test from Ethernet0 to SEC01 on TCP port 1514 worked.
- The earlier manager list shows 003 disconnected. I still need to run the list again to see whether it is active now.

## What the log showed

| Time | What happened |
| --- | --- |
| 20:53:00 | A new log started. |
| 20:54:42 | File integrity monitoring (FIM) scan finished (6009). |
| 20:55:09 | The security configuration assessment (SCA) using `cis_win10_enterprise.yml` finished in 139 seconds. |
| 20:55:09 | An interval warning was logged and another scan started. |
| 20:55:57 | The second scan finished in 48 seconds. |

Even though the saved log is named "reconnection," it doesn't show an offline or online event. It proves the local scans were running, not that the workstation reconnected or that the dashboard received the results.

## What I still need to do

1. Check agent 003 in a fresh manager list and confirm the computer name.
2. Look into the interval warning and make sure the Windows 10 Enterprise scan policy works for Education. Save the actual score and failed checks.
3. Set up the clinic permissions, run a test alert and confirm it reaches the dashboard.

Evidence: [service](ws01-agent-service.txt), [connection](ws01-manager-connectivity.txt), [OS](ws01-operating-system.txt), [log](ws01-agent-reconnection.txt).
