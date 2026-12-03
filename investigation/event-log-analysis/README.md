# Windows Security Event Log Analysis

![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square&logo=windows)
![DFIR](https://img.shields.io/badge/Focus-DFIR-red?style=flat-square)
![Event Viewer](https://img.shields.io/badge/Tool-Event%20Viewer-blue?style=flat-square)

## Overview

Investigation of Windows Security event logs to identify remote logon activity and suspicious local security group modifications.

## Evidence Source

- **Log File:** `Practice-Security.evtx`
- **Tool:** Windows Event Viewer

## Events Analysed

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4732 | Member added to a security-enabled local group |

## Key Findings

- Successful remote interactive logon to the `Administrator` account.
- Source IP: `10.10.53.248`
- Logon Type: `10` (RemoteInteractive)
- Target Logon ID: `0x183c36d`
- Group membership modifications involving:
  - Users
  - Remote Desktop Users
  - Backup Operators
- The group modification events shared the same Subject Logon ID.

## Evidence Screenshots

### 1. Administrator Remote Logon

**Source IP Identification**

![RDP Source IP](../../screenshots/01-rdp-source-ip.png)

**Administrator Login Event**

![Administrator Login](../../screenshots/02-rdp-administrator-login.png)

**Logon ID Identification**

![Logon ID](../../screenshots/03-rdp-logon-id.png)

### 2. Security Group Modifications

**Backup Operators**

![Backup Operators](../../screenshots/04-backup-operators-membership.png)

**Remote Desktop Users**

![Remote Desktop Users](../../screenshots/05-rdp-users-membership.png)

**Users Group**

![Users Group](../../screenshots/06-users-group-membership.png)

## Investigation Outcome

The analysis identified a successful remote Administrator logon followed by multiple local security group membership modifications. Correlation using the shared Logon ID connected these events to the same logon session.

---

*Windows Security Log Analysis | Digital Forensics and Incident Response*