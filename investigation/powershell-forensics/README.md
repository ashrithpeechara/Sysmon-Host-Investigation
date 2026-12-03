# PowerShell Forensics

## Overview

This section documents the examination of PowerShell command history during the Windows endpoint investigation.

PowerShell history can provide useful investigative context by preserving commands entered by a user, including system-enumeration activity and commands that may have created or modified files.

## Evidence Source

- **Log file:** `Practice-Sysmon.evtx`
- **Dataset date:** May 18, 2025
- **Artefact:** PowerShell PSReadLine command history
- **Associated user:** `thm.bob`
- **History file:** `ConsoleHost_history.txt`

## Observed Commands

The recovered command history contained the following entries:

| Command | Observed purpose |
|---|---|
| `get-localuser > users.txt` | Redirects local user enumeration output to a file |
| `get-smbshare > shares.txt` | Redirects SMB share information to a file |
| `ipconfig /all > network.txt` | Redirects network configuration information to a file |
| `echo "THM{it_was_me!}" > flag.txt` | Writes a flag string to a file |

These commands are documented as observed history entries. Their presence does not independently establish malicious intent.

## Recovered Flag

The following flag was identified in the `thm.bob` PowerShell history:

`THM{it_was_me!}`

This is a lab-related artefact, not a malware indicator or network IOC.

## Supporting Evidence

![PowerShell history evidence](../../screenshots/05-powershell-history-flag.png)

## Analysis Notes

The command history provides evidence of local user enumeration, SMB share enumeration, network configuration collection, and creation of a file containing the recovered flag.

The history is associated with `thm.bob`. It should not be attributed to the Administrator account.

The available evidence does not establish the first command executed by the Administrator or the creation date of the Administrator account.

## Investigation Outcome

The PowerShell history artefact was examined, relevant commands were documented, and the lab flag was recovered.

---

**Evidence integrity:** Preserve the original command-history artefact where available. The screenshot in this repository is supporting visual evidence.