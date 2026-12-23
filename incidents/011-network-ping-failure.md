# Incident 011 — Network Ping Failure Caused by a Missing Return Route

## Summary

On December 23, 2026, an isolated Linux network lab on `server01` lost ICMP connectivity from `198.18.10.10` to `198.18.10.20`. The first test sent one packet and received zero replies.

## Investigation and root cause

I checked the IPv4 addresses and route lookups in both network namespaces:

```bash
ip -n dc-net-client -br -4 addr
ip -n dc-net-client route get 198.18.10.20
ip -n dc-net-peer -br -4 addr
ip -n dc-net-peer route get 198.18.10.10
```

Both interfaces were up. The client had `198.18.10.10/24` and a direct route to the peer through `lab-client`. The peer had `198.18.10.20/32`, and its lookup for the client returned `RTNETLINK answers: Network is unreachable`. The peer's incorrect prefix left it without a return route to the client.

## Resolution and verification

I restored the peer's address to `198.18.10.20/24` on `lab-peer`. The return route then resolved through `lab-peer` with source address `198.18.10.20`. A retest from the client sent three packets, received three replies, and showed **0% packet loss**.

## Monitoring and ticketing

I configured the Zabbix agent item `lab.net.ping` to test connectivity from the client namespace. I resolved a collection error by granting the agent passwordless sudo for the specific probe script without arguments. Zabbix then recorded `1` with connectivity and `0` when I reproduced the failure.

After I enabled the network trigger, Zabbix raised Warning event `4543` at 18:10:13 on December 23, 2026. Zammad received the corresponding problem notification and created a ticket. Recovery notification and ticket closure for this event are pending verification.

## Evidence

![Zammad ticket creation for Zabbix event 4543](screenshots/incidents-011/0-zammad-network-ticket-created.webp)

| Filename | Evidence |
| --- | --- |
| [0-zammad-network-ticket-created.webp](screenshots/incidents-011/0-zammad-network-ticket-created.webp) | Zammad problem notification for Zabbix event 4543 |
| [01-network-ping-failure.png](screenshots/incidents-011/01-network-ping-failure.png) | Initial ping failure |
| [02-network-route-diagnosis.png](screenshots/incidents-011/02-network-route-diagnosis.png) | Address prefixes and missing return route |
| [03-network-ping-restored.webp](screenshots/incidents-011/03-network-ping-restored.webp) | Restored return route and three successful replies |
| [04-zabbix-network-probe-working.webp](screenshots/incidents-011/04-zabbix-network-probe-working.webp) | Zabbix value of 1 |
| [04b-zabbix-network-probe-failed.webp](screenshots/incidents-011/04b-zabbix-network-probe-failed.webp) | Zabbix value of 0 |
