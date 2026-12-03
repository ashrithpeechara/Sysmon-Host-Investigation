# Investigation Methodology

## 1. Windows Security Log Analysis

**Source:** `Practice-Security.evtx`

1. Opened the Security event log in Windows Event Viewer.
2. Investigated Event ID 4624 to identify successful logons.
3. Examined Logon Type, source IP and Logon ID.
4. Investigated Event ID 4732 to identify local security group membership changes.
5. Correlated events using the shared Logon ID.

## 2. Sysmon Log Analysis

**Source:** `Practice-Sysmon.evtx`

1. Opened the Sysmon event log in Event Viewer.
2. Examined process and file activity.
3. Identified the browser and suspicious downloaded executable.
4. Inspected Event ID 15 for Zone.Identifier metadata and download origin.
5. Investigated Event ID 22 for DNS queries.
6. Examined Event ID 3 for outbound network connections.
7. Correlated process, DNS and network evidence.

## 3. PowerShell Forensics

1. Located PowerShell PSReadLine history files.
2. Examined `ConsoleHost_history.txt`.
3. Reviewed commands executed by local users.
4. Inspected other users' histories.
5. Identified the flag stored in `thm.bob`'s history.

## 4. Evidence Handling

- Used captured screenshots to document investigative observations.
- Recorded relevant Event IDs, timestamps, process paths and network indicators.
- Separated Security and Sysmon datasets.
- Distinguished observed evidence from investigative interpretation.

## 5. Limitations

The original VM was terminated after the exercise. Original event log files and complete forensic artefacts were not retained. This documentation is based on the screenshots captured during the investigation.

---

*Methodology documented from the practical investigation workflow.*