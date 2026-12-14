# Server Health Report — Project 09

**Target Host:** `Ubuntu` (`10.10.10.10/24`, Kernel `7.0.0-48-generic`)  
**Report Date:** December 14, 2026

---

## 1. Automated Health Check Snapshot (`system-health-check.sh`)

| Metric | Observed State | Status |
|---|---|---|
| **Load Average** | `0.63, 0.69, 0.45` across 4 vCPUs | Healthy |
| **Memory** | `3.3 GiB` total, `2.1 GiB` used, `1.2 GiB` available, `0 B` swap | Healthy (monitor swapless headroom) |
| **Root Disk (`/dev/sda2`)** | `24G` total, `6.8G` used (`31%`), `16G` available | Healthy |
| **Failed Systemd Units** | `0 loaded units listed` | Healthy |
| **Core Services** | `ssh`, `nginx`, `ufw`, `rsyslog`, `cron`, `auditd` — all `active` | Healthy |
| **Listening TCP Ports** | `127.0.0.53:53`, `127.0.0.54:53`, `0.0.0.0:22`, `0.0.0.0:80`, `[::]:22`, `[::]:80` | Minimal / Expected |

---

## 2. Log & Error Triage Summary (`log-analysis.sh`)

- **SSH Events:** `3` accepted logins (`10.10.10.4`), `3` failed/preauth closures (expected Lab 03 policy testing).
- **Boot Errors (`journalctl -p err`):** Non-critical `vmwgfx` guestinfo warnings and a single `gkr-pam` GNOME daemon file notice.
- **Automation:** `system-health-check.sh` scheduled every 6 hours via `/etc/cron.d/secops-maintenance`.
