# Security Policy

## Project scope

This repository contains a portfolio and learning project: an AI-assisted SOC and
threat detection platform built in a private lab environment. It is **not** a
production security product and should not be used to protect real systems
without independent review.

## Data handling

- Only **synthetic** or **sanitized** security data is committed to this repository.
- Real log exports (for example Windows event logs from the author's own lab machine)
  are kept locally in `private_data/`, which is excluded from version control.
- Usernames, hostnames, IP addresses and other identifying values are replaced
  before any real-derived sample is published.

## Secrets

- No credentials, API keys, tokens or private keys are stored in this repository.
- Local configuration uses environment variables (`.env`), which are excluded by
  `.gitignore`. A `.env.example` file with placeholder values documents required settings.
- If a secret is ever committed by mistake, it is treated as compromised:
  it is revoked and rotated immediately, not just deleted from the code.

## Ethical use

This is a **defensive** security project. Any attack simulation (for example
brute-force test traffic) is performed only against systems owned by the author
inside an isolated lab. Detections are developed and validated primarily with
synthetic, labeled data.

## Reporting a vulnerability

If you discover a security issue in this project, please report it privately via
GitHub's **"Report a vulnerability"** option in the repository's Security tab,
rather than opening a public issue.