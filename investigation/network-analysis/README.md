# Network Analysis

## Overview

This section documents network-related activity identified during the Windows endpoint investigation. Sysmon DNS query and network connection events were examined to identify suspicious domain resolution and outbound communication.

## Evidence Source

- **Log file:** `Practice-Sysmon.evtx`
- **Dataset date:** May 18, 2025
- **Associated executable:** `ckjg.exe`

## Key Findings

### 1. DNS Query Activity

Sysmon Event ID 22 recorded a DNS query for:

`fysheflash.click`

This domain was identified during the investigation and treated as a suspicious network indicator requiring further investigation.

![Malware DNS query](../../screenshots/02-malware-dns-query.png)

### 2. Outbound Network Connection

Sysmon Event ID 3 recorded an outbound TCP connection associated with `ckjg.exe`.

| Attribute | Observed value |
|---|---|
| Process | `ckjg.exe` |
| Destination IP | `193.46.217.4` |
| Destination Port | `7777` |
| Protocol | TCP |

![Outbound network connection](../../screenshots/04-c2-network-connection.png)

## Indicator Summary

| Indicator type | Value |
|---|---|
| DNS domain | `fysheflash.click` |
| Destination IP | `193.46.217.4` |
| Destination port | `7777` |
| Protocol | TCP |
| Associated process | `ckjg.exe` |

## Analysis Notes

The observed DNS query and outbound TCP connection are relevant to the investigation of the suspicious executable.

The available evidence records network activity associated with `ckjg.exe`. However, the DNS query and destination IP should be treated as separate observed indicators unless additional evidence establishes a direct relationship between them.

The destination and port are documented as observed connection details. Their presence alone does not establish the purpose of the communication.

## Investigation Outcome

The investigation identified a suspicious DNS query and an outbound TCP connection associated with the suspicious executable. These indicators have been documented for further correlation and threat investigation.

---

**Evidence integrity:** Screenshots are supporting visual evidence. Preserve the original EVTX dataset separately where available.