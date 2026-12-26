# Hi, I'm Khaled Qahtan

Cybersecurity Student | Aspiring Junior SOC Analyst & Cloud Security Engineer

I focus on practical Blue Team operations, Windows/Linux log analysis, alert triage, and documenting hands-on home labs in a structured, OPSEC-safe way.

## About Me
- Second-year Cybersecurity student with a foundation in OOP programming and relational databases.
- Building and documenting a virtualized home SOC environment using Wazuh 5.0.0 (Ubuntu) to monitor Windows 11 Pro.
- Methodical learner focused on verifying telemetry end-to-end (OS logging -> agent configuration -> SIEM alert rules) rather than relying on assumptions.

## Technical Skills & Tools
- Blue Team & SOC: Wazuh 5.0.0, Windows Event Viewer & Audit Policies (4625, 4688, 4719), Alert Triage (TP / BTP / FP), Vulnerability Triage
- Systems & Networking: Windows 11, Linux (Ubuntu & Kali Linux), VMware Workstation, Wireshark, Nmap
- Programming & Databases: C++ (OOP), Python, MySQL, Oracle
- Hands-on Practice: TryHackMe, Hack The Box

## Featured Project
### [SOC-Level1-Lab](https://github.com/khaled-qahtan-soc/SOC-Level1-Lab)
A hands-on SOC monitoring lab built on VMware Workstation (Wazuh Manager 5.0.0 on Ubuntu monitoring a Windows 11 Pro endpoint). Documented investigations cover:
- **Logon Failure Monitoring (4625):** End-to-end verification of authentication auditing and live alert ingestion.
- **Audit Policy Persistence (4719):** Investigating policy resets triggered by gpupdate /force and enforcing permanent auditing via gpedit.msc.
- **Command-Line Visibility (4688):** Enabling Include command line and tracing event flow across Windows, ossec.conf, and Wazuh Findings.
- False Positive Triage: Verifying a noisy system-process-name alert (ConnectifyNetServices.exe) as a Confirmed False Positive using digital signature and hash checks.
- Vulnerability Prioritization: Distinguishing actionable Fixed in upgrades from no fixed version yet findings in Wazuh Vulnerability Detection.

## Current Focus
- Writing custom Wazuh Rules & Decoders (detecting suspicious 4688 commands and tuning noisy alerts)
- Mapping alerts and scenarios to MITRE ATT&CK
- Building complete Incident Investigation Timelines and practical FIM (file & registry) labs
