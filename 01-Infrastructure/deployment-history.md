# How I set up Wazuh and Docker storage

I worked through the Wazuh Docker installation from the command line. My saved [command history](docker-command-history-redacted.txt) includes both mistakes and successful steps. The numbers below are line numbers from the shell history, not times. The history shows what I tried; the separate command outputs show what was working when I checked.

| History numbers | What I was working on |
| --- | --- |
| 53–61 | Tried the early package and installer steps and changed the kernel map-count setting. I need to check its current value. |
| 66–76 | Worked on installing Docker, cloned Wazuh v4.14.11, edited the indexer Java memory setting, generated certificates and started Compose. |
| 77–86 | Worked through YAML quoting problems, Compose startup and Docker group settings. |
| 92–108 | Set up the second disk, added a mount entry in fstab, stopped Docker, copied its files with rsync, changed Docker's data location and restarted it. |
| 109–120 | Worked on the indexer password and security configuration. |
| 173–471 | Checked connected agents, troubleshot Filebeat, edited configuration and permissions, looked at alert logs and worked on recreating services. |

## What I verified afterward

- The manager, indexer and dashboard were all running Wazuh 4.14.11.
- Docker's root directory is `/mnt/docker-data` on a separate 60 GB disk. The filesystem showed 59G total, 16G used, 41G available and 28% usage.
- The system disk is 40 GB and contains the EFI and root partitions.
- I tried setting the indexer JVM heap (Java's working memory) to 2 GiB, but I have not saved proof of the current value.
- The later Filebeat test succeeded.

## Still to check

- Current OS, Docker and Compose versions, kernel map-count and Java memory settings.
- Whether the second disk mounts and Docker starts correctly after a controlled reboot.
- Whether configuration stays in place after rebuilding a container and how resource use looks over time.
- Firewall access and backup/restore.

I will not run the old commands as a script. Disk and file-copy operations can erase or damage data if used incorrectly.
