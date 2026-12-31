# Network diagram (draft)

This is the part of my lab that I have checked so far. It does not show the entire network.

```mermaid
flowchart LR
  DC["DC01: agent 001 (active)"] -->|"TCP 1514 works"| M
  WS["WS01: agent 003 (XFTR-WS01)"] -->|"TCP 1514 works; latest agent status unknown"| M
  subgraph SEC01["SEC01: Docker"]
    M["Wazuh manager"] -->|"Filebeat TLS on TCP 9200 works"| I["Indexer"]
    D["Dashboard"]
  end
```

Agent 003 was disconnected in the earlier list. I need a fresh check.

## What I still need to add

- Network segments/subnets (replace private addresses with labels): TODO
- Domain name (remove private details): TODO
- Gateway, DNS and virtual switches/network: TODO
- Workstation names and jobs: WS01 will be the secretary's workstation; second workstation TODO
- Database location and connection path: TODO
- Isolated security testing computer and limits: TODO
- Firewall rules and allowed/blocked connection tests: TODO

Save the confirmed network diagram as `network-topology.png` once the rest is verified.
