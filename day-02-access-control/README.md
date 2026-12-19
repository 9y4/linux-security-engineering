# Day 02 — Linux Access Control & Permissions

I configured a multi-user Linux environment to practice least privilege, manage permissions, and validate access restrictions.

**Environment:** Kali Linux · Users & Groups · POSIX ACLs

## 01. Users & Groups

I created two restricted accounts with different responsibilities.

```bash
sudo groupadd -r lab-developers
sudo groupadd -r lab-auditors

sudo useradd -r -M -g lab-developers -s /usr/sbin/nologin lab-dev
sudo useradd -r -M -g lab-auditors -s /usr/sbin/nologin lab-auditor

id lab-dev
id lab-auditor
getent passwd lab-dev lab-auditor
getent group lab-developers lab-auditors
```

![Users](evidence/Lab_day2.png)

## 02. Ownership & Permissions

```bash
LAB=$(sudo mktemp -d /tmp/day02-access-control.XXXXXX)

sudo mkdir "$LAB/app" "$LAB/reports"

echo "APP_ENV=development" | sudo tee "$LAB/app/app.conf"
echo "Security audit completed" | sudo tee "$LAB/reports/audit.txt"

sudo chown -R root:lab-developers "$LAB/app"
sudo chown -R root:lab-auditors "$LAB/reports"

sudo chmod 711 "$LAB"
sudo chmod 770 "$LAB/app"
sudo chmod 750 "$LAB/reports"
sudo chmod 660 "$LAB/app/app.conf"
sudo chmod 640 "$LAB/reports/audit.txt"

sudo stat -c '%A %a %U %G %n' "$LAB" "$LAB/app" "$LAB/reports" "$LAB/app/app.conf" "$LAB/reports/audit.txt"
```

![Permissions](evidence/Lab_day2_2.png)

## 03. Access Validation

I tested both authorized and unauthorized operations.

```bash
sudo -u lab-dev cat "$LAB/app/app.conf"
sudo -u lab-dev cat "$LAB/reports/audit.txt"

sudo -u lab-auditor cat "$LAB/reports/audit.txt"
sudo -u lab-auditor cat "$LAB/app/app.conf"

sudo -u lab-dev sh -c 'echo "DEBUG=false" >> "$1"' sh "$LAB/app/app.conf"

sudo -u lab-auditor sh -c 'echo "MODIFIED" >> "$1"' sh "$LAB/reports/audit.txt"

sudo cat "$LAB/app/app.conf"
sudo cat "$LAB/reports/audit.txt"
```

| Resource | Developer | Auditor |
|---|---|---|
| Application | Read & Write | Denied |
| Reports | Denied | Read Only |

**All six access tests passed.**

![Validation](evidence/Lab_day2_3.png)

## 04. Temporary Access (ACL)

I granted the auditor temporary read access without changing group membership.

```bash
sudo setfacl -m u:lab-auditor:--x "$LAB/app"
sudo setfacl -m u:lab-auditor:r-- "$LAB/app/app.conf"

sudo getfacl -p "$LAB/app" "$LAB/app/app.conf"

sudo -u lab-auditor cat "$LAB/app/app.conf"
sudo -u lab-auditor sh -c 'echo "TEST" >> "$1"' sh "$LAB/app/app.conf"
```

Reading succeeded while writing remained restricted.

![ACL](evidence/Lab_day2_4.png)

## 05. Access Revocation

```bash
sudo setfacl -x u:lab-auditor "$LAB/app/app.conf"
sudo setfacl -x u:lab-auditor "$LAB/app"

sudo getfacl -p "$LAB/app" "$LAB/app/app.conf"
sudo -u lab-auditor cat "$LAB/app/app.conf"
```

Access was successfully denied after revocation.

![Revocation](evidence/Lab_day2_5.png)

## 06. Default Permissions

```bash
sudo -u lab-dev sh -c '
umask 027
cd "$1/app" || exit 1
touch secure-file.txt
mkdir secure-directory
umask
stat -c "%A %a %n" secure-file.txt secure-directory
' sh "$LAB"
```

| Resource | Result |
|---|---|
| File | 640 |
| Directory | 750 |

![Umask](evidence/Lab_day2_6.png)

## 07. Cleanup

I removed the temporary resources and verified their removal.

```bash
ps -u lab-dev,lab-auditor

sudo rm -- "${LAB:?}/app/secure-file.txt" "$LAB/app/app.conf" "$LAB/reports/audit.txt"

sudo rmdir "$LAB/app/secure-directory"
sudo rmdir "$LAB/app" "$LAB/reports"
sudo rmdir "$LAB"

sudo userdel lab-dev
sudo userdel lab-auditor

getent group lab-developers && sudo groupdel lab-developers
getent group lab-auditors && sudo groupdel lab-auditors
```

![Cleanup](evidence/Lab_day2_7.png)

## What I Learned

- Implementing least privilege through Linux permissions.
- Granting and revoking temporary access using ACLs.
- Controlling default permissions with umask.
- Validating security controls through actual access attempts.

## Security Takeaway

Access restrictions should always be tested from the user's perspective, including after privileges are revoked.
