# Day 03 — Linux Service Troubleshooting & Hardening

I simulated a systemd service failure, diagnosed the cause, and applied security controls.

## 01. Service Failure

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/lab-service.service <<'EOF'
[Unit]
Description=Linux Security Training Service

[Service]
Type=simple
ExecStart=/usr/bin/false
Restart=no
EOF

systemctl --user daemon-reload
systemctl --user start lab-service
systemctl --user status lab-service --no-pager
journalctl --user -u lab-service -n 20 --no-pager -o cat
```

**Root cause:** `/usr/bin/false` returned exit code 1.

![Failure](evidence/Lab_day3.png)

## 02. Recovery & Hardening

I updated the service configuration.

```ini
[Service]
Type=simple
ExecStart=/usr/bin/sleep infinity
Restart=on-failure
NoNewPrivileges=true
UMask=0077
```

```bash
systemctl --user daemon-reload
systemctl --user restart lab-service

systemctl --user show lab-service \
-p ActiveState -p SubState -p MainPID \
-p NoNewPrivileges -p UMask -p Restart
```

| Property | Before | After |
|---|---|---|
| State | Failed | Running |
| Restart | No | On failure |
| UMask | 0002 | 0077 |
| NoNewPrivileges | No | Yes |

![Recovery](evidence/Lab_day3_2.png)

## 03. Runtime Validation

```bash
PID=$(systemctl --user show lab-service -p MainPID --value)
ps -p "$PID" -o pid,user,comm
grep -E '^(Umask|NoNewPrivs):' "/proc/$PID/status"
```

Both security controls were confirmed at runtime.

![Validation](evidence/Lab_day3_3.png)

## 04. Cleanup

```bash
systemctl --user stop lab-service
rm -- ~/.config/systemd/user/lab-service.service
systemctl --user daemon-reload
systemctl --user show lab-service -p LoadState -p ActiveState
```

![Cleanup](evidence/Lab_day3_4.png)

## Takeaway

Service status, logs, and runtime checks helped verify both recovery and security enforcement.
