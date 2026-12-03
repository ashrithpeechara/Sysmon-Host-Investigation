# Persistence Analysis

## Overview

This section documents the persistence-analysis scope of the Windows endpoint investigation.

The objective was to identify evidence of mechanisms that could allow suspicious software to maintain execution or regain access after a system restart or user session change.

## Evidence Source

- **Log file:** `Practice-Sysmon.evtx`
- **Dataset date:** May 18, 2025
- **Related executable:** `ckjg.exe`

## Investigation Scope

The investigation considered the need to examine host activity for potential persistence indicators, including:

- Registry modifications
- Scheduled task creation or modification
- Startup folder activity
- Service installation or modification
- Other suspicious system configuration changes

These are investigation areas, not confirmed findings from the retained evidence.

## Findings

**Status: No persistence mechanism confirmed from the retained evidence.**

The screenshots currently preserved in this repository establish suspicious executable download activity and related network observations. They do not provide sufficient evidence to identify a specific persistence mechanism.

No persistence registry key, scheduled task, service, or startup entry is documented as a confirmed finding in this section.

## Further Evidence Required

To establish or rule out persistence, additional relevant evidence would be required, such as:

- Sysmon registry events with the affected key and value
- Scheduled task creation or modification records
- Windows service installation events
- Startup folder artefacts
- Relevant Windows event logs and registry artefacts

## Investigation Outcome

Persistence remains **unconfirmed** based on the evidence retained in this repository.

This finding should be updated only when additional artefacts support a specific persistence mechanism.

---

**Evidence integrity:** Do not interpret the absence of retained screenshots as proof that persistence was absent from the endpoint.