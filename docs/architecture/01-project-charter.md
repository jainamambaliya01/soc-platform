# Project Charter — AI-Assisted Multi-Cloud SOC & Threat Detection Platform

| Field | Value |
|---|---|
| Owner | Jainam Ambaliya |
| Document status | Approved — Phase 0 |
| Last updated | 2026-12-05 |

## 1. Problem statement

Security operations teams receive far more authentication and cloud audit events
than analysts can review manually. Important signals (for example a successful
login after many failures, or a new cloud access key) are easily lost in noise.
Analysts need help turning raw telemetry into a small number of prioritized,
explainable findings.

## 2. Primary user

A **SOC analyst** who needs to understand quickly:

- what happened and when,
- why the platform considers it suspicious,
- which account or asset is affected,
- how urgent it is,
- and which evidence to inspect next.

## 3. Project goal

Build a modular platform that ingests authentication and cloud audit telemetry,
normalizes it into a common schema, detects suspicious behavior with rule-based
and ML-assisted analytics, prioritizes findings with explainable risk scoring,
maps them to MITRE ATT&CK, and supports analyst investigation through incidents,
an API and a dashboard.

## 4. MVP scope (first working version)

1. Labeled synthetic Linux (sshd) and Windows Security authentication events.
2. Normalization of both sources into one versioned event schema.
3. Three rule-based detections: brute force, password spraying,
   successful login after repeated failures.
4. Explainable risk score and justified MITRE ATT&CK mapping per alert.
5. Alerts grouped into incidents with a lifecycle and audit trail.
6. Persistence in PostgreSQL, exposed through an authenticated FastAPI backend.
7. A SOC dashboard for triage, alert detail and incident timeline.
8. Automated tests and a CI workflow running on every push.

## 5. Planned after the MVP

Docker and DevSecOps security gates, AWS CloudTrail/IAM detections with Terraform,
Microsoft Entra ID and Sentinel/KQL analytics rules, identity behavior baselines,
ML anomaly detection (Isolation Forest), correlation, safe automation playbooks,
and a measured evaluation report.

## 6. Non-goals

- Replacing a commercial SIEM.
- Building an endpoint agent (EDR).
- Automatically blocking or disabling real users without human approval.
- Processing real personal data or production environments.
- Using "AI" claims that are not backed by implemented and evaluated functionality.

## 7. Success criteria

The project is successful when:

- every MVP item above is implemented and covered by tests,
- every alert can be traced back to the events that caused it,
- every risk score can be explained by named factors,
- every detection has documented logic, false-positive notes and test cases,
- all reported metrics come from real, reproducible test runs,
- and the repository can be understood by a reviewer without the author present.

## 8. Constraints and assumptions

- Lab environment: Kali Linux VM (VMware) on a Windows 11 host; limited RAM.
- Data: synthetic or sanitized only; real exports stay in `private_data/`.
- Cloud usage must stay within free tiers or minimal cost, with budget alerts.
- Single developer; the project is built in sequential, tested phases.

## 9. Integrity rule

A feature is described as completed (in this repository, a CV or an interview)
only after it is implemented and verified. Planned work is always labeled as planned.