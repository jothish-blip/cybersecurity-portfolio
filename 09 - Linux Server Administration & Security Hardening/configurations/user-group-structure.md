# User, Group & Access Structure — Lab 02 Baseline

Documents the role-based users, groups, `sudo` delegation, and ACL structure configured on the `Ubuntu` server (without storing passwords or secrets).

---

## 1. Groups

| Group | GID | Purpose | Members |
|---|---:|---|---|
| `sudo` | `27` | Full administrative privilege | `vboxuser` |
| `adm` | `4` | Read-only system log access (`/var/log`) | `syslog`, `vboxuser`, `soc_analyst` |
| `secops` | `1001` | Security operations shared workspace (`/srv/secops`) | `soc_analyst` |
| `sysadmin` | `1002` | System & backup service ownership | `backup_svc` |
| `auditors` | `1003` | Read-only compliance auditing | `audit_ro` |

---

## 2. Accounts & Policies

| Account | Type | Shell | Password Policy / Status |
|---|---|---|---|
| `vboxuser` | Primary admin | `/bin/bash` | Active (`sudo` member) |
| `soc_analyst` | Operator | `/bin/bash` | `chage`: min `7`d, max `90`d, warn `14`d |
| `audit_ro` | Auditor | `/bin/bash` | Locked password (`!` in `/etc/shadow`) |
| `backup_svc` | System service | `/usr/sbin/nologin` | Locked system account (`uid=997`) |

---

## 3. Sudo & Filesystem ACL Policy

- **Sudoers Drop-in:** `/etc/sudoers.d/soc-analyst` (`0440`)
  - Grants `soc_analyst` `NOPASSWD: /usr/bin/systemctl status *, /usr/bin/journalctl -n *`.
  - Validated with `visudo -c`.
- **Shared Directory:** `/srv/secops` (`2770`, `root:secops`)
  - SGID enforces `secops` group ownership on created files.
- **POSIX ACL Exceptions:**
  - `user:audit_ro:rx` on `/srv/secops`
  - `user:audit_ro:r--` on `/srv/secops/policy.txt`
