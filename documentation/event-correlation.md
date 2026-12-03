# Event ID Analysis & Correlation

## 1. Windows Security Events

| Event ID | Description | Investigation Use |
|---|---|---|
| 4624 | Successful logon | Identified the Administrator's remote interactive logon |
| 4732 | Member added to security-enabled local group | Identified local security group modifications |

### Logon Correlation

The successful Administrator logon contained:

- Logon Type: `10`
- Target Logon ID: `0x183c36d`
- Source IP: `10.10.53.248`

The subsequent Event ID 4732 records contained the same Subject Logon ID.

**Correlation:** The shared Logon ID linked the group membership modifications to the same Administrator logon session.

## 2. Sysmon Events

| Event ID | Description | Investigation Use |
|---|---|---|
| 1 | Process Create | Process execution analysis |
| 3 | Network Connection | Outbound connection investigation |
| 11 | File Create | File creation analysis |
| 13 | Registry Value Set | Registry modification analysis |
| 15 | File Create Stream Hash | Download metadata and Zone.Identifier analysis |
| 22 | DNS Query | Domain lookup investigation |

## 3. Malware Activity Correlation

### Download Metadata

Event ID 15 recorded a Zone.Identifier stream associated with:

`C:\Users\sarah.miller\Downloads\ckjg.exe`

The metadata contained:

`http://gettsverify.com/bgj3/ckjg.exe`

### DNS Activity

Event ID 22 recorded:

- Query: `fysheflash.click`
- Process image: `C:\Users\sarah.miller\Downloads\ckjg.exe`

### Network Connection

Event ID 3 recorded:

- Process: `ckjg.exe`
- Destination IP: `193.46.217.4`
- Destination Port: `7777`
- Protocol: TCP

**Correlation:** The DNS and network events associated the executable with suspicious domain-resolution and outbound network activity.

## 4. Forensic Interpretation

Event correlation helped connect:

- A remote Administrator logon with subsequent security group modifications.
- A downloaded executable with its recorded download origin.
- The executable with DNS and outbound network activity.

These observations provide investigative leads, but do not independently establish the complete attack chain or prove that the two separate datasets represent one incident.

---

*Documented using captured Windows Security and Sysmon event evidence.*