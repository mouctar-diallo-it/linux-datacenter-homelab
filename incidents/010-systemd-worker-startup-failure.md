# systemd Worker Startup Failure

## Incident Summary

On December 22, 2026, a simulated post-deployment failure prevented
`dc-lab-worker.service` from starting on `server01`. Zabbix detected the
failed service and automatically created a ticket in Zammad.

| Field | Value |
| --- | --- |
| Environment | Linux homelab |
| Service | `dc-lab-worker.service` |
| Zabbix host | `server01.dclab.local` |
| Alert severity | Warning |
| Zabbix event ID | `4359` |
| Alert opened | 2026-12-22 at 13:32:41 |
| Alert resolved | 2026-12-22 at 16:20:11 |
| Alert duration | 2h 47m 30s |
| Final Zammad ticket state | Closed |

## Detection

I configured the `lab.worker.state` Zabbix agent item to collect the
service's systemd state. A trigger generated a Warning event when the
item returned `failed`. The existing Zabbix-to-Zammad integration
delivered the alert and created the ticket.

## Investigation and Root Cause

I reviewed the systemd journal for the affected unit:

```bash
journalctl -u dc-lab-worker.service -b -n 25 --no-pager
```

The journal reported that `/run/dc-lab-worker/worker.conf` was missing or
empty. The pre-start check exited with `78/CONFIG`, preventing systemd
from starting the worker.

## Resolution and Verification

I restored the lab configuration file with a non-empty entry and
restarted the service. Zabbix resolved event `4359`, and Zammad received
a recovery notification referencing the same event. The Zammad ticket
was then closed.

## Evidence

| Capture | Evidence |
| --- | --- |
| [01 — Zammad ticket created](screenshots/incidents-010/01-zammad-ticket-created.png) | Initial Zabbix alert received in Zammad |
| [02 — Worker root cause](screenshots/incidents-010/02-worker-root-cause.png) | systemd journal showing the configuration error and `78/CONFIG` |
| [03 — Worker service restored](screenshots/incidents-010/03-worker-service-restored.png) | systemd showing the worker running |
| [03 — Worker service restored](screenshots/incidents-010/03-worker-service-restored.png) | systemd showing the worker running |
| [05 — Zammad ticket closed](screenshots/incidents-010/05-zammad-ticket-closed.png) | Zammad ticket number and closed state |

## Skills Demonstrated

- Linux service troubleshooting with systemd and journald
- Zabbix agent item and trigger configuration
- Automated incident ticketing and recovery verification in Zammad
