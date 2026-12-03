# Final Investigation Report

## 1. Overview

This investigation focused on analysing Windows Security logs, Sysmon telemetry and PowerShell history to identify suspicious endpoint activity.

## 2. Investigation Areas

- Successful remote Administrator logon analysis.
- Local security group membership modifications.
- Suspicious executable download identification.
- Malware-related DNS and network activity.
- PowerShell command history examination.

## 3. Key Findings

| Area | Finding |
|---|---|
| Authentication | Administrator remote interactive logon identified |
| Account Activity | Membership changes involving three local groups |
| Malware | `ckjg.exe` identified as the suspicious downloaded executable |
| Download Origin | `gettsverify.com` URL recovered from download metadata |
| DNS | Query for `fysheflash.click` |
| Network | Outbound TCP connection to `193.46.217.4:7777` |
| PowerShell | Flag recovered from `thm.bob` history |

## 4. Conclusion

The investigation demonstrated how Windows Security events, Sysmon telemetry and PowerShell history can be used to identify suspicious activity and correlate endpoint evidence.

The captured evidence provided investigative leads involving remote logon activity, security group modifications, a suspicious executable download and outbound network communication.

## 5. Limitations

- Original `.evtx` files were not retained.
- The VM was terminated after the exercise.
- Findings rely on screenshots captured during the investigation.
- The Security and Sysmon datasets were analysed separately.
- The complete attack chain and persistence mechanism could not be independently established.

---

**Investigation Status:** Completed

**Focus:** Windows DFIR | Sysmon | Event Correlation | Malware Investigation