---
title: "Building a Wazuh SIEM Lab on Proxmox: Setup, Detections and Triage"
date: 2026-12-06
draft: false
tags: ["wazuh", "siem", "soc", "proxmox", "homelab", "grc"]
summary: "I built a Wazuh lab on my home Proxmox server, generated real events on a Linux and a Windows agent, and wrote triage notes on what Wazuh caught, what it missed, and what it got wrong."
---

## Goal

Learn how a SIEM works by building one and attacking my own lab. I wanted to see how a raw log line becomes an alert, practice reading alerts the way a SOC analyst does, and find where the default configuration falls short.

## Architecture

| Machine | OS | Role |
|---|---|---|
| wazuh-server | Ubuntu 24.04 VM | Manager, indexer and dashboard (all-in-one install) |
| linux-agent1 | Ubuntu 26.04 VM, cloned from a template | Linux endpoint |
| windows-agent1 | Windows 11 Pro VM, cloned from a sealed template | Windows endpoint |

All three run as VMs on a single Proxmox VE 9.1 host (pve1: Dell Precision T7810, Xeon E5-2620 v3, 12 threads, 32 GB RAM) on my home network. Agents send events to the manager, which decodes them, matches rules, and stores alerts for the dashboard.

![Proxmox VE node pve1 with the lab VMs: wazuh-server, linux-agent1 and windows-agent1](/images/proxmox-vm-list.png)

*The lab on Proxmox VE: wazuh-server (102), linux-agent1 (110) and windows-agent1 (203), alongside the templates they were cloned from.*

## What I did

I worked through ten exercises on both agents. Each followed the same loop: do something, find the alert, record the fields.

1. **Authentication:** wrong and correct logons on Windows (Event IDs 4625 and 4624) and failed SSH logins between the two agents.
2. **Account changes:** created and deleted local users on both operating systems.
3. **Brute force:** ran 12 failed SSH logins from the server against the Linux agent.
4. **File integrity monitoring (FIM):** watched a test folder on each agent and added, edited and deleted a file.
5. **Detection gaps:** ran common reconnaissance commands and checked which ones raised an alert.
6. **Configuration and vulnerabilities:** reviewed CIS benchmark results and vulnerability findings.
7. **Triage:** wrote incident notes in a fixed six-line format.

## Findings

**The brute-force rule counts log lines, not attempts.** Rule 5712 is set to fire after 8 matches of rule 5710. I expected it after 8 failed logins, but it fired after only 4. Each failed attempt writes two sshd log lines that both match 5710, so the threshold was reached at half the attempts I expected. A second rule (5551, PAM) needed all 8 attempts. This matters when writing custom correlation rules: you have to know how many log lines one event produces.

![Rule 5710 alerts on linux-agent1 leading up to the level 10 brute-force alert (5712) and the PAM alert (5551)](/images/brute-force-alerts.png)

*Each failed login for a non-existent user raises a 5710 alert. Rule 5712 (level 10) fires at 15:51:56, and 5551 follows at 15:52:08.*

![Details of the 5712 alert, including the earlier matched sshd log lines in previous_output](/images/brute-force-5712-details.png)

*The 5712 alert's `previous_output` field lists the earlier sshd log lines that counted toward the threshold.*

**FIM alerts form a chain of evidence.** For one test file, the "added", "modified" and "deleted" alerts linked through matching hashes: the hash after the change equaled the hash in the deletion alert. The same inode appeared in all three. FIM did not record which user or process made the change, and that would need who-data via auditd.

![Three file integrity alerts for one test file: added (554), modified (550) and deleted (553)](/images/fim-alerts.png)

*One file, three alerts, in order.*

![Details of the modified-file alert showing the old and new md5, sha1 and sha256 hashes](/images/fim-550-details.png)

*The modified alert records the hashes before and after the change. The new md5 matches the hash in the deletion alert.*

**Reconnaissance commands are logged but not flagged.** On Windows, `whoami /all` and `net localgroup administrators` appeared as routine process-creation events (rule 67027, level 3, no MITRE tag). On Linux, `sudo` use was logged, while a plain `cat /etc/passwd` produced nothing. The gap is detection, not visibility, and the planned fix is Sysmon plus custom rules.

**Compliance results need context.** The Windows 11 CIS benchmark scored 26% (125 passed, 348 failed). After fixing five password and lockout settings, it scored 27% (132 passed, 341 failed). Seven checks flipped, not five, so some settings satisfy more than one control. The Linux agent produced no SCA results at all, because the only installed policy targets Ubuntu 22.04 and skips Ubuntu 26.04.

![CIS Windows 11 benchmark summary before the changes: 26% score, 125 passed, 348 failed](/images/sca-before-summary.png)

*Before: 26% (125 passed, 348 failed, 9 not applicable).*

![The first failed checks: password history, minimum password age, minimum password length, relax minimum password length limits and account lockout duration](/images/sca-before-failed-checks.png)

*The five checks I chose to fix, all failing before the change.*

![CIS Windows 11 benchmark summary after the changes: 27% score, 132 passed, 341 failed](/images/sca-after-summary.png)

*After: 27% (132 passed, 341 failed, 9 not applicable).*

![The same five checks now showing Passed](/images/sca-after-passed-checks.png)

*The same five checks after the change, all passing.*

![linux-agent1 log showing the Ubuntu 22.04 CIS policy skipped because of the version check](/images/sca-linux-policy-skipped.png)

*On the Linux agent, the only installed policy (Ubuntu 22.04) was skipped by its version check, so no SCA results exist for Ubuntu 26.04.*

**Vulnerability counts overstate risk.** The Linux agent showed 374 high-severity findings, but they came from only two installed kernel packages checked against the same CVE list. The top finding was an Android kernel CVE from 2017. On Windows, the one high finding concerned QEMU's 9p filesystem code, but it matched the QEMU guest agent package. Both look like false positives from matching on product names, and I still need to confirm that against the vendor advisories before calling either one resolved.

## What broke

- **Install failed on a full disk.** The default Ubuntu LVM layout allocated about half of the 16 GB disk to the root volume. Extending it with `lvextend -r -l +100%FREE` fixed it.
- **Sysprep failed on the Windows template.** BitLocker had auto-encrypted the drive. I disabled it, waited for decryption, and sysprep then completed.
- **The Proxmox host's network card hung under load.** When VMs booted, the host's `e1000e` NIC stopped responding. The kernel log pointed to the offload features, and disabling TSO, GSO and GRO fixed it. I made the change permanent with a `post-up ethtool` line in `/etc/network/interfaces`.
- **The server's IP changed and the agents disconnected.** The DHCP lease changed, so the agents kept sending to the old address. I updated the address in each agent's `ossec.conf`. The permanent fix is a DHCP reservation for the server.

## What I would do differently

- Give the server a fixed address from the start.
- Snapshot before each exercise, not only at the beginning.
- Add Sysmon before testing detections, since Windows process logging was too coarse to judge commands.
- Verify scanner findings against the vendor's own advisory before calling them real.

## Next steps

Write custom rules and test them with `wazuh-logtest`, starting with a rule that flags the reconnaissance commands from the detection-gap exercise. Then add Sysmon, run Atomic Red Team tests, and configure an active response.
