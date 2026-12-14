# Backup & Recovery Report — Project 09

**Target Host:** `Ubuntu` (`10.10.10.10/24`)  
**Report Date:** December 14, 2026

---

## 1. Backup Architecture

- **Script:** `/usr/local/bin/backup-configs.sh` ([backup-configs.sh](../scripts/backup-configs.sh))
- **Destination:** `/var/backups/secops/` (`0750`, `root:sysadmin`)
- **Schedule:** Daily at `02:00 UTC` via `/etc/cron.d/secops-maintenance` ([cron-backup-job](../configurations/cron-backup-job))
- **Included Scope:** `/etc/ssh/sshd_config.d`, `/etc/ufw`, `/etc/sudoers.d`, `/etc/netplan`, `/etc/audit/rules.d`, `/srv/secops`

---

## 2. Verification Results

| Check | Outcome | Details |
|---|---|---|
| **Archive Creation** | PASS | `secops-configs-20261214-084904.tar.gz` (`5.9K`, `0640 root:sysadmin`) |
| **SHA-256 Digest** | PASS | `0a42a6ac7fcfe4f453a3d32ec55e974e6c98656f913d208e7503d0bc112a62fa` (`OK`) |
| **Restore & Diff Test** | PASS | Extracted to `/tmp/restore-test`; `diff -u` against live `99-hardening.conf` returned zero differences |
