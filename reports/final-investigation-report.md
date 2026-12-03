# Final Investigation Report

## 1. Overview

This report documents a Windows Host Digital Forensics and Incident Response (DFIR) lab investigation conducted using Windows Security event logs, Sysmon telemetry, and PowerShell command-history artefacts.

The objective was to examine endpoint activity, identify suspicious behaviour, correlate available evidence, and document investigative findings.

## 2. Lab Environment and Evidence Sources

This investigation was conducted using datasets from a controlled TryHackMe lab exercise.

Two separate Windows event log datasets were examined:

| Evidence source | Dataset date | Investigation focus |
|---|---|---|
| `Practice-Security.evtx` | May 17, 2025 | Authentication and security group modifications |
| `Practice-Sysmon.evtx` | May 18, 2025 | File activity, DNS queries and network connections |

PowerShell PSReadLine command history was also examined.

**Important:** These datasets represent separate dates and are not treated as a continuous incident timeline.

## 3. Investigation Areas

- Remote interactive Administrator logon analysis.
- Local security group membership modifications.
- Suspicious executable download identification.
- Download-origin metadata examination.
- DNS query and outbound network activity analysis.
- PowerShell command-history examination.
- Persistence investigation scope and limitations.

## 4. Key Findings

### 4.1 Authentication Activity

Windows Security Event ID 4624 recorded a successful remote interactive logon.

| Attribute | Observed value |
|---|---|
| Account | `Administrator` |
| Logon Type | `10` |
| Source IP | `10.10.53.248` |
| Target Logon ID | `0x183c36d` |

### 4.2 Security Group Modifications

Windows Security Event ID 4732 recorded membership modifications involving three local groups:

- `Users`
- `Remote Desktop Users`
- `Backup Operators`

The modifications were associated with the Administrator account and shared Logon ID `0x183c36d`, correlating them with the observed Administrator logon session.

### 4.3 Suspicious Executable Download

Sysmon evidence identified a suspicious executable downloaded through Google Chrome.

| Attribute | Observed value |
|---|---|
| Filename | `ckjg.exe` |
| Associated user | `sarah.miller` |
| Browser | Google Chrome |
| Download URL | `http://gettsverify.com/bgj3/ckjg.exe` |

Sysmon Event ID 15 provided Zone.Identifier download-origin evidence.

The available evidence supports identifying the executable as suspicious, but does not independently establish its malware classification.

### 4.4 DNS Activity

Sysmon Event ID 22 recorded a DNS query for:

`fysheflash.click`

### 4.5 Outbound Network Activity

Sysmon Event ID 3 recorded an outbound TCP connection associated with `ckjg.exe`.

| Attribute | Observed value |
|---|---|
| Destination IP | `193.46.217.4` |
| Destination Port | `7777` |
| Protocol | TCP |
| Associated process | `ckjg.exe` |

The DNS query and outbound connection are documented as separate observations. Their direct relationship has not been independently established.

### 4.6 PowerShell History

PowerShell PSReadLine history associated with `thm.bob` contained commands involving:

- Local user enumeration.
- SMB share enumeration.
- Network configuration collection.
- Creation of a file containing a lab flag.

The recovered lab flag was:

`THM{it_was_me!}`

This is a lab artefact, not a malware or network indicator.

## 5. Persistence Analysis

Persistence was considered as part of the investigation.

However, the retained evidence does not establish a specific persistence mechanism. No registry persistence entry, scheduled task, service modification, or startup mechanism is presented as a confirmed finding.

**Assessment: Persistence remains unconfirmed.**

## 6. Conclusion

The investigation demonstrated the practical use of Windows Security events, Sysmon telemetry, and PowerShell history artefacts in endpoint forensic analysis.

The available evidence identified:

- A successful remote interactive Administrator logon.
- Security group membership modifications associated with the same logon session.
- A suspicious executable download and its recorded origin.
- A DNS query and outbound TCP connection associated with the suspicious executable.
- PowerShell command-history activity and a recovered lab flag.

These findings provide investigative leads, but the complete attack chain, malware classification, and persistence mechanism could not be independently established.

## 7. Limitations

- Original `.evtx` files were not retained in the repository.
- The analysis relies on screenshots captured during the exercise.
- The VM was terminated after the exercise.
- The Security and Sysmon datasets represent separate dates and were analysed independently.
- The complete attack chain could not be independently reconstructed.
- No persistence mechanism was confirmed.
- Original evidence hashes and a complete acquisition manifest are unavailable.

## 8. Investigation Status

**Status:** Lab investigation completed.

The available findings and limitations have been documented. Conclusions are restricted to the evidence retained from the exercise.

---

**Environment:** TryHackMe lab  
**Investigation type:** Windows Host DFIR  
**Documentation:** Security Event Analysis, Malware Analysis, Network Analysis, Persistence Analysis and PowerShell Forensics