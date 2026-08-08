# Cloud SIEM Threat Detection & Compliance
### Evaluating Microsoft Sentinel Against Real-World Attack Techniques

Built as part of my MSc in Cyber Security & Forensics, this project evaluates Microsoft Sentinel's ability to detect a realistic multi-stage attack in Azure. Rather than simply generating alerts, the objective was to identify detection gaps, close them with custom KQL analytics rules, and assess security posture against an industry compliance framework.

## Why I Built This

Most SIEM demonstrations end once an alert appears. I wanted to answer a more practical question:

> **How effective is Microsoft Sentinel's *default* detection capability against a realistic attack chain — and where does it fall short?**

Instead of treating Sentinel as a monitoring dashboard, I treated it as a security control under evaluation.

The project focuses on:
- Benchmarking Microsoft Sentinel's default detection capabilities against a real attack chain
- Identifying blind spots across the attack lifecycle
- Developing custom KQL analytics rules to close detection gaps
- Mapping activity to the MITRE ATT&CK framework
- Assessing cloud security posture against the Microsoft Cloud Security Benchmark

## Lab Architecture

```
                     ┌──────────────────────┐
                     │   Kali Linux (WSL)   │
                     │ MITRE CALDERA Server │
                     └──────────┬───────────┘
                                │
                     Simulated Adversary
                                │
                                ▼
                     ┌──────────────────────┐
                     │ Azure VM (Windows 11)│
                     │     Sandcat Agent    │
                     └──────────┬───────────┘
                                │
                     Security Events
                                │
                                ▼
                Log Analytics Workspace
                                │
                                ▼
                    Microsoft Sentinel
                                │
              Analytics Rules (Built-in + Custom)
                                │
                                ▼
                  Incidents • Alerts • MITRE Mapping
```

| Component | Technology |
|---|---|
| Cloud Platform | Microsoft Azure |
| SIEM | Microsoft Sentinel |
| Logging | Azure Log Analytics |
| Endpoint | Windows 11 Pro VM |
| Attack Framework | MITRE CALDERA |
| Attacker | Kali Linux (WSL) |
| Detection | Built-in + custom KQL rules |
| Compliance | Microsoft Cloud Security Benchmark |

## Attack Scenario

A controlled attack chain was executed against an isolated, purpose-built Azure lab environment to evaluate Sentinel's detection coverage end to end.

| Phase | Technique | MITRE ATT&CK |
|---|---|---|
| Reconnaissance | Victim identity discovery | T1589 |
| Initial Access | RDP brute force | T1110 |
| Privilege Escalation | UAC bypass via `eventvwr.exe` | T1548.002 |
| Lateral Movement | Remote Desktop Protocol | T1021 |
| Persistence | Valid accounts | T1078 |

## Detection Results

The core of this project: comparing Sentinel's default behaviour against custom detection logic for each stage.

| Attack | Default Detection | Custom Improvement |
|---|---|---|
| Brute force | ❌ No high-confidence alert once authentication succeeded | Behavioural analytics rule drafted (see `detection-rules/`) |
| UAC bypass | ❌ Built-in rule failed to trigger | ✅ Custom KQL rule built and validated |
| Lateral movement | ✅ Correctly detected | Additional enrichment possible |
| Credential usage | ✅ Incident generated | Investigation workflow documented |
| Compliance posture | 49 / 63 controls passed (77.8%) | Improvement recommendations produced |

Full queries are in [`detection-rules/`](./detection-rules).

## Compliance Assessment

Cloud posture was benchmarked against the Microsoft Cloud Security Benchmark (Foundational CSPM):

- **49 / 63 controls compliant (77.8%)**
- Key gap areas: backup & recovery, data protection, identity hardening, security monitoring

## Key Findings

- Sentinel's built-in detections handle many common techniques well, but coverage isn't comprehensive out of the box.
- A successful brute-force attack can look like a legitimate authentication event without behavioural analytics layered on top — the biggest blind spot found in this project.
- Custom KQL rules meaningfully improve visibility into privilege-escalation techniques that built-in rules missed.
- Compliance posture and threat detection are complementary, not interchangeable — a system can pass most compliance checks and still miss live attack techniques.
- Mapping every detection (and every gap) to MITRE ATT&CK gives a structured way to measure defensive coverage, rather than just counting alerts.
- A SIEM is only as good as the tuning behind it — default analytics are a starting point, not a finish line.

## Future Improvements

- SOAR playbook for automated response on the credential-dumping alert
- Finish and validate the behavioural analytics rule for brute-force detection
- Convert detection rules to Sigma format for cross-platform portability
- Multi-cloud comparison (Azure vs. AWS vs. GCP-native SIEM tooling)
- Additional adversary emulation using Atomic Red Team

## Background

This repository is adapted from my MSc dissertation, *"SIEM for Cloud Security and Compliance using Microsoft Azure and Sentinel"* (University of Westminster, MSc Cyber Security & Forensics). It focuses on the practical implementation, detection results, and lessons learned rather than reproducing the dissertation in full. Full academic writeup available on request — note that the original dissertation contains lab-specific identifiers (IP addresses, credentials) that are redacted in any material shared publicly.

## Disclaimer

This project was conducted in an isolated, purpose-built Azure lab environment created solely for this assessment — no production systems, real user data, or live infrastructure were involved. All testing was scoped to resources I owned and controlled, in line with Azure's acceptable use policies (e.g. DDoS simulation was intentionally excluded, as it requires separate authorisation from Microsoft). All credentials, IP addresses, and account details shown in supporting screenshots have been anonymised or redacted. This work is intended solely for education, security research, and defensive learning — not as a guide for unauthorized testing.
