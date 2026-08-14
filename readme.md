# An academic red-team case study that emulates the tactics, techniques, and procedures (TTPs) of the **Ajax Security Team (MITRE ATT&CK Group G0130)** against a simulated corporate endpoint, executed inside a fully isolated virtual lab and mapped end-to-end to the MITRE ATT&CK framework.

## ⚠️ Ethical & Legal Notice

This project is an **academic exercise** carried out entirely within an **isolated, offline virtual laboratory** built for coursework. Every action was performed against machines the author owned and controlled, under the supervision of the module leader, with no connection to any production system.

- The "Swiss Airlines" scenario, employee names, invoices, and email addresses are a **fictional narrative** used to frame the exercise. No real organisation was targeted, contacted, or compromised.
- All virtual machines were snapshotted before and after each phase and destroyed at the end of the exercise.
- Nothing in this repository is intended for use against systems without **explicit, written authorisation**.

Red teaming is a lawful, professional discipline **only** when conducted within a defined scope and rules of engagement. Unauthorised access to computer systems is a crime under laws such as the UK Computer Misuse Act 1990, the US CFAA, and Nepal's Electronic Transactions Act. This documentation is provided for educational and defensive study purposes.

---

## Overview

The MITRE ATT&CK framework is a globally recognised knowledge base of adversary behaviour observed in real-world intrusions. This project uses it to structure a full-chain adversary emulation: rather than testing a single vulnerability, the exercise walks through an entire intrusion lifecycle the way a real threat actor would, so that each stage can be studied, detected, and defended against.

The chosen adversary profile is the **Ajax Security Team (G0130)**, an Iranian espionage group documented in ATT&CK for spear phishing, credential theft, and stealthy command-and-control (C2). Their reliance on custom tooling, defence evasion, and covert exfiltration makes them a good template for an academic simulation.

The goal was to reproduce a realistic, multi-stage attack chain - reconnaissance through exfiltration and persistence - and then analyse where a defender could have detected and stopped it.

## Objectives

- Emulate a known threat group's TTPs across the ATT&CK matrix in a controlled setting.
- Practise mapping each offensive action to a specific ATT&CK tactic and technique ID.
- Identify detection gaps that a blue team would need to close.
- Produce a red-team playbook and evidence pack (screenshots, timestamps, logs) suitable for both red-team reporting and blue-team validation.

---

## Lab Architecture

The environment was a self-contained virtual lab in Oracle VirtualBox with two hosts behind a NAT router.

```
                    ┌───────────────────────┐
                    │   VirtualBox NAT       │
                    │   (isolated network)   │
                    └───────────┬───────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
    ┌─────────▼─────────┐               ┌─────────▼─────────┐
    │  Attacker (Kali)  │               │  Victim (Win10)   │
    │  Red-team control │  ──────────▶  │  Corporate        │
    │  hub              │               │  endpoint emul.   │
    └───────────────────┘               └───────────────────┘
```

| Machine | OS | Role |
|---|---|---|
| Attacker | Kali Linux | C2 hub, phishing, payload staging |
| Victim | Windows 10 Pro | Simulated corporate end-user workstation |

The Windows host was configured to resemble a typical corporate endpoint (Microsoft Office, browsers, baseline group policy, default security controls) so that detection gaps observed in the lab would be representative of a real workstation.

---

## Attack Chain (Phase-by-Phase Summary)

Each phase below is a high-level, descriptive account of what was demonstrated and the ATT&CK technique it maps to. Operational build/run instructions for the tooling are intentionally **not** included - this document is a study record, not a deployment guide.

1. **Reconnaissance - `T1589.002` (Gather Victim Identity Information).** Passive collection of (fictional) employee identity data from a publicly exposed data source, used to make later phishing lures credible. No active scanning or probing of any target.

2. **Initial Access - `T1566.001` (Spearphishing Attachment).** A themed lure email carrying a weaponised Office document, impersonating an internal authority figure and using urgency as the social-engineering hook.

3. **Execution - `T1204.002` / `T1059.001` (User Execution / Command & Scripting).** Opening the document triggered an embedded macro that fetched and ran a follow-on payload, establishing an interactive session on the endpoint.

4. **Command & Control - `T1071.001` (Application Layer Protocol).** A custom C2 channel tunnelled over a common web application's HTTPS traffic, chosen to blend in with normal outbound activity and reduce detection surface.

5. **Persistence - `T1547.001` (Registry Run Key / Startup).** A user-hive (`HKCU`) autostart entry re-launched the implant at logon without requiring elevation - demonstrating stealthy persistence that avoids UAC prompts.

6. **Credential Access - `T1056.001` (Keylogging).** A keylogging module captured keystrokes to harvest typed credentials without generating authentication events.

7. **Credential Access - `T1555.003` (Credentials from Web Browsers).** Demonstrated how browser-stored credentials protected by Windows DPAPI can be decrypted **on the host** under standard user privileges - the technique real attackers use, and a strong argument for not relying on browser password stores.

8. **Collection - `T1005` (Data from Local System).** Local files, screenshots, clipboard contents, and browser metadata were gathered from the endpoint.

9. **Exfiltration - `T1041` (Exfiltration Over C2 Channel).** Collected data was exfiltrated back over the same C2 channel used for command issuance.

---

## MITRE ATT&CK Technique Mapping

| Tactic | Technique | ATT&CK ID |
|---|---|---|
| Reconnaissance | Gather Victim Identity Information | T1589.002 |
| Initial Access | Spearphishing Attachment | T1566.001 |
| Execution | User Execution: Malicious File | T1204.002 |
| Execution | Command and Scripting Interpreter | T1059.001 |
| Command & Control | Application Layer Protocol: Web Protocols | T1071.001 |
| Persistence | Boot/Logon Autostart: Registry Run Keys | T1547.001 |
| Credential Access | Input Capture: Keylogging | T1056.001 |
| Credential Access | Credentials from Web Browsers | T1555.003 |
| Collection | Data from Local System | T1005 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 |

Reference: <https://attack.mitre.org/groups/G0130/>

---

## Key Findings & Detection Gaps

The simulation was able to move from initial access to persistence and exfiltration without raising alerts, which points to several weaknesses a real environment would need to address:

- **Perimeter email controls** did not block a document-borne lure - no attachment sandboxing or macro-blocking policy was in effect.
- **Endpoint detection** did not flag macro-spawned child processes, in-memory execution, or the keylogging API usage - indicating a lack of behaviour-based EDR.
- **Persistence went unnoticed** because `HKCU` Run-key writes were not monitored.
- **Browser credential stores** were unprotected, allowing on-host decryption of saved passwords.
- **Outbound C2 blended into normal web traffic**, showing the value of egress inspection and application allow-listing.

---

## Defensive Recommendations (Blue-Team Takeaways)

The point of the exercise is to make the environment harder to attack. Mapped to the gaps above:

- **Email / initial access:** enforce Office macro-blocking (block macros from the internet via GPO), attachment detonation/sandboxing, and DMARC/DKIM/SPF alignment; strengthen user phishing awareness.
- **Execution:** enable Attack Surface Reduction rules (block Office child-process creation), script-block logging, and AMSI-integrated AV.
- **Persistence:** monitor and alert on writes to `HKCU\...\CurrentVersion\Run` and Startup locations; baseline autostart entries.
- **Credential access:** deploy EDR that flags keystroke-capture APIs; discourage browser password storage in favour of a managed vault; consider Credential Guard.
- **C2 / exfiltration:** apply egress filtering and TLS inspection, alert on anomalous outbound volumes, and restrict which applications can reach the internet.
- **Visibility:** centralise endpoint and network telemetry (SIEM) so that the individual weak signals above can be correlated into a detection.

---

## Potential Business Impact

Had this been a genuine intrusion against a real airline or logistics firm, the consequences could span:

| Category | Impact |
|---|---|
| Confidentiality | Exposure of employee credentials, browser activity, and internal documents |
| Integrity | Ability to impersonate staff or alter sensitive files |
| Availability | Lateral movement enabling wider disruption |
| Reputation | Loss of customer/employee trust following a breach |
| Compliance | Potential violations of GDPR, PCI-DSS, or local cyber-security mandates |

---

## Repository Contents

> The offensive tooling produced for this coursework runs **only** inside the isolated lab described above. This README documents the exercise; it deliberately omits setup, configuration, and command-usage instructions for the tooling so that it functions as a study record rather than an operational manual.

- `report/` - full written case study (executive summary, phase evidence, playbook, appendices).
- `evidence/` - screenshots, timestamps, and response logs captured during each phase.
- `diagrams/` - lab architecture and attack-flow diagrams.
- Custom components built for the exercise (a Python phishing/tracking tool, a Go-based C2 implant demonstrating keylogging/persistence/collection, and a browser-credential decryption script) exist to illustrate the ATT&CK techniques above and are restricted to the lab environment.

---

## References

- MITRE ATT&CK - Enterprise Techniques: <https://attack.mitre.org/techniques/enterprise/>
- MITRE ATT&CK - Ajax Security Team (G0130): <https://attack.mitre.org/groups/G0130/>
- Elastic Documentation: <https://www.elastic.co/docs>
- Vaadata - Red Teaming: Methodology & Scope: <https://www.vaadata.com/blog/what-is-red-teaming-methodology-and-scope-of-a-red-team-operation/>
- Mindgard - The Complete Guide to Red Teaming: <https://mindgard.ai/blog/red-teaming>

---

*Educational red-team simulation. Conducted in an isolated lab under academic supervision. Not for use against systems without explicit authorisation.*
