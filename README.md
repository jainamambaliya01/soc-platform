# AI-Assisted Multi-Cloud SOC & Threat Detection Platform

> 🚧 **Status: In development (Phase 0 — project setup).**
> This repository is being built in public, phase by phase. Features are listed as
> completed only after they are implemented and tested.

## What this project will be

A security operations (SOC) platform that collects authentication and cloud audit
events, normalizes them into a common schema, detects suspicious behavior with
rule-based and ML-assisted analytics, prioritizes alerts with explainable risk
scoring, maps findings to MITRE ATT&CK, and supports analyst incident workflows
through an API and dashboard.

### Planned data flow

```
Security data sources (Linux, Windows, AWS CloudTrail, Microsoft Entra ID)
  → Collection → Normalization
  → Rule-based detection + ML anomaly detection
  → Risk scoring → MITRE ATT&CK mapping
  → Alerts → Incidents → PostgreSQL → FastAPI → SOC dashboard
  → Analyst investigation → Response / automation
```

## Project status

| Status | Items |
|---|---|
| ✅ Completed | Repository setup, development environment |
| 🔄 In progress | Phase 0 — project charter and governance files |
| 📋 Planned | Data sources, normalization, detections, risk scoring, MITRE mapping, incidents, database, API, dashboard, AWS & Microsoft cloud integrations, DevSecOps pipeline, evaluation |

## Lab and data policy

This is a defensive security project. All testing uses synthetic or sanitized
sample data in a private lab environment. See [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE).