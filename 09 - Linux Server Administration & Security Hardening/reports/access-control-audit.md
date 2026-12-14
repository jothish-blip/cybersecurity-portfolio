# Access Control Audit Report — Lab 02

**Project:** Linux Server Administration & Security Hardening  
**Target Host:** `Ubuntu` (Ubuntu 26.04.1 LTS)  
**Audit Date:** December 14, 2026

---

## 1. Audit Findings Summary

| Control Area | Finding | Status |
|---|---|---|
| **UID `0` Accounts** | Only `root` holds UID `0` | PASS |
| **Interactive Shells** | Restricted to `root`, `vboxuser`, `soc_analyst`, `audit_ro`; service accounts use `nologin`/`false` | PASS |
| **Sudo Privilege Scope** | Only `vboxuser` holds full `sudo`; `soc_analyst` restricted to read-only `systemctl status` and `journalctl -n`; `audit_ro` has none | PASS |
| **Password Aging & Locks** | `soc_analyst` enforces 90-day max age; `backup_svc` and `audit_ro` are locked | PASS |
| **Shared Directory & ACLs** | `/srv/secops` (`2770`, `root:secops`) blocks unauthorized access; `audit_ro` has ACL read-only access to `policy.txt` and write denied | PASS |

---

## 2. Recommendations

- Continue provisioning functional roles with least-privilege `sudoers.d` rules rather than full `sudo` membership.
- Review `/etc/passwd` and `getent group sudo` after each lab or user change.
- Enforce SSH key-based authentication and disable root/password SSH logins in Lab 03.
