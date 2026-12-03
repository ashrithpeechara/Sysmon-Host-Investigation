# Evidence Repository

## Overview

This directory is intended to hold the original evidence and supporting artefacts collected or used during the Windows host investigation.

Evidence must be preserved with its integrity and provenance in mind. Analysis should be performed on working copies wherever possible.

## Investigation Evidence Sources

The investigation examined two Windows Event Log datasets:

| Evidence file | Dataset date | Investigation area |
|---|---|---|
| `Practice-Security.evtx` | May 17, 2025 | Authentication and security group changes |
| `Practice-Sysmon.evtx` | May 18, 2025 | File activity, DNS queries, network connections and related host activity |

These are separate datasets from different dates. They should not be treated as one continuous incident timeline without additional correlation evidence.

## Supporting Screenshots

Visual evidence is maintained separately in the repository's root `screenshots/` directory.

The screenshots support the documented observations in:

- `investigation/event-log-analysis/`
- `investigation/malware-analysis/`
- `investigation/network-analysis/`
- `investigation/powershell-forensics/`

## Evidence Preservation

When adding original evidence files:

1. Preserve the original files without modification.
2. Perform analysis using working copies.
3. Calculate SHA-256 hashes for acquired evidence.
4. Record acquisition details, timestamps and source information.
5. Maintain a hash manifest alongside the evidence.
6. Restrict access to sensitive evidence and avoid publishing confidential personal data.

## Current Repository Limitation

The repository currently contains supporting screenshots, but the original EVTX files are not included in the documented repository structure.

The original datasets should be retained in secure evidence storage. Do not treat the screenshots as complete forensic acquisitions.

## Evidence Integrity

Any future evidence added to this directory should include sufficient metadata to identify its source and verify its integrity.

No evidence should be described as acquired, copied, backed up or hash-verified unless those actions have actually been performed and recorded.