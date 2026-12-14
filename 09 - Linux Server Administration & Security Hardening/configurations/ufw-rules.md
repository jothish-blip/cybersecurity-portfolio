# UFW Firewall Rules — Updated Lab 04

**Target Host:** `Ubuntu` (`10.10.10.10/24`)

---

## 1. Applied Rules

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.10.10.0/24 to any port 22 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 80 proto tcp
sudo ufw enable
```

---

## 2. Active Status (`sudo ufw status verbose`)

| Policy / Rule | Action | Scope | Purpose |
|---|---|---|---|
| Default Incoming | `deny` | Any | Block all unapproved inbound traffic |
| Default Outgoing | `allow` | Any | Permit outbound updates and DNS/HTTP |
| Default Routed | `disabled` | Any | Host is not acting as a router |
| `22/tcp` | `ALLOW IN` | `10.10.10.0/24` | Permit SSH only from the VirtualBox `labnet` subnet |
| `80/tcp` | `ALLOW IN` | `10.10.10.0/24` | Permit HTTP (`nginx`) only from the VirtualBox `labnet` subnet |
