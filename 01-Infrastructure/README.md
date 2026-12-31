# 01 — Infrastructure

This folder covers how I set up Wazuh on SEC01. I used Docker Compose to run the manager, indexer and dashboard on one server rather than installing each service separately.

## What I saved

- [Command history](docker-command-history-redacted.txt) — the commands I tried, with passwords removed.
- [Container status](docker-container-status.txt) — all three Wazuh 4.14.11 containers were running.
- [Service names](docker-services.txt) — manager, indexer and dashboard.
- [Storage](docker-storage.txt) — Docker uses a separate disk.
- [Resource usage](docker-resource-usage.txt) — about 2.46 GiB of RAM across the three containers at the time I checked.

## My notes

- [How I set up Wazuh and the disk](deployment-history.md)
- [Network diagram draft](network-topology.template.md)
- [Docker settings to check](docker-configuration.template.md)
- [Ports and network access](network-exposure.template.md)

## Commands I use to check SEC01

From my single-node Compose directory, with the necessary Docker permissions:

```bash
docker compose ps -a
docker compose config --services
docker info --format '{{.DockerRootDir}}'
df -h /mnt/docker-data
lsblk
docker stats --no-stream
```

These tell me the container status, service names, Docker data location, disk space and resource usage without changing anything. I still need to save the actual current settings and complete the network diagram. I won't publish the full Compose configuration because it may contain secrets.
