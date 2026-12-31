from SIEM to AI Security: The Journey

This project was designed and implemented as a hands-on learning exercise. I used AI assistance for technical guidance, troubleshooting, code generation, and documentation. Configurations were implemented in my homelab and personally validated where indicated. AI-generated scripts are identified separately from independently authored work.

# Cedar Valley Behavioral Health

## About this project

I built a home lab to practice IT support and security in a healthcare setting. Cedar Valley Behavioral Health is a fictional clinic. There are no real patients or medical records in this lab.

My goal is to understand how the computers, network, domain, database and security tools work together. I also want to practice finding problems, fixing them and documenting the results so someone else can understand what I did.

## What I have done so far

As of December 28, 2026:

- Set up a Wazuh server (SEC01) using Docker. Wazuh has three main parts: the manager receives events, the indexer stores searchable data, and the dashboard displays it.
- Moved Docker's data to a separate disk to give it more room.
- Installed Wazuh agents on my Windows domain controller (DC01) and workstation (WS01).
- Checked the Windows services, agent logs and network connections. DC01 was active on the manager and recovered from a temporary connection failure. WS01 is agent 003 (registered as XFTR-WS01); it was disconnected in the earlier manager list, although later checks on the workstation itself passed.
- Troubleshot Filebeat authentication. I have a successful connection test and a keystore entry to show for it.

My local network and domain were already set up. I have not yet set up the clinic-specific user roles, permissions or database. Those are the next parts of the project.

## What's in this repo?

| Folder | What it covers |
| --- | --- |
| [01-Infrastructure](01-Infrastructure/README.md) | Docker, Wazuh, storage and network setup |
| [02-Agent-Deployment](02-Agent-Deployment/README.md) | Installing and checking the Windows agents |
| [03-Security-Monitoring](03-Security-Monitoring/README.md) | Filebeat, alerts and security scans |
| [04-Active-Directory](04-Active-Directory/README.md) | Planned clinic accounts, groups and permissions |
| [05-Database](05-Database/README.md) | Planned SQL database with made-up records |
| [06-Incident-Response](06-Incident-Response/README.md) | Planned security exercises and recovery tests |
| [07-HIPAA-Control-Mapping](07-HIPAA-Control-Mapping/README.md) | How the lab relates to protecting healthcare information |

- [Project status](PROJECT-STATUS.md): what works and what I still need to do.
- [Evidence index](EVIDENCE-INDEX.md): the actual command outputs I saved and what they show.
- [Evidence handling](EVIDENCE-HANDLING.md): how I keep private information out of the repo.
- [Changelog](CHANGELOG.md): changes to the documentation.

Files with `.template.md` or `.template.sql` in the name are notes or forms for future work. They do not mean the work is complete. The command history is a record of what I tried, not an installation script.

This is a learning project, not a real clinic or proof of HIPAA compliance.
