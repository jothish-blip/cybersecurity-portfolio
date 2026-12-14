# Security Hardening Report — Project 09

**Target Host:** `Ubuntu` (`10.10.10.10/24`, Ubuntu 26.04.1 LTS ARM64)  
**Assessment Date:** December 14, 2026

---

## 1. Hardening Controls Implemented

| Domain | Control Applied | Verification Evidence |
|---|---|---|
| **Identity & Access** | Role-based groups (`secops`, `sysadmin`, `auditors`), non-login `backup_svc`, `chage` 90-day policy on `soc_analyst` | [Lab 02](../labs/Lab%2002%20%E2%80%94%20User%2C%20Group%20%26%20Access%20Administration.md) |
| **Privilege Escalation** | Scoped `/etc/sudoers.d/soc-analyst` (`systemctl status`, `journalctl -n`); `audit_ro` denied `sudo` | `visudo -c`, `sudo -l -U` |
| **Filesystem Isolation** | `/srv/secops` (`2770`, `root:secops`) + read-only POSIX ACL for `audit_ro` | `getfacl`, write-denial test |
| **OpenSSH Hardening** | `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, `MaxAuthTries 3`, `AllowUsers vboxuser soc_analyst` | `sshd -T`, Kali `Permission denied (publickey)` |
| **Host Firewall (UFW)** | Default deny incoming; `22/tcp` & `80/tcp` restricted to `10.10.10.0/24` | `ufw status verbose`, Kali port `23` timeout |
| **Attack Surface Reduction** | Disabled `cups.service`, `cups.socket`, `cups-browsed.service`, `avahi-daemon.service`, `avahi-daemon.socket` | `ss -tulpn` (`5353/udp`, `631/tcp` closed) |
| **Kernel Auditing** | `auditd` rules watching `/etc/passwd`, `/etc/shadow`, `/etc/sudoers.d`, `/etc/ssh/sshd_config.d/99-hardening.conf` | `auditctl -l`, `ausearch -k sshd_watch` |

---

## 2. Residual Risks & Ongoing Watch Items

- **Pending Full APT Upgrade (Lab 01):** `140`+ desktop/library packages remain pending due to upstream mirror throughput (`~4.2 KB/s` observed on `in.archive.ubuntu.com`); `openssh-server`, `nginx`, and `auditd` installed cleanly (`352–380 kB/s`).
- **Kernel Oops (Lab 01):** Virtualized ARM64 kernel fault logged at `17:50:58` during Lab 01; no recurrence observed during Labs 02–06.
- **No Swap Configured:** Guest has `3.3 GiB` RAM and `0 B` swap; memory headroom (`~1.2 GiB` available) should continue to be monitored.
