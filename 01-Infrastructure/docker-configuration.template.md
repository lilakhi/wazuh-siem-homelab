# Docker settings to check

**Not finished — fill this in after checking the live settings.**

| Setting | Value | Where to check |
| --- | --- | --- |
| Server OS | TODO | OS version |
| Docker / Compose version | TODO | `docker version`, `docker compose version` |
| Wazuh version | 4.14.11 | [Container status](docker-container-status.txt) |
| Docker data location | /mnt/docker-data | [Disk info](docker-storage.txt) |
| Kernel map-count | TODO | `sysctl vm.max_map_count` |
| Indexer Java heap | TODO | Check current memory setting |
| Disk mount after reboot | TODO | Docker settings, fstab, reboot test |
| Configuration mounts | TODO | Check which files survive container recreation |
| Backup and restore | TODO | Save results of a restore test |

Record the date and commands. Only save reviewed configuration excerpts, never passwords or unreviewed environment output.
