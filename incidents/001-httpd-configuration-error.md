# Incident 001 — Apache HTTPD startup failure caused by an invalid port

**Resolved · High severity (Zabbix) · Home lab simulation**

Apache failed to start on `server01`, leaving the lab web service unavailable. I traced the failure to an invalid `Listen` directive, restored TCP port 80, and validated the configuration before restarting Apache. A local HTTP request returned **200 OK**, and Zabbix confirmed recovery.

| Incident detail | Finding |
| --- | --- |
| Environment | CentOS Stream on VirtualBox |
| Affected service | Apache HTTP Server 2.4 (`httpd`) on `server01` |
| Impact | Apache could not serve HTTP requests on the lab host. |
| Monitoring and ticketing | Zabbix and Zammad |
| Scope | Simulated outage in a personal lab |

## Detection

Zabbix raised a **High** severity alert, `HTTPD service is DOWN on server01`. The monitored process count had dropped to zero. I started by checking whether systemd had recorded a startup failure.

![Zabbix alert showing that HTTPD was down on server01](screenshots/incident-001/01-zabbix-httpd-down-alert.png)

## Investigation

### 1. Confirm the service failure

```bash
systemctl status httpd --no-pager
```

```text
Active: failed (Result: exit-code)
status=1/FAILURE
```

The exit code confirmed that Apache had failed. To identify the specific error before attempting a restart, I ran Apache’s configuration test.

![systemd reporting a failed httpd service with exit status 1](screenshots/incident-001/02-httpd-service-failed.png)

### 2. Isolate the configuration error

```bash
apachectl configtest
```

```text
AH00526: Syntax error on line 356 of /etc/httpd/conf/httpd.conf:
Port must be specified
```

![Apache configuration test identifying a port error on line 356](screenshots/incident-001/03-apache-configtest-error.png)

### 3. Inspect the affected directive

I displayed the surrounding lines with their original line numbers to match the error to the exact directive.

```bash
nl -ba /etc/httpd/conf/httpd.conf | sed -n '350,360p'
```

![Line 356 of httpd.conf showing Listen INVALID_PORT](screenshots/incident-001/04-root-cause-invalid-port.png)

## Root cause

Line 356 contained `Listen INVALID_PORT`. Apache expected a numeric TCP port in this directive. It rejected the configuration during startup and exited before it could accept HTTP connections.

## Resolution

I edited `/etc/httpd/conf/httpd.conf` to restore the lab web server’s intended listening port.

```diff
-Listen INVALID_PORT
+Listen 80
```

I ran the configuration test again.

```bash
apachectl configtest
```

```text
Syntax OK
```

Once the configuration passed validation, I restarted Apache.

```bash
systemctl restart httpd
```

## Recovery verification

### Service state

```bash
systemctl status httpd --no-pager
```

```text
Active: active (running)
```

### HTTP response

I sent a HEAD request from `server01` to verify that Apache could respond to an HTTP request on port 80.

```bash
curl -I http://localhost
```

```text
HTTP/1.1 200 OK
```

![Local HTTP request returning HTTP/1.1 200 OK after the restart](screenshots/incident-001/07-http-200-ok-verification.png)

This check confirmed local availability. A request from another host would be needed to confirm remote access.

### Monitoring and closure

Zabbix detected the recovery and cleared the original alert. The incident was closed in Zammad.

![Recovery notification confirming that the HTTPD problem was resolved](screenshots/incident-001/08-monitoring-problem-resolved.png)

## Recommended preventive measures

- **Validate changes before deployment.** Require a successful `apachectl configtest` before any automated reload or restart. Stop the deployment if validation fails.
- **Make rollback straightforward.** Keep a known-good configuration in version control and review changes to `Listen` directives before applying them.
- **Monitor the client experience.** Add a Zabbix HTTP check from a separate lab host to verify that the web server returns the expected response over the network.

## Lessons learned

The process count showed when Apache went down. The configuration test explained why and identified the exact line to fix. During recovery, checking both systemd and HTTP established that the process was running and could serve a local request.
