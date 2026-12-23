# Incident 011 — Network ping failure caused by a missing return route

**Connectivity restored · Warning severity (Zabbix) · Home lab simulation**

A test client on `server01` lost ICMP connectivity to its peer. I traced the failure to an incorrect IPv4 prefix on the peer, restored its return route, and verified **0% packet loss**. During a monitored replay, Zabbix raised event `4543` and Zammad received the problem notification.

| Incident detail | Finding |
| --- | --- |
| Environment | CentOS Stream on VirtualBox |
| Affected path | `198.18.10.10` → `198.18.10.20` on `server01` |
| Impact | The lab client received no ICMP replies from its peer. |
| Monitoring and ticketing | Zabbix and Zammad |
| Scope | Simulated outage in two isolated Linux network namespaces |

## Detection

During the monitored replay on December 23, 2026, the Zabbix item `lab.net.ping` reported `0`. After I enabled the trigger, Zabbix raised Warning event `4543` at 18:10:13. The corresponding notification appeared in Zammad.

![Zabbix event 4543 delivered to Zammad](screenshots/incidents-011/0-zammad-network-ticket-created.webp)

![Zabbix Latest data showing the failed probe value of 0](screenshots/incidents-011/04b-zabbix-network-probe-failed.webp)

## Investigation

### 1. Confirm the connectivity failure

```bash
ip netns exec dc-net-client ping -n -c 3 -W 1 198.18.10.20
```

The initial run sent one packet, received zero replies, and reported 100% packet loss.

![Initial ping from the client namespace with no replies](screenshots/incidents-011/01-network-ping-failure.png)

### 2. Inspect the addressing and route in both directions

```bash
ip -n dc-net-client -br -4 addr
ip -n dc-net-client route get 198.18.10.20
ip -n dc-net-peer -br -4 addr
ip -n dc-net-peer route get 198.18.10.10
```

Both interfaces were up. The client had a direct route through `lab-client`. The peer's lookup for the client returned `RTNETLINK answers: Network is unreachable`.

![Address prefixes and route lookups showing the missing return route](screenshots/incidents-011/02-network-route-diagnosis.png)

## Root cause

The peer used `198.18.10.20/32` while the client used `198.18.10.10/24`. Without a separate route to the client, the peer's `/32` left it without a path for ICMP replies.

## Resolution

I restored the peer's intended prefix on `lab-peer`.

```bash
ip -n dc-net-peer addr del 198.18.10.20/32 dev lab-peer
ip -n dc-net-peer addr add 198.18.10.20/24 dev lab-peer
```

## Recovery verification

### Return route and ICMP response

```bash
ip -n dc-net-peer route get 198.18.10.10
ip netns exec dc-net-client ping -n -c 3 -W 1 198.18.10.20
```

The peer selected `lab-peer` with source address `198.18.10.20`. The client received three replies from three packets sent, with **0% packet loss**.

![Restored return route and three successful ping replies](screenshots/incidents-011/03-network-ping-restored.webp)

### Monitoring and closure

I configured the Zabbix agent item to run the probe from the client namespace. I resolved a collection error by allowing the agent to execute only the probe script without arguments through passwordless sudo. Zabbix recorded `1` on the repaired network before the monitored replay. The recovery notification and ticket closure for event `4543` remain pending verification.

![Zabbix showing a successful probe value of 1 before the monitored replay](screenshots/incidents-011/04-zabbix-network-probe-working.webp)

## Recommended preventive measures

- **Validate both ends after an address change.** Check the intended prefix and run route lookups in both directions.
- **Test from the affected client.** Run an end-to-end probe and confirm that the monitoring trigger is enabled.

## Lessons learned

The failed ping established the symptom. The route lookups identified the missing return path. A successful route lookup and three ICMP replies verified the fix.
