# Investigation Timeline

## 1. Windows Security Log Analysis

**Evidence source:** `Practice-Security.evtx`  
**Date:** May 17, 2025

| Time | Event ID | Observation |
|---|---:|---|
| 10:53:41 PM | 4624 | Successful Administrator logon observed with Logon Type 10 |
| 10:54:59 PM | 4732 | Administrator added a member to the local Users group |
| 10:55:12 PM | 4732 | Administrator added a member to Remote Desktop Users |
| 10:55:24 PM | 4732 | Administrator added a member to Backup Operators |

**Additional evidence:**
- Source IP: `10.10.53.248`
- Target account: `Administrator`
- Target Logon ID: `0x183c36d`
- Subject account performing group modifications: `Administrator`
- The group modification events share the same Subject Logon ID.

**Finding:** The evidence shows a successful remote interactive Administrator logon followed by changes to local security group membership.

## 2. Sysmon Investigation

**Evidence source:** `Practice-Sysmon.evtx`  
**Date:** May 18, 2025

| Time | Event ID | Observation |
|---|---:|---|
| 4:07:38 PM | 15 | Chrome created a Zone.Identifier stream for `ckjg.exe` |
| 4:07:38 PM | 15 | Download origin recorded in the Zone.Identifier metadata |
| 4:08:43 PM | 1 / 13 | Process creation and registry activity observed |
| 4:08:46 PM | 11 | File creation event observed in Sarah Miller's Downloads directory |
| 4:08:51 PM | 22 | DNS query for `fysheflash.click` |
| 4:09:01 PM | 3 | Network connection initiated by `ckjg.exe` |

### Download Evidence

- Browser: Google Chrome
- Downloaded executable: `ckjg.exe`
- Download URL: `http://gettsverify.com/bgj3/ckjg.exe`
- User: `THM-PC\sarah.miller`

### Network Evidence

- DNS query: `fysheflash.click`
- Destination IP: `193.46.217.4`
- Destination port: `7777`
- Process: `ckjg.exe`
- Protocol: TCP

**Finding:** Sysmon records show a suspicious executable download, DNS activity and an outbound network connection initiated by the executable.

## 3. PowerShell Forensics

**Evidence source:** PowerShell PSReadLine history

- User account investigated: `thm.bob`
- History file: `ConsoleHost_history.txt`
- Commands included local user enumeration, SMB share enumeration and network configuration collection.
- A flag was found in the history:

`THM{it_was_me!}`

**Finding:** PowerShell command history provided evidence of executed commands and exposed a flag stored in a local user's history.

## 4. Investigation Summary

The investigation covered:

- Remote interactive logon analysis.
- Local security group membership changes.
- Suspicious executable download identification.
- DNS and outbound network activity analysis.
- PowerShell history examination.

**Note:** The Security and Sysmon datasets have different dates and are documented as separate evidence sets. The available screenshots support the observations above, but do not establish that both datasets represent one continuous incident.

---

*Investigation documented from captured Event Viewer and PowerShell history screenshots. Original VM log files were not retained.*