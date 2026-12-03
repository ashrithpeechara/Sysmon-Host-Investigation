<h1 align="center">SYSMON HOST INVESTIGSATION</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Focus-DFIR-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tool-Sysmon-4B6F44?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Analysis-Malware-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

A hands-on Windows host forensic investigation focused on analysing Sysmon event logs and identifying suspicious activities.

## Investigation Scope

- Windows Security and Sysmon event analysis
- Malware execution and persistence
- Command-and-Control (C2) communication
- DNS activity and network investigation
- PowerShell history analysis

## Tools & Artifacts

- Windows Event Viewer
- Sysmon Logs (`.evtx`)
- PowerShell History

## Objective

To investigate suspicious endpoint activity, correlate forensic events, and reconstruct attacker actions using Windows forensic artefacts.

## Lab Environment & Attribution

This investigation was conducted as part of a hands-on Windows Digital Forensics and Incident Response (DFIR) lab exercise on **TryHackMe**.

The exercise provided Windows Security and Sysmon event log datasets for forensic investigation. The analysis focused on:

- Windows authentication and logon activity
- Privileged group membership modifications
- Suspicious executable download activity
- DNS queries and outbound network connections
- PowerShell command history analysis
- Evidence documentation and event correlation

The investigation, evidence screenshots, technical observations, and documentation were organized into this repository as part of my practical learning and DFIR portfolio.

**Disclaimer:** This is a controlled lab investigation, not an investigation of a real-world organizational breach. Findings are limited to the evidence available in the provided datasets.

---

<p align="center">Windows DFIR | Event Analysis | Threat Investigation</p>