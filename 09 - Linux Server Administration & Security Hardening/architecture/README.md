# Lab Environment Architecture

This document describes the virtualization and network architecture for **Project 09 — Linux Server Administration & Security Hardening** and **Project 10 — Linux Host-Based SOC Investigation**.

---

## 1. High-Level Architecture Diagram

```mermaid
flowchart TB
    Host["MacBook Air M5 (Apple Silicon / ARM64)"]
    VBox["Oracle VirtualBox Hypervisor"]

    subgraph LabNet["VirtualBox NAT Network: labnet (10.10.10.0/24, GW 10.10.10.1)"]
        Ubuntu["Ubuntu 26.04.1 LTS (Target Server)\nHostname: Ubuntu | User: vboxuser\n4 vCPUs | 4096 MB allocated (3.3 GiB guest RAM) | 25 GB Disk\nenp0s8: 10.10.10.10/24 (Static) | UFW Active | SSH Key-Only"]
        Kali["Kali Linux (Remote SSH & SOC Test Client)\nARM64 | User: jothish\n3 vCPUs | 3106 MB RAM\neth0: 10.10.10.4/24 (DHCP)"]
    end

    Internet["External Internet / Ubuntu APT Repos"]

    Host --> VBox
    VBox --> LabNet
    Kali -->|"SSH Ed25519 (TCP/22) & Controlled Events"| Ubuntu
    Ubuntu -->|"GW: 10.10.10.1"| Internet
    Kali -->|"GW: 10.10.10.1"| Internet
```

---

## 2. ASCII Network & System Topology

```text
                      MacBook Air M5 (ARM64)
                                |
                        Oracle VirtualBox
                                |
                  VirtualBox NAT Network: labnet
                   10.10.10.0/24 (GW 10.10.10.1)
                                |
             +------------------+------------------+
             |                                     |
   Ubuntu Virtual Machine                 Kali Linux Virtual Machine
      (Target Server)                       (Remote Client / SOC)
   enp0s8: 10.10.10.10/24                   eth0: 10.10.10.4/24
   4 vCPUs | 3.3 GiB RAM                    3 vCPUs | 3106 MB RAM
   UFW Active | OpenSSH                     Ed25519 SSH Key Auth
```

---

## 3. Component Inventory

| Layer | Component | Specifications / Role |
|---|---|---|
| **Host** | MacBook Air M5 | Apple Silicon (ARM64) host running Oracle VirtualBox |
| **Virtual Network** | `labnet` (`natnetwork`) | Shared `10.10.10.0/24` subnet enabling direct Kali ↔ Ubuntu communication and outbound internet access |
| **Target Server** | `Ubuntu` | Ubuntu 26.04.1 LTS (`Resolute`), Kernel `7.0.0-48-generic`, ARM64, 4 vCPUs, 4096 MB allocated RAM (3.3 GiB visible to guest OS), 25 GB disk, `enp0s8` (`10.10.10.10/24`) |
| **Remote Client** | `Kali` | Kali Linux (ARM64), 3 vCPUs, 3106 MB RAM, `eth0` (`10.10.10.4/24`); remote SSH administration & controlled SOC event generation |
