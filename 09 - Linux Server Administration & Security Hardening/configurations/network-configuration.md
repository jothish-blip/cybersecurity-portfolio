# Network Configuration — Updated Lab 03 Topology

This document records the network configuration for **Project 09 — Linux Server Administration & Security Hardening** and **Project 10 — Linux Host-Based SOC Investigation**.

---

## 1. VirtualBox NAT Network (`labnet`)

| Parameter | Configuration |
|---|---|
| Network Name | `labnet` (`natnetwork`) |
| Subnet | `10.10.10.0/24` |
| Gateway | `10.10.10.1` |
| DHCP Range | `10.10.10.3` – `10.10.10.254` |

---

## 2. Ubuntu Target Server (`Ubuntu`)

| Parameter | Value |
|---|---|
| VirtualBox NIC 1 | `natnetwork` (`labnet`, `82540EM`) |
| Guest Interface | `enp0s8` (`UP`) |
| IPv4 Assignment | Static (`nmcli` profile `netplan-enp0s8`) |
| IPv4 Address | `10.10.10.10/24` |
| Default Gateway | `10.10.10.1` |
| DNS Servers | `8.8.8.8`, `1.1.1.1` |
| IPv6 | Disabled (`ipv6.method ignore`) |

---

## 3. Kali Linux Client (`Kali`)

| Parameter | Value |
|---|---|
| VirtualBox NIC 1 | `natnetwork` (`labnet`, `82540EM`) |
| Guest Interface | `eth0` (`UP`) |
| IPv4 Assignment | DHCP (`labnet`) |
| IPv4 Address | `10.10.10.4/24` |
