+++
date = '2026-11-06T20:45:34-06:00'
draft = false
title = 'Projects'
hidemeta = true
+++

Hands-on work from my home lab. Each project links to a full write-up with the goal, steps, what broke, and what I'd do differently.

## Home Lab Risk Assessment *(complete, one risk still planned)*

I scored six risks on my own lab, fixed five and proved each fix with before-and-after evidence, then mapped them to NIST CSF 2.0 and SOC 2. Findings include 30 saved browser passwords, a "read-only" account that was not, no backups, and a storage pool that promised more space than it had.

[Read the write-up](/posts/risk-assessment/)

**Skills:** risk assessment, NIST CSF 2.0, SOC 2 criteria, backup and recovery, least privilege

## Incident Investigation: Password Guessing to Persistence *(complete)*

I simulated an attack on a Windows 11 VM, investigated it in Wazuh, and wrote two rules to close the detection gaps.

[Read the write-up](/posts/incident-investigation/)

**Skills:** incident response, log analysis, Wazuh, Sysmon, MITRE ATT&CK

## Closing a Detection Gap with Sysmon and Custom Wazuh Rules *(complete)*

Default alerts buried attacker-style discovery commands in noise. I added Sysmon and wrote custom rules that name the user, the command and the risk.

[Read the write-up](/posts/detection-engineering/)

**Skills:** detection engineering, Sysmon, custom Wazuh rules, MITRE ATT&CK

## Wazuh SIEM Detection Lab *(complete)*

I built Wazuh on Proxmox, forwarded logs from Linux and Windows agents, generated real events, and wrote triage notes on what Wazuh caught, missed and got wrong.

[Read the write-up](/posts/wazuh-lab/)

**Skills:** SIEM, log analysis, triage, Proxmox

## Next: Lab Network Separation *(planned)*

Put the lab behind its own firewall so home devices cannot reach it, and prove the change with before-and-after scans. This is the last open risk from the assessment.
