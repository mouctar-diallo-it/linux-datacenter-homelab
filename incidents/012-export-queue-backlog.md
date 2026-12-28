# Incident 012 — Export queue backlog detected by Zabbix

**Resolved · Warning severity (Zabbix) · Home lab simulation**

On December 28, 2026, a simulated export queue on `server01` reached 12, exceeding the alert threshold of 10. I confirmed the value at its source, simulated clearing the backlog, and verified that Zabbix collected a value of 0. Zammad received the recovery notification for the original Zabbix event, and I confirmed that the ticket was closed.

| Incident detail | Finding |
| --- | --- |
| Environment | CentOS Stream on VirtualBox |
| Monitored host | `server01.dclab.local` |
| Impact | The simulated export queue exceeded its configured threshold. |
| Monitoring and ticketing | Zabbix and Zammad |
| Scope | Synthetic queue-depth metric in a personal lab |

## Detection

Zabbix raised `[LAB] server01: export queue backlog` at 15:18:43. The initial Zammad notification showed a queue depth of `12`, severity `Warning`, and original problem ID `4652`.

![Initial Zammad notification with queue depth 12 and Zabbix event ID 4652](screenshots/incidents-012/0-zammad-export-queue-ticket-created.webp)

## Investigation

### 1. Confirm the queue depth at the source

```bash
cat /run/dc-zabbix-export-lab/queue-depth
```

The local metric returned `12`, matching the operational data in the notification.

![Terminal showing a queue depth of 12 on server01](screenshots/incidents-012/02-export-queue-depth-confirmed.png)

### 2. Compare the reading with the trigger threshold

The observed value of `12` met the configured problem threshold of `>=10`.

## Root cause

The lab injection set the synthetic queue-depth metric to `12`. That value crossed the configured threshold and triggered the alert.

## Resolution

I simulated clearing the backlog by resetting the dedicated metric to zero, then read it back.

```bash
printf '0\n' > /run/dc-zabbix-export-lab/queue-depth
cat /run/dc-zabbix-export-lab/queue-depth
```

![Metric reset and read back as 0 on server01](screenshots/incidents-012/03-export-queue-depth-restored.png)

## Recovery verification

### Zabbix collection

In **Monitoring → Latest data**, `Lab export queue depth` showed a last value of `0` with a recent successful collection.

![Zabbix Latest data showing queue depth 0](screenshots/incidents-012/04a-zabbix-export-queue-depth-zero.webp)

### Monitoring and closure

Zammad received the recovery notification for the same original problem ID, `4652`. It reported resolution at **15:32:13**, **13 minutes 30 seconds** after the alert started. I confirmed that the Zammad ticket was closed.

![Zammad recovery notification for Zabbix event 4652](screenshots/incidents-012/05-zammad-export-queue-recovery.webp)

## Recommended preventive measures

- Verify that the same event ID appears in the initial and recovery notifications after trigger or integration changes.
- Monitor the age of the oldest queued job alongside queue depth when those metrics are available.

## Lessons learned

Reading the metric on the host confirmed the value reported in the alert. After the reset, Zabbix confirmed collection of the recovered value, and the matching event ID verified delivery of the recovery notification to Zammad. Ticket closure was checked separately.
