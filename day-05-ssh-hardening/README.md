# Day 05 — SSH Security & Hardening

In this lab, I set up a local SSH server and tested how key-based authentication and security restrictions work.

## 01. Environment Setup

```bash
mkdir -p ~/security-labs/day05-ssh-v2
cd ~/security-labs/day05-ssh-v2
chmod 700 .
pwd
stat -c '%A %a %n' .
ssh -V
/usr/sbin/sshd -V
systemctl is-active ssh
```

![Environment](evidence/Lab_day5.png)

## 02. SSH Key Generation

I generated an Ed25519 key pair and checked that both fingerprints matched.

```bash
ssh-keygen -t ed25519 -f ./lab_key -C "ssh-security-lab"
stat -c '%A %a %n' lab_key lab_key.pub
ssh-keygen -lf lab_key.pub
ssh-keygen -y -f lab_key | ssh-keygen -lf -
```

![Key Generation](evidence/Lab_day5_2.png)

## 03. Server Preparation

```bash
ssh-keygen -t ed25519 -f ./host_key -N "" -C "lab-server"
cp lab_key.pub authorized_keys
chmod 600 authorized_keys
stat -c '%A %a %n' host_key host_key.pub authorized_keys
ss -lnt 'sport = :2222'
```

![Server Setup](evidence/Lab_day5_3.png)

## 04. SSH Hardening

I created a separate configuration to avoid modifying the default SSH service.

```bash
cat > sshd_config <<EOF
Port 2222
ListenAddress 127.0.0.1
HostKey $PWD/host_key
AuthorizedKeysFile $PWD/authorized_keys
PidFile $PWD/sshd.pid
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
PermitRootLogin no
PermitEmptyPasswords no
AllowUsers $(whoami)
MaxAuthTries 3
LoginGraceTime 30
DisableForwarding yes
X11Forwarding no
StrictModes yes
LogLevel VERBOSE
EOF

/usr/sbin/sshd -t -f "$PWD/sshd_config"
cat sshd_config
/usr/sbin/sshd -f "$PWD/sshd_config" -E "$PWD/sshd.log"
ss -lntp 'sport = :2222'
cat sshd.log
```

![SSH Configuration](evidence/Lab_day5_4.png)

## 05. Testing Authentication

I successfully logged in using my private key.

```bash
awk '{print "[127.0.0.1]:2222", $1, $2}' host_key.pub > known_hosts

ssh -i ./lab_key -p 2222 \
-o IdentitiesOnly=yes \
-o UserKnownHostsFile="$PWD/known_hosts" \
-o StrictHostKeyChecking=yes \
"$(whoami)@127.0.0.1" 'whoami && id -u'
```

![Successful Login](evidence/Lab_day5_5.png)

I also checked the authentication logs and security settings.

```bash
grep "Accepted publickey" sshd.log

/usr/sbin/sshd -T -f "$PWD/sshd_config" |
grep -Ei '^(permitrootlogin|passwordauthentication|pubkeyauthentication|authenticationmethods|disableforwarding|maxauthtries) '
```

![Security Settings](evidence/Lab_day5_6.png)

## 06. Testing Denied Access

I disabled public key authentication on the client to check whether the server would reject the connection.

```bash
ssh -p 2222 \
-o PubkeyAuthentication=no \
-o PreferredAuthentications=password \
-o BatchMode=yes \
-o UserKnownHostsFile="$PWD/known_hosts" \
-o StrictHostKeyChecking=yes \
"$(whoami)@127.0.0.1"
```

Access was denied as expected.

![Access Denied](evidence/Lab_day5_7.png)

## 07. Firewall & Network Review

```bash
systemctl is-active nftables
sudo nft list ruleset | grep -E 'table |chain |hook |policy '
sudo ufw status verbose
apt list --upgradable 2>/dev/null | grep '^openssh'
systemctl is-enabled ssh
systemctl is-active ssh
ss -lnt
```

UFW was active, and the SSH lab server was listening only on localhost.

![Network Review](evidence/Lab_day5_8.png)

## 08. Cleanup

I verified the process ID before stopping the lab server.

```bash
cat sshd.pid
ps -p "$(cat sshd.pid)" -o pid,user,comm

kill -TERM "$(cat sshd.pid)"
sleep 1
ss -lntp 'sport = :2222'
systemctl is-active ssh
```

![Cleanup](evidence/Lab_day5_9.png)

## What I Learned

- How SSH public and private keys work together.
- How to disable password authentication and root login.
- How to verify SSH settings through logs.
- Why testing denied access is just as important as testing successful access.
