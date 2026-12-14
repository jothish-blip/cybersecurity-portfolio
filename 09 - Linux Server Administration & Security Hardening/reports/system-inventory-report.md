# System Inventory Report — Lab 00 Baseline

**Project:** Linux Server Administration & Security Hardening  
**Scope:** Initial baseline inventory from Lab 00 (`Ubuntu` target server and `Kali` SSH client)

---

## 1. Target Server Inventory (`Ubuntu`)

| Category | Observed Details |
|---|---|
| **Hostname** | `Ubuntu` |
| **Primary User** | `vboxuser` |
| **Operating System** | Ubuntu 26.04.1 LTS (`Resolute`) |
| **Kernel** | `7.0.0-48-generic` |
| **Architecture** | `aarch64` / `arm64` |
| **CPU** | 4 vCPUs |
| **Memory** | 4096 MB allocated RAM; 3.3 GiB visible to guest OS (~299 MiB available at screenshot capture) |
| **Swap** | 0 B (not configured) |
| **Storage** | 25 GB virtual disk (`/dev/sda`: `/dev/sda1` 1 GB `/boot/efi`, `/dev/sda2` 23.9 GB `/`) |
| **Network** | `enp0s8` — `10.0.2.15/24`, gateway `10.0.2.2` (VirtualBox NAT) |
| **Packages** | `curl 8.18.0` installed; APT repositories reachable; 140 packages pending upgrade |

---

## 2. Remote Client Inventory (`Kali`)

| Category | VirtualBox Details |
|---|---|
| **VM Name** | `Kali` |
| **Role** | Remote SSH Client |
| **Architecture** | ARM64 |
| **CPU** | 3 vCPUs |
| **Memory** | 3106 MB allocated |
| **Network** | VirtualBox NAT (`nic1 = nat`) |

---

## 3. Baseline Status & Next Actions

- **Verified:** OS, kernel, CPU, memory, storage, network interface/routing, ICMP/HTTPS connectivity, and APT repository refresh (`sudo apt update`).
- **Pending:**
  - Lab 01: Upgrade the 140 pending packages (`sudo apt upgrade`) and perform detailed system/package inventory.
  - Lab 03: Configure VirtualBox inter-VM networking, OpenSSH server, key-based authentication, and firewall rules for Kali-to-Ubuntu SSH access.
