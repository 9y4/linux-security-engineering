# Day 01 — Linux Filesystem & File Integrity

I set up a small Linux workspace to organize configuration files, logs, backups, and audit reports. The goal was to practice file management and verify that a backup retained the original file's contents.

**Environment:** Kali Linux · Bash · SHA-256

## 01. Setting Up the Workspace

I separated files by purpose to keep the workspace organized and make troubleshooting easier.

```bash
mkdir -p ~/security-labs/day01-filesystem
cd ~/security-labs/day01-filesystem
mkdir -p configs logs backups reports
pwd
tree
```

![Directory Structure](evidence/Lab_day1.png)

## 02. Managing Files and Backups

I created a sample configuration file, generated a log entry, backed up the configuration, and renamed the audit report.

```bash
touch configs/app.conf logs/access.log reports/audit.txt

echo "ENVIRONMENT=development" > configs/app.conf
echo "INFO: Application started" > logs/access.log

cp configs/app.conf backups/app.conf.bak
mv reports/audit.txt reports/security-audit.txt
```

I then checked the directory structure and file contents.

```bash
clear
tree
cat configs/app.conf
cat logs/access.log
cat backups/app.conf.bak
```

![File Management](evidence/Lab_day1_2.png)

## 03. Verifying File Integrity

I compared the SHA-256 checksums of the original configuration and its backup.

```bash
clear
sha256sum configs/app.conf backups/app.conf.bak
```

![Integrity Verification](evidence/Lab_day1_3.png)

**Result:** Both files produced identical SHA-256 checksums, confirming that their contents matched at the time of verification.

## What I Learned

- How to organize and manage files using the Linux terminal.
- How to create and verify configuration backups.
- Why a checksum mismatch indicates a change but does not necessarily indicate a security breach.

## Security Takeaway

A successful copy operation alone does not verify integrity. Comparing checksums provides additional assurance, while storing backups separately protects against system-level failures.
