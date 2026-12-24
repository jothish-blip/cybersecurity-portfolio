# 09 — Linux Server Administration & Security Hardening

Hands-on Linux system administration, security hardening, monitoring, and automation project built on an **Ubuntu 26.04.1 LTS** target server (`10.10.10.10`) and a **Kali Linux** remote SSH client (`10.10.10.4`) inside **Oracle VirtualBox** (`labnet` NAT Network `10.10.10.0/24`).

**Live Portfolio Website:** [https://www.webjothishanalyst.site/](https://www.webjothishanalyst.site/)

---

## Project Structure

| Directory | Purpose |
|---|---|
| [`labs/`](./labs/) | Step-by-step lab documentation and verification results |
| [`architecture/`](./architecture/) | Environment topology, VM specifications, and network diagrams |
| [`configurations/`](./configurations/) | Documented system, network, SSH, firewall, user, and cron configurations |
| [`evidence/`](./evidence/) | Screenshots verifying live execution (`evidence/lab-00/` – `evidence/lab-06/`) |
| [`reports/`](./reports/) | Consolidated technical inventories, audits, and hardening reports |
| [`scripts/`](./scripts/) | Reusable administrative, log-analysis, and backup Bash scripts |

---

## Labs

| Lab | Title | Status | Document |
|---|---|---|---|
| **Lab 00** | Environment Preparation | Completed | [Lab 00 — environment-setup.md](./labs/Lab%2000%20%E2%80%94%20environment-setup.md) |
| **Lab 01** | System Administration & Package Management | Completed | [Lab 01 — System Administration and Package Management.md](./labs/Lab%2001%20%E2%80%94%20System%20Administration%20and%20Package%20Management.md) |
| **Lab 02** | User, Group & Access Administration | Completed | [Lab 02 — User, Group & Access Administration.md](./labs/Lab%2002%20%E2%80%94%20User%2C%20Group%20%26%20Access%20Administration.md) |
| **Lab 03** | SSH Security & Firewall Configuration | Completed | [Lab 03 — SSH Security & Firewall Configuration.md](./labs/Lab%2003%20%E2%80%94%20SSH%20Security%20%26%20Firewall%20Configuration.md) |
| **Lab 04** | Services & Network Administration | Completed | [Lab 04 — Services & Network Administration.md](./labs/Lab%2004%20%E2%80%94%20Services%20%26%20Network%20Administration.md) |
| **Lab 05** | Logging, Monitoring & Auditing | Completed | [Lab 05 — Logging, Monitoring & Auditing.md](./labs/Lab%2005%20%E2%80%94%20Logging%2C%20Monitoring%20%26%20Auditing.md) |
| **Lab 06** | Backup, Recovery & Automation | Completed | [Lab 06 — Backup, Recovery & Automation.md](./labs/Lab%2006%20%E2%80%94%20Backup%2C%20Recovery%20%26%20Automation.md) |

---

## Environment Summary

- **Host:** MacBook Air M5 (ARM64) + Oracle VirtualBox (`labnet` `10.10.10.0/24`)
- **Target Server:** `Ubuntu` — Ubuntu 26.04.1 LTS (`Resolute`), 4 vCPUs, 4096 MB allocated RAM (3.3 GiB guest-visible), 25 GB disk, `enp0s8` (`10.10.10.10/24`), UFW active, SSH key-only, `auditd` & `cron` enabled
- **Remote SSH Client:** `Kali` — Kali Linux (ARM64), 3 vCPUs, 3106 MB RAM, `eth0` (`10.10.10.4/24`)

See [`architecture/README.md`](./architecture/README.md) for the topology diagram and [`reports/`](./reports/) for consolidated audit, health, hardening, and backup reports.
