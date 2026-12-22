# SOC Analyst Hands-On — LetsDefend: Live Alert Investigation

**Author:** Norbert Endoh · **Platform:** LetsDefend (interactive SOC environment) · **Date:** December 2026

Hands-on SOC / Endpoint Detection & Response (EDR) work, completed and documented to the same standard as my SOC and Vulnerability Management home labs. The full write-up is in `Norbert_Endoh_SOC_Hands-On_LetsDefend_Portfolio.pdf`.

## Objective
Build real, hands-on SOC alert-triage and EDR experience on an interactive SOC platform, documented end to end.

## Environment & Tools
- **Platform:** LetsDefend interactive SOC environment (Monitoring/SIEM, Log Management, Endpoint Security/EDR, Threat Intelligence Feed)
- **External tool:** VirusTotal (file-hash reputation & malware identification)
- **Frameworks:** MITRE ATT&CK, NIST incident-response lifecycle

## Summary of Work Completed
- Completed SOC Fundamentals (9 lessons) with a perfect assessment score
- Log Management investigation — traced an indicator (URL) to the source host
- Two EDR endpoint investigations — identified a compromised host by file hash, and detected living-off-the-land binary (LOLBin) abuse via command-line analysis
- Threat Intelligence lookup — identified the data source behind a malicious hash
- One full live alert investigated and closed as a confirmed true positive (SOC335 / CVE-2024-49138)

## Live Alert Investigation — SOC335 (CVE-2024-49138)
**Alert:** EventID 313, Medium severity, Privilege Escalation. **Host:** Victor (172.16.17.207). **Process:** `svohost.exe` from `C:\temp\service_installer\`, spawned by `powershell.exe`.

**Analyst workflow:**
1. Took ownership of the alert and moved it into the Investigation Channel.
2. Triaged the detail — identified `svohost.exe` masquerading as the legitimate `svchost.exe`, running from `C:\temp` (the real service runs only from System32) and spawned by PowerShell.
3. Confirmed the file on VirusTotal — 48/69 vendors flagged it as a weaponized CVE-2024-49138 (Windows CLFS) privilege-escalation exploit that elevates to SYSTEM.
4. Investigated the endpoint in EDR — confirmed the process executed on the host and spawned PowerShell.
5. Determined the verdict: true positive.
6. Contained the host to prevent lateral movement.
7. Closed the alert with a documented analyst note (verdict, evidence, containment, and remediation recommendations: remove the binary, patch CVE-2024-49138, reset affected credentials, monitor).

**MITRE ATT&CK:** T1068, T1059.001, T1055, T1548, T1036 (masquerading).

## Additional Investigations
- **EDR — host identification by hash:** searched a malicious file hash across all hosts and isolated it to host EricProd; confirmed on the host process list.
- **EDR — command-line analysis:** identified `mshta.exe` executing an `.hta` file (MITRE ATT&CK T1218.005, living-off-the-land).
- **Log Management:** traced a URL indicator to its source host via raw-log search.
- **Threat Intelligence:** confirmed a malicious hash against the AbuseCH (abuse.ch) feed.

## Skills Demonstrated
Alert triage and ownership · masquerade detection · VirusTotal hash analysis · EDR endpoint investigation · IOC-to-host pivoting · command-line / LOLBin analysis · threat-intelligence lookup · containment · true/false-positive determination · analyst documentation and case closure · MITRE ATT&CK mapping.

## Scope
The live alert above was investigated and closed independently in the LetsDefend Investigation Channel. Formal Case Management (SOAR) functionality was reviewed via walkthrough; this repository documents only work performed directly.

---
*Prepared and completed by Norbert Endoh.*
