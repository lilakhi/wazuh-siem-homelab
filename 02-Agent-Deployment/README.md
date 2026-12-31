# 02 — Agent deployment

I installed Wazuh agents on my Windows domain controller and workstation. An agent gathers information from a computer and sends it to the Wazuh manager so I can monitor it from SEC01.

## What I checked on December 28

- [Manager agent list](registered-agents.txt): 000 is the manager itself, DC01 is 001 (active), and XFTR-WS01 is 003 (disconnected at that time). There is no 002 in the list.
- [DC01 OS](dc-operating-system.txt): Windows Server 2019 Standard, build 17763.
- [DC01 service](dc-agent-service.txt) and [connection](dc-manager-connectivity.txt): service running and TCP 1514 reachable.
- [DC01 log](dc-agent-reconnection.txt): temporary connection failure, successful reconnection and completed scans.
- [WS01 OS](ws01-operating-system.txt): Windows 10 Education, build 19045.
- [WS01 service](ws01-agent-service.txt) and [connection](ws01-manager-connectivity.txt): service running and TCP 1514 reachable.
- [WS01 log](ws01-agent-reconnection.txt): local file and security scans finished; interval warning; no reconnection shown in this log excerpt.

WS01 is my planned secretary's workstation, registered as XFTR-WS01 (003). I have not set up its clinic permissions or captured a fresh manager status yet.

## More notes

- [DC01 results](dc-agent-validation.md)
- [WS01 results](ws01-agent-validation.md)
- [Original agent installation record](agent-enrollment.template.md)
- [DC01 settings to record](dc-agent-configuration.template.md)
- [Workstation checklist](workstation-agent.template.md)

## How I check an agent

On SEC01, from my Compose directory:

```bash
docker compose exec -T wazuh.manager /var/ossec/bin/agent_control -l
```

On DC01 or WS01, in PowerShell with the necessary permissions:

```powershell
Get-Service WazuhSvc
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 100
Test-NetConnection -ComputerName "<SEC01-LAB-IP>" -Port 1514
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber
```

The first command checks the Windows service, the second reads the last 100 log lines, the third checks the server connection and the fourth tells me the Windows version. Replace the IP placeholder privately. Never publish the agent's enrollment key.

I still need the original enrollment steps and dates. Running locally and reaching the server does not necessarily mean the manager is receiving alerts.
