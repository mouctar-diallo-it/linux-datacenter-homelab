# Incident 011 — Network Ping Failure Caused by a Missing Return Route

## Summary

On December 23, 2026, an isolated Linux network lab on `server01` lost ICMP connectivity from `198.18.10.10` to `198.18.10.20`. The first test sent one packet and received zero replies.

## Detection and ticket creation

During a monitored replay of the failure, the Zabbix probe switched from `1` to `0`.

![Zabbix probe reporting 0 during the connectivity failure](screenshots/incidents-011/04b-zabbix-network-probe-failed.webp)

After I enabled the network trigger, Zabbix raised Warning event `4543` at 18:10:13 on December 23, 2026. Zammad received the corresponding problem notification and created a ticket.

![Zammad notification for Zabbix event 4543](screenshots/incidents-011/0-zammad-network-ticket-created.webp)

## Investigation and root cause

![Initial ping with no replies](screenshots/incidents-011/01-network-ping-failure.png)

I checked the IPv4 addresses and route lookups in both network namespaces:

```bash
ip -n dc-net-client -br -4 addr
ip -n dc-net-client route get 198.18.10.20
ip -n dc-net-peer -br -4 addr
ip -n dc-net-peer route get 198.18.10.10
```

Both interfaces were up. The client had `198.18.10.10/24` and a direct route to the peer through `lab-client`. The peer had `198.18.10.20/32`, and its lookup for the client returned `RTNETLINK answers: Network is unreachable`. The peer's incorrect prefix left it without a return route to the client.

![IPv4 prefixes and failed return-route lookup](screenshots/incidents-011/02-network-route-diagnosis.png)

## Resolution and verification

I restored the peer's address to `198.18.10.20/24` on `lab-peer`. The return route then resolved through `lab-peer` with source address `198.18.10.20`. A retest from the client sent three packets, received three replies, and showed **0% packet loss**.

![Restored return route and three successful ping replies](screenshots/incidents-011/03-network-ping-restored.webp)

## Monitoring verification

I configured the Zabbix agent item `lab.net.ping` to test connectivity from the client namespace. I resolved a collection error by granting the agent passwordless sudo for the specific probe script without arguments. Zabbix then recorded `1` with connectivity and `0` when I reproduced the failure.

![Zabbix probe reporting 1 before the monitored replay](screenshots/incidents-011/04-zabbix-network-probe-working.webp)

Recovery notification and ticket closure for this event are pending verification.
