---
title: "Closing a Detection Gap with Sysmon and Custom Wazuh Rules"
date: 2026-12-12T21:00:00-06:00
draft: false
tags: ["wazuh", "sysmon", "detection-engineering", "mitre-attack", "windows"]
summary: "Default alerts buried attacker-style discovery commands in noise. I added Sysmon and wrote custom Wazuh rules that name the user, the command and the risk."
---

## Goal

In [my first Wazuh lab](/posts/wazuh-lab/), commands such as `whoami /all` and `net localgroup administrators` did not stand out. Attackers often run these soon after getting in, to learn who they are and who has admin rights. I wanted alerts that say so.

## Setup

- A Wazuh server and a Windows 11 agent, both running as Proxmox VMs
- Sysmon, using the built-in Windows feature
- The balanced configuration from [sysmon-modular](https://github.com/olafhartong/sysmon-modular)
- The Sysmon Operational channel added to the agent's `ossec.conf`

## The gap

The alert I captured before writing any rule came from Windows Security event logging (rule 67027): level 3, "A process was created", and it had fired 731 times.

![Wazuh alert for rule 67027, level 3, A process was created](/images/detect-before-67027.png)

*Before: a generic, low-level alert.*

Sysmon records much more about the same kind of activity, including the command line, the user and the parent process.

![Sysmon process creation event for whoami /all](/images/detect-sysmon-whoami.png)

*The Sysmon event: who ran it, what ran and what launched it.*

## Rules

```xml
<group name="windows,sysmon,local,">
  <rule id="100100" level="6">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName" type="pcre2">(?i)^whoami\.exe$</field>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)/all</field>
    <description>Discovery: $(win.eventdata.user) ran $(win.eventdata.commandLine)</description>
    <mitre>
      <id>T1033</id>
    </mitre>
  </rule>

  <rule id="100101" level="6">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName" type="pcre2">(?i)^net1?\.exe$</field>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)localgroup\s+administrators</field>
    <description>Discovery: $(win.eventdata.user) ran $(win.eventdata.commandLine)</description>
    <mitre>
      <id>T1069.001</id>
    </mitre>
  </rule>

  <rule id="100102" level="12">
    <if_sid>100101</if_sid>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)/add</field>
    <description>Privilege change: $(win.eventdata.user) ran $(win.eventdata.commandLine)</description>
    <mitre>
      <id>T1098</id>
    </mitre>
  </rule>
</group>
```

I matched on `OriginalFileName`, which comes from the program's own metadata, rather than on its path.

**Why these levels:** listing users or groups can be normal admin work, so it is level 6: worth a look. Granting admin rights changes what an account can do, so it is level 12.

## Results

![Custom rule 100100 alert at level 6 mapped to T1033](/images/detect-after-100100.png)

*After: the alert names the user, the command and the ATT&CK technique.*

One `net localgroup administrators` command produced two alerts, because `net.exe` launches `net1.exe`.

![Two alerts from rule 100101, one for net.exe and one for net1.exe](/images/detect-100101-net-net1.png)

*One command, two processes, two alerts.*

To test severity, I added a throwaway account to Administrators and then removed it from the group. The addition raised level 12. Listing and removal stayed at level 6.

![Alerts showing rule 100102 at level 12 among level 6 alerts](/images/detect-100102-severity.png)

*The privilege grant stands out from the rest.*

## What broke

- **Downloading the Sysmon config:** it is published as a release file, so a link to the repository itself returned 404.
- **Agent showed disconnected:** the log showed the service had stopped and never started again. Starting it fixed it.
- **First rule never fired:** I matched the text `OriginalFileName` instead of the value `whoami.exe`, then had a backslash typo.
- **Misleading label:** the Sysmon configuration tagged the `net localgroup` command as Remote System Discovery (T1018). I mapped it to Local Groups (T1069.001).

## Limits and next steps

- Removing someone from Administrators is still labeled "Discovery". It needs its own rule.
- The group rules only watch `net.exe` and `net1.exe`. PowerShell's `Add-LocalGroupMember` would get past them.
- The `whoami` rule only matches `/all`.
- Each `net` command creates two alerts, which inflates counts.
