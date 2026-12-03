# Investigation Findings

## 1. Suspicious Remote Logon

**Evidence:** Windows Security Event ID 4624

- Account: `Administrator`
- Logon Type: `10` (RemoteInteractive)
- Source IP: `10.10.53.248`
- Logon ID: `0x183c36d`

**Finding:** A successful remote interactive logon to the Administrator account was identified.

## 2. Security Group Modifications

**Evidence:** Windows Security Event ID 4732

The Administrator account performed membership modifications involving:

- Users
- Remote Desktop Users
- Backup Operators

The events shared Subject Logon ID `0x183c36d`, linking them to the same logon session.

**Finding:** The session was associated with multiple local security group membership changes.

## 3. Suspicious File Download

**Evidence:** Sysmon Event IDs 11 and 15

- Browser: Google Chrome
- File: `ckjg.exe`
- User: `sarah.miller`
- Download URL: `http://gettsverify.com/bgj3/ckjg.exe`

**Finding:** File creation and Zone.Identifier metadata identified the downloaded executable and its recorded origin.

## 4. DNS and Network Activity

**Evidence:** Sysmon Event IDs 22 and 3

- DNS query: `fysheflash.click`
- Destination IP: `193.46.217.4`
- Destination port: `7777`
- Protocol: TCP
- Initiating process: `ckjg.exe`

**Finding:** The executable initiated an outbound network connection. The activity is suspicious and warrants further investigation.

## 5. PowerShell History Analysis

**Evidence:** PSReadLine `ConsoleHost_history.txt`

User: `thm.bob`

Observed commands included:
- `Get-LocalUser`
- `Get-SmbShare`
- `ipconfig /all`
- `Get-MpPreference`

Flag recovered:

`THM{it_was_me!}`

**Finding:** PowerShell history provided evidence of executed commands and a flag stored in the user's history.

## 6. Investigation Limitations

- Original `.evtx` files were not retained.
- Findings are based on captured screenshots.
- The persistence mechanism was not independently documented in the retained screenshots.
- The Security and Sysmon datasets have different dates and are treated as separate evidence sets.
- The complete attack chain and attribution cannot be established from the available evidence alone.

---

*All findings are documented from the available investigation artefacts. Unverified conclusions are intentionally excluded.*