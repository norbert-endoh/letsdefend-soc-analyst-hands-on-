# SOC Analyst Hands-On — LetsDefend SOC Fundamentals & First Live Alert Investigation

**Author:** Norbert Endoh · **Platform:** LetsDefend (interactive SOC environment) · **Date:** December 2026

> Hands-on SOC / Endpoint Detection & Response (EDR) work completed and documented start to finish — to both perform the work and explain every step in an interview. Same standard as my [SOC Home Lab] and [Vulnerability Management Home Lab].

---

## Objective
Close my EDR / hands-on SOC gap: gain real Endpoint Detection & Response and SOC alert-triage experience on an interactive SOC platform, documented chronologically.

## Environment & Tools
- **Platform:** LetsDefend interactive SOC environment (Monitoring/SIEM, Log Management, Endpoint Security/EDR, Threat Intelligence Feed)
- **External tool:** VirusTotal (file-hash reputation & malware identification)
- **Frameworks:** MITRE ATT&CK, NIST incident-response lifecycle

## Summary of Work Completed
- ✅ **Module 1 — SOC Fundamentals:** all 9 lessons, **65/65 (perfect)** on the quiz
- ✅ **Log Management investigation** — traced an indicator (URL) to the source host
- ✅ **Two EDR endpoint investigations** — identified a compromised host by file hash; detected LOLBin abuse via command-line analysis
- ✅ **Threat Intelligence lookup** — identified the data source behind a malicious hash
- ✅ **One full live alert investigated & closed True Positive** — SOC335 / CVE-2024-49138

---

## 1. Log Management Investigation
- **Task:** find the source IP that visited a specific URL (pivot from indicator → device).
- **How:** searched the URL in the Raw Log field → expanded the matching event → read `source_address`.
- **Result:** source IP = **172.16.17.54** (proxy log). Confirmed a second event as a DNS log by recognizing 8.8.8.8 (Google public DNS) on port 53. Both correct.

## 2. EDR / Endpoint Investigations
**A — Host identification by file hash (host EricProd)**
- Searched a malicious file hash across all hosts → isolated to **EricProd (172.16.17.22)**.
- Confirmed on the process list (nmap scan + Certutil download). *Skill: IOC → host pivot.*

**B — Command-line / LOLBin abuse (host Roberto)**
- Found `mshta.exe C:/Users/roberto/Desktop/Ps1.hta` → identified **MITRE ATT&CK T1218.005** (living-off-the-land). *Skill: command-line analysis.*

## 3. Threat Intelligence Lookup
- Searched a malicious hash on the Threat Intelligence Feed → data source = **AbuseCH** (abuse.ch; MalwareBazaar / URLhaus). *Skill: confirming an indicator against community threat intel.*

## 4. Live Alert Investigation — SOC335 (CVE-2024-49138 Exploitation)
**Alert:** EventID 313, Medium severity, Privilege Escalation. **Host:** Victor (172.16.17.207). **Process:** `svohost.exe` from `C:\temp\service_installer\`, spawned by `powershell.exe`.

**Workflow (full analyst process):**
1. **Took ownership** of the alert (→ Investigation Channel).
2. **Triaged** — red flags: `svohost.exe` masquerading as legit `svchost.exe`; running from `C:\temp` (real svchost runs from System32); spawned by PowerShell.
3. **Confirmed on VirusTotal** — 48/69 vendors malicious; weaponized CVE-2024-49138 (Windows CLFS) privilege-escalation exploit that elevates to SYSTEM.
4. **Investigated the endpoint (Victor) in EDR** — confirmed `svohost.exe` executed and spawned `powershell.exe` (PID 6528).
5. **Verdict: TRUE POSITIVE.**
6. **Contained** the host (isolated Victor).
7. **Closed** the alert with an analyst note (verdict + evidence + action + recommendations: remove binary, patch CVE-2024-49138, reset credentials, monitor).

**MITRE ATT&CK:** T1068, T1059.001, T1055, T1548, T1036 (masquerading).

---

## Skills Demonstrated
Alert triage & ownership · masquerade detection · VirusTotal hash analysis · EDR endpoint investigation · IOC-to-host pivoting · LOLBin / command-line analysis · threat-intelligence lookup · containment decision · true/false-positive determination · analyst documentation & case closure · MITRE ATT&CK mapping.

## Honesty Note — What I Did vs. Did Not Do
- **I did** investigate and close a live alert (SOC335) end to end, with my own hands, in the LetsDefend Investigation Channel — a genuine completed hands-on investigation.
- **I did not** create a formal "Case" in Case Management (that feature is VIP-locked on LetsDefend); I learned the Case Management / SOAR concept by walkthrough only. No claim of building a live case.

## Conclusion
This project closed my EDR / hands-on SOC gap. I can now state hands-on EDR and SOC alert-investigation experience and walk through a complete alert: **triage → confirm → investigate → contain → document.** Learning continues through the remaining LetsDefend modules, each documented and added here.

---
*Prepared and completed by Norbert Endoh. Companion: SOC Analyst Study Notes (per-lesson notes + full SOC Fundamentals quiz).*
