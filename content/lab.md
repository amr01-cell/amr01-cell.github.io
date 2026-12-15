+++
date = '2026-11-06T20:45:23-06:00'
draft = false
title = 'Lab'
hidemeta = true
+++

My home lab is where I practice the skills behind a SOC analyst role: building systems, monitoring them, breaking them on purpose, and writing up what I find. It is also where I practice GRC work, by assessing the lab's own risks.

## Hardware

| Machine | Role | Status |
|---|---|---|
| Dell Precision T7810 (Xeon E5-2620 v3, 32 GB RAM, 447 GB SATA SSD) | Proxmox VE host that runs the lab | Running |
| WD 2 TB external USB drive | Backup storage for every guest | Running |
| Dell OptiPlex 7060 SFF | Linux desktop in my home setup, on Tailscale | Running |
| Dell XPS 15 laptop | Reaches the lab from outside the house, on Tailscale | Running |
| Dell OptiPlex 3060 Micro | Small utility node (RAM and NVMe upgrade) | In progress |

## Platform

- **Hypervisor:** Proxmox VE 9.1 on the Precision T7810, managed over SSH and the web UI
- **Remote access:** Tailscale, with two-step verification on the sign-in account
- **Backups:** a scheduled job backs up every guest to the external drive and keeps the last 3 copies of each. I tested it by restoring a VM.
- **Templates:** an Ubuntu server template and a Windows 11 template for building new machines

## Security lab

A Wazuh SIEM environment where I practice detection and log analysis:

- A Wazuh server VM (Ubuntu)
- A Linux agent VM and a Windows 11 agent VM running Sysmon, which generate and forward logs
- Custom detection rules mapped to MITRE ATT&CK, built after finding gaps in the default alerts
- A simulated attack on the Windows VM, investigated in Wazuh from first alert to persistence

## Risk management

I scored six risks on the lab itself and fixed five: saved browser passwords, an account that was not truly read-only, missing backups and a storage pool that promised more space than it had. Each is mapped to NIST CSF 2.0 and SOC 2. The sixth risk, home devices sharing a network with the lab, is the next project.

## Planned

- Put the lab behind its own firewall so home devices cannot reach it
- Services I plan to add, each hardened and documented: Pi-hole, Vaultwarden, Gitea, Nextcloud, Jellyfin and a local LLM setup

## Architecture

```
Proxmox host (Dell Precision T7810)
 ├── wazuh-server    (Ubuntu)   <- collects and analyzes logs
 ├── linux-agent     (Linux)    -> sends logs
 ├── windows-agent   (Windows)  -> sends logs, with Sysmon
 ├── tailscale       (VM)       <- remote access
 └── templates       (Ubuntu, Windows 11)
```

I'll replace this with a proper diagram once the network separation is done.
