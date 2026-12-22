
# Day 06 — Linux Security Logs

Analyzed Linux authentication logs using journalctl and awk.

## Log Analysis

```bash
sudo journalctl -b --no-pager -o short-iso \
  -g 'pam_unix\(.*:auth\): authentication failure'
```

## Event Counting

```bash
awk -F'[()]' '{print $2}' | sort | uniq -c
```

## Results

- lightdm: 1 failure
- polkit: 2 failures
- sudo: 1 failure
- Total: 4 failures

Authentication failures were detected, but there was insufficient evidence of an attack.

## Evidence

![Authentication Logs](evidence/Lab_day6.png)

![Failed Authentication Report](evidence/Lab_day6_2.png)
