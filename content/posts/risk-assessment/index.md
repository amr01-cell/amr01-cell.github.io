---
title: "Home Lab Risk Assessment: NIST CSF 2.0 and SOC 2 Mapping"
date: 2026-12-15T00:30:00-06:00
draft: false
tags: ["GRC", "risk assessment", "NIST CSF 2.0", "SOC 2", "homelab", "Proxmox"]
summary: "Six risks scored, five fixed and proven with before-and-after evidence, each mapped to NIST CSF 2.0 and SOC 2."
---

## Summary

I assessed my home lab the way a small business would assess its systems: I listed what it holds, scored six risks, fixed five of them, and proved each fix with before-and-after evidence. The sixth risk, a shared network, is planned for a later phase.

- **Remote access:** the sign-in used to reach the lab from outside is protected by two-step verification.
- **Saved passwords:** I found 30 passwords stored in a desktop browser. They now live in a password manager, and the browser holds none.
- **A limited account:** a read-only account I created for remote troubleshooting turned out to allow more than intended. I found the gap, closed it and retested.
- **Backups:** none existed. All 13 virtual machines and containers now back up on a schedule to an external drive, and a restore test passed.
- **Storage:** the lab had promised its virtual machines more space than it physically had. After cleanup, usage fell from 55% to 46%.
- **Still open:** home devices share a network with the lab. I plan to separate them behind a firewall.

Each risk is mapped to two frameworks employers recognize: NIST Cybersecurity Framework 2.0 and the SOC 2 Trust Services Criteria. A home lab would never be audited against SOC 2, so I used it for practice and did not claim compliance.

## Scope, method and scoring

**Scope.** One Proxmox server that runs my security lab (a Wazuh monitoring server, Linux and Windows test machines, and a Tailscale remote-access machine), plus the devices and network around it: a Linux desktop, a Windows laptop, a phone and the home router.

**Method.**

1. List every asset and rate how critical it is (High or Medium).
2. For each risk, write a plain statement of what could go wrong, and note any control already in place.
3. Score it: likelihood (1 to 5) × impact (1 to 5), so scores run from 1 to 25.
4. Fix it, then re-score and record what remains.
5. Keep evidence from before and after each fix: a command result or a screenshot, with personal details and addresses removed.

**Limits of the scoring.** The scores are my own judgement, not measured data. I explain each one in the risk details so a reader can disagree with it.

## Asset inventory

Ten assets are in scope. Seven are rated High because losing or exposing them would take down the lab or give access to it.

| ID | Asset | What it does | Criticality |
| --- | --- | --- | --- |
| A1 | pve1 (Dell Precision T7810) | Proxmox host that runs the lab | High |
| A2 | wazuh-server VM | Collects logs and raises alerts | High |
| A3 | Linux agent VM | Monitored Linux endpoint | Medium |
| A4 | Windows agent VM | Monitored Windows endpoint with Sysmon | Medium |
| A5 | Linux desktop (OptiPlex 7060) | Home computer on Tailscale | High |
| A6 | Dell XPS 15 laptop | Reaches the lab from outside the house | High |
| A7 | Android phone | On Tailscale | Medium |
| A8 | Tailscale | Remote access to the lab | High |
| A9 | Home router | Connects the lab by Ethernet | High |
| A10 | Read-only account on pve1 | SSH access for troubleshooting | High |

## Results at a glance

Five of six risks are controlled. Three scores fell (R3, R5, R6), two held steady because a control already existed (R1, R4), and R2 stays open at 9.

| ID | Risk | Score before | Score after | Status |
| --- | --- | --- | --- | --- |
| R1 | Remote-access sign-in without two-step verification | 4 | 4 | Controlled |
| R2 | Lab shares a network with home devices | 9 | 9 | Open |
| R3 | Desktop browser holds saved logins | 8 | 4 | Controlled |
| R4 | Read-only account's key and permissions | 2 | 2 | Controlled |
| R5 | No backups of the lab server | 12 | 8 | Controlled |
| R6 | Storage promised exceeds storage owned | 8 | 4 | Controlled |

R1 and R4 show the same score before and after because a control already existed when I scored them. The work there was confirming it and, for R4, finding a gap behind it.

## Risk details

### R1: Remote-access sign-in (score 4, Controlled)

**Finding.** I reach the lab from outside the house through Tailscale, which signs in with a Google account. If that password were stolen, someone could reach the lab server.

**Fix.** None needed. I first treated this as something to fix, then checked and found that 2-Step Verification was already on for that Google account. I recorded it as an existing control.

### R2: Shared network (score 9, Open)

The lab and the home devices share one router, so a compromised phone or TV could reach the lab. This is planned work, described under Planned work below.

### R3: Saved logins on the desktop (score 8 to 4, Controlled)

**Finding.** The desktop browser held 30 saved passwords. Anyone who got into that desktop could use them. I also checked for stored SSH keys and found none. The desktop's system disk is not encrypted, which stays as the remaining risk.

**Fix.** I moved the passwords into a password manager, deleted the temporary export file and turned off the browser's offer to save passwords.

**Evidence.** Before: the browser's saved-password page showing 30 entries. After: the same page showing 0. Personal details are masked.

![Before: 30 saved passwords in the desktop browser, details masked](r3-before.png)

![After: 0 saved passwords](r3-after.png)

### R4: The read-only account (score 2, Controlled)

**Finding.** The account's key already worked from one address only, and its sessions were restricted. But when I checked what the account may run with elevated rights, one rule for a disk-health tool ended in a wildcard. That allowed extra options, such as switching off the drive's health monitoring. The account was not truly read-only.

**Fix.** I limited the rule to one exact disk and tested both directions.

**Evidence.** Before: the sudo check printed the change command back, meaning it was allowed. After: the same check was denied, and the normal read was still allowed.

![Before: the check printed the change command back, so it was allowed](sudo-before.png)

![After: the change command is denied (exit 1) and the normal read is allowed (exit 0)](sudo-after.png)

### R5: No backups (score 12 to 8, Controlled)

**Finding.** The server had no scheduled backups.

**Fix.** I wiped and formatted an external drive, mounted it by its unique ID and added it to Proxmox as backup storage. The storage goes offline if the drive is unplugged, so backups cannot silently fill the system disk. A scheduled job backs up every guest, and keeps the last 3 copies of each.

**Evidence.** Before: the backup page with no jobs. After: 13 backups on the drive. A test restore rebuilt a 16 GiB virtual machine as a separate copy and finished with no errors in about 3 minutes. I did not start the copy, so it could not clash with the original on the network.

![Before: the Proxmox backup page with no jobs](backup-before.png)

![After: backups of every guest on the external drive, and the backup job finished OK](backup-after.png)

**Remaining risk.** The drive sits next to the server, so a fire or theft could destroy both.

### R6: Storage promised exceeds storage owned (score 8 to 4, Controlled)

**Finding.** During the restore, Proxmox warned that the virtual disks added up to about 580 GiB on a 319.6 GB pool. This is normal for thin storage but dangerous if the machines fill up. I measured actual use: 55.07% of the data space and 2.59% of the index.

**Fix.** I removed unused test machines and containers. Their backups stay on the drive.

**Evidence.** The same command before and after: data use fell from 55.07% to 46.26% and index use from 2.59% to 2.34%.

**Remaining risk.** There is no automatic alert. I check usage monthly and act before 80%.

## Framework mapping

NIST CSF 2.0 describes the outcome an organization wants. SOC 2 lists what an auditor would check. Each risk maps to both.

| Risk | NIST CSF 2.0 | SOC 2 | Why it fits |
| --- | --- | --- | --- |
| R1 | PR.AA-03: users, services and hardware are authenticated | CC6.1, CC6.6 | Two-step verification proves who is signing in, on a path that comes from outside |
| R2 | PR.IR-01: networks are protected from unauthorized logical access | CC6.6 | It concerns the boundary around the lab |
| R3 | PR.AA-01: credentials are managed; PR.DS-01: stored data is protected | CC6.1 | Saved logins and an unencrypted disk |
| R4 | PR.AA-05: access permissions follow least privilege | CC6.1, CC6.3 | The account should hold only the access it needs, so a stolen key does limited harm |
| R5 | PR.DS-11: backups are created, protected and tested | A1.2, A1.3 | Recovery setup, then proof it works |
| R6 | PR.IR-04: enough resource capacity keeps systems available | A1.1 | Storage capacity is monitored before it runs out |

The SOC 2 codes in short: CC6.1 is logical access security, CC6.3 is access by role with least privilege, CC6.6 is protection from threats outside the system boundary, A1.1 is capacity, A1.2 is backup and recovery, and A1.3 is testing recovery plans.

**Two cautions.**

- The A1 criteria belong to SOC 2's Availability category. A real organization is assessed against them only if its report includes Availability.
- These are my draft mappings for practice. Check them against the official NIST CSF 2.0 and AICPA Trust Services Criteria text before relying on them. A home lab is not a service organization, so I say the lab is mapped to these criteria, never that it is SOC 2 compliant.

## Planned work: R2 network separation

R2 stays open at 9. I plan to complete it next. Nothing below has been done yet.

**Goal.** Put the lab behind its own firewall, so home devices cannot reach it except the few I choose to allow.

**Approach.** Place a small router with firewall rules between the home gateway and the lab, then:

1. Move the lab behind it, on its own address range.
2. Block the lab from reaching home devices.
3. Allow only my desktop and laptop to reach the server's management page and SSH.
4. Update the source-address limit on the read-only account's key, because the server will see my devices' addresses differently.

**Evidence plan.** Before the change, show that an ordinary home device can reach the server's management page. After, show that it is blocked, using an Nmap scan from the same device.

**Alternatives considered.** VLANs on a managed switch need a router that supports them, which most home internet gateways do not. A firewall running as a virtual machine on the lab server works, but the lab's network would then depend on the very machine it protects.

## Lessons and limits

**What I learned.**

- **Verify a control instead of trusting its label.** I called the account read-only. Checking what it could run showed otherwise.
- **Check before assuming a fix is needed.** R1 looked like work until I found the protection already on.
- **Capture the before state first.** Evidence is only convincing if it was taken before the change.
- **A backup is unproven until it is restored.** The test restore is what moved R5 from planned to controlled.

**Limits of this assessment.**

- One person scored everything, using judgement, with no outside review.
- The backup drive is in the same place as the server.
- The desktop's system disk is still unencrypted.
- R2 is not done, and the capacity risk has no automatic alert yet.
