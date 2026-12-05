# Architecture Decision Records (ADR)

Each record captures one significant decision: the context, the decision itself,
and its consequences. Records are never deleted; a changed decision gets a new
record that supersedes the old one.

---

## ADR-001 — Development environment and Windows telemetry

- **Status:** Accepted (2026-12-05)
- **Context:** The platform must be developed in a Linux environment, while
  Windows Security events are among the most important SOC data sources.
- **Decision:** Kali Linux is the development and lab environment. Windows 11 is
  treated as a monitored telemetry source, not as a development platform.
- **Consequences:** Setup uses Debian/Kali-compatible commands. The Windows
  collector parses exported Windows event data and does not need to run on Windows.
  The platform's runtime stays distribution-neutral (containers, CI on Ubuntu runners).

## ADR-002 — Lab topology and remote development

- **Status:** Accepted (2026-12-05)
- **Context:** Kali runs as a VMware guest on a Windows 11 host with limited RAM.
- **Decision:** The VM uses VMware NAT networking. Development uses Windows VS Code
  connected to Kali via Remote-SSH. SSH is hardened: key-only authentication,
  no password or keyboard-interactive login, no root login, a single allowed user,
  and a maximum of 3 authentication attempts.
- **Consequences:** The host-guest boundary is a trust boundary (threat model, Phase 1).
  Hardening was validated with positive (key accepted) and negative (password
  refused) tests. Separate SSH keys are used for Windows-to-Kali and Kali-to-GitHub,
  so one key can be revoked without affecting the other.

## ADR-003 — Python version

- **Status:** Accepted (2026-12-05)
- **Context:** Different Python versions across development, CI and containers
  cause hard-to-trace bugs.
- **Decision:** Standardize on Python 3.13 for development, CI and Docker images,
  with a per-project virtual environment (`.venv`).
- **Consequences:** Dependencies are pinned in `requirements.txt`. The virtual
  environment is never committed.

## ADR-004 — Repository structure

- **Status:** Accepted (2026-12-05)
- **Context:** The roadmap manual and the project instructions proposed slightly
  different layouts.
- **Decision:** One canonical structure is used. Source-specific parsing lives in
  `collectors/<source>/`; source-independent mapping lives in `normalization/`.
  AWS and Azure ingestion live in `collectors/aws/` and `collectors/azure/`.
  Sentinel KQL content lives in a top-level `sentinel/` folder. Infrastructure code
  lives in `terraform/`. Documentation is grouped under `docs/architecture/`,
  `docs/detections/`, `docs/incidents/` and `docs/testing/`.
- **Consequences:** Folders are created only when their phase begins. Any future
  structural change requires a new ADR.

## ADR-005 — Data and secrets policy

- **Status:** Accepted (2026-12-05)
- **Context:** Security logs contain personal data, and leaked credentials are one
  of the most common real-world repository incidents.
- **Decision:** Only synthetic or sanitized data is committed. Real exports stay
  in `private_data/`, which is ignored by Git. Secrets live only in environment
  variables (`.env`, ignored). A leaked secret is revoked and rotated, not just deleted.
- **Consequences:** `.gitignore` enforces the policy and was validated with a fake
  secret file before the first commit.