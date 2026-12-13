---
title: "Incident Investigation: Password Guessing to Persistence (Lab Simulation)"
date: 2026-12-13T17:00:00-06:00
draft: false
summary: "I simulated an attack on a Windows 11 VM, investigated it in Wazuh, and wrote two rules to close the detection gaps."
tags: ["Wazuh", "Sysmon", "Incident Response", "Detection Engineering", "MITRE ATT&CK"]
---

> This is a simulation in my home lab. I ran both the "attack" and the investigation. No real system or user was involved.

## Summary

An account on a Windows 11 workstation was accessed after repeated password guessing. The activity that followed included discovery commands, a new local administrator account and a scheduled task for persistence.

**Severity: High.** The simulated attacker accessed an account, gained an administrator account and set up a way to return. I saw no evidence of data theft or spread to other machines.

## Lab setup

- Proxmox host running a Wazuh 4.14.9 server
- Windows 11 Pro VM (`windows-agent1`) with the Wazuh agent and Sysmon
- A Proxmox snapshot taken before the simulation

**Simulation shortcuts**

- I created the target account, `jsmith`, for this test.
- Failed and successful logons were network logons from the machine to itself.
- The later commands ran from my own administrator session, since `jsmith` had no admin rights.
- I raised the lockout threshold from 5 to 10 during the logon attack, then restored it.
- I ran some commands more than once, so the timeline uses the final run for account and persistence actions.

## Timeline (December 13, Central time)

| Time (PM) | Activity | MITRE ATT&CK |
|---|---|---|
| 3:18:07 to 3:18:57 | 9 failed logons for `jsmith` | T1110.001 Password Guessing |
| 3:21:54 | Successful logon as `jsmith` | T1078.003 Local Accounts |
| 3:48 to 3:51 | Discovery commands | T1033, T1087.001, T1069.001, T1082 |
| 3:51:17 | Account `svc_backup` created | T1136.001 Local Account |
| 3:51:35 | `svc_backup` added to Administrators | T1098.007 Additional Local or Domain Groups |
| 3:53:17 | Scheduled task `WindowsUpdateCheck` created | T1053.005 Scheduled Task |

The failures arrived about every 6 seconds, a regular pattern that points to a script rather than a person mistyping.

![Failed logons for jsmith, the level 10 alert and the level 3 success. The December 12 rows are earlier, unrelated activity](logons-before.png)

## What Wazuh detected

| Activity | Rule | Level | Assessment |
|---|---|---|---|
| Each failed logon | 60122 | 5 | Detected |
| 8th failed logon | 60204 | 10 | Detected |
| Successful logon after the failures | 60106 | 3 | **Gap:** not linked to the failures |
| Discovery commands | 92031, 92033, 92039; 100101 (mine) | 3 to 6 | Detected, low priority |
| Account created | 60109 | 8 | Detected |
| Added to Administrators | 60154; 100102 (mine) | 12 | Detected |
| Scheduled task created | 67027 | 3 | **Gap:** logged only as "A process was created" |

Rules 100101 and 100102 came from my earlier detection engineering project.

![Creation of the svc_backup account](account-created.png)

![Administrator group change caught at level 12](admin-added.png)

![Before: scheduled task commands logged only as level 3](task-before.png)

## Closing the gaps

```xml
<group name="windows,incident_project,">
  <rule id="100104" level="10">
    <if_sid>67027</if_sid>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)schtasks.*/create</field>
    <description>Scheduled task created: $(win.eventdata.commandLine)</description>
    <mitre><id>T1053.005</id></mitre>
  </rule>

  <rule id="100105" level="12" timeframe="600">
    <if_sid>60106</if_sid>
    <if_matched_sid>60204</if_matched_sid>
    <same_field>win.eventdata.targetUserName</same_field>
    <description>Successful logon after multiple failures: $(win.eventdata.targetUserName)</description>
    <mitre><id>T1110.001</id></mitre>
  </rule>
</group>
```

### What broke during testing

- **Duplicate rule ID.** My first ID was already in use, and Wazuh kept only the older rule. I renumbered the new rules.
- **A rule that loaded but never fired.** My first scheduled task pattern expected a space or quote right after `schtasks.exe`. The logged command line had an escaped quote (`\"`) there, so it did not match. I loosened the pattern and retested.

### Results after retesting

| Activity | Before | After |
|---|---|---|
| Successful logon after failures | Level 3 | **Level 12** (rule 100105) |
| Scheduled task creation | Level 3 | **Level 10** (rule 100104) |

![After: rule 100105 flags the successful logon](rule-100105.png)

![After: rule 100104 flags the scheduled task](rule-100104.png)

### Limits of these rules

- 100105 depends on rule 60204, so an attacker who guesses in fewer than 8 attempts, or slowly enough, would avoid it.
- 100104 only watches `schtasks /create`. A task created through PowerShell cmdlets or the Task Scheduler window would be missed.
- 100104 will also fire on legitimate task creation, so it needs tuning in a busy environment.

## An alert I ruled out

Rule 92910 (level 12) flagged `OneDrive.exe` accessing `Explorer.exe` at 3:49:58. The file path, call trace, user and Microsoft signature were consistent with normal OneDrive activity, so I classed it as unrelated to the incident.

![Details of the rule 92910 alert](onedrive-alert.png)

![Valid Microsoft signature on OneDrive.exe](onedrive-signature.png)

## Containment

1. **Isolate the machine first.** This cuts off the attacker. Disabling an account does not necessarily end a session that is already open. Isolation also helps protect evidence.
2. **Disable** `jsmith` and `svc_backup`.
3. **Disable** the scheduled task.

In the lab I disabled both accounts and the task, and confirmed the task showed as Disabled. I disabled rather than deleted them to keep the evidence. I did not disconnect the VM's network, so the isolation step was skipped. In a real incident it should come first.

![Accounts disabled and scheduled task showing Disabled](containment.png)

After containment, a real response would check other machines for the same activity, remove the attacker's account and task, reset passwords, and restore or rebuild the workstation.

## Recommendations

- Keep the lockout threshold at 5. It would have locked the account before the ninth guess.
- Alert on any new local administrator.
- Limit who has local administrator rights.
- Require multi-factor authentication for remote access.

## What I learned

A rule that loads without errors still has to be tested against the real event. Seeing an event is also different from rating it high enough for an analyst to act on it.
