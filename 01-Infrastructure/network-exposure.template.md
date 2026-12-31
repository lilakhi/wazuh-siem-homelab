# Ports and network access

**Still to review.** My [Docker status](docker-container-status.txt) shows these ports published on all host network interfaces.

| Port | Current binding | Who needs access? | Connection test |
| --- | --- | --- | --- |
| 443/TCP | All interfaces | TODO | TODO |
| 9200/TCP | All interfaces | TODO | TODO |
| 1514–1515/TCP | All interfaces | TODO | DC01 and WS01 reached 1514; other paths TODO |
| 514/UDP | All interfaces | TODO | TODO |
| 55000/TCP | All interfaces | TODO | TODO |

1516/TCP is listed inside the manager container; it was not shown as a published host port.

I need to check Docker networking, host firewall rules and which lab computers can actually reach these ports. Test allowed and blocked connections before and after changes. Publishing to all interfaces does not automatically mean a port is open to the internet.
