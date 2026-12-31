# DC01 — checking the Wazuh agent

Date: December 28, 2026. Times are from my saved log; timezone not recorded.

I checked that WazuhSvc was running and that DC01 could connect to SEC01 on TCP port 1514. The manager also listed DC01 as active (agent 001).

The [agent log](dc-agent-reconnection.txt) shows the agent lost its connection and came back on its own.

| Time | What happened |
| --- | --- |
| 20:31:58 | A new log started after log rotation. |
| 20:32:07 | The agent was offline and waiting for the server. |
| 20:32:10 | Connection failed (error 1216). |
| 20:32:20 | The agent tried connecting again. |
| 20:32:29 | The connection worked and the server responded (4102). |
| 20:32:31 | The agent was online and resumed work. |
| 20:32:34 | The CIS Windows Server 2019 configuration scan finished (46 seconds). There was an interval warning, another scan started, and rootcheck finished. |
| 20:32:45 | File integrity monitoring (FIM) scan finished. |
| 20:32:46 | The second security configuration scan finished (12 seconds). |

## What I learned

The log shows that the agent was able to reconnect automatically instead of staying offline. I don't know why the connection originally failed. I did not run this as a planned failover test. 

The scan messages tell me the scans finished, not that every security check passed. Security Configuration Assessment (SCA) checks system settings against a policy. FIM watches for changes to files. Rootcheck looks for signs of suspicious system changes. I still need to record the actual findings and test alert delivery.

Evidence: [TCP test](dc-manager-connectivity.txt), [service](dc-agent-service.txt), [manager list](registered-agents.txt), [log](dc-agent-reconnection.txt).
