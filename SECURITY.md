# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| `main` (all LeSearch-AI repos) | ✅ active development, all security fixes land here first |
| Tagged releases (`v0.x`) | ✅ patches for currently-published minor versions |
| Pre-v0.1.0 builds | ⚠️ scaffolding only — do not deploy |

## Reporting a vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Email **aryayt55@gmail.com** with:

- A clear description of the issue
- Affected repo + version + OS
- Reproduction steps (redact any sensitive data)
- Your disclosure timeline preferences

We'll acknowledge receipt within **72 hours** and provide a remediation timeline within **7 days**. Confirmed vulnerabilities earn a credit in the fix's release notes unless you prefer anonymity.

## Scope

In scope:

- LeSearch daemon, CLI, desktop app, and all first-party crates
- Wire protocol vulnerabilities (JSON-RPC or A2A)
- AgentFS isolation bypasses
- Ed25519 signing or session-log tampering issues
- Credential leakage (bearer tokens, keyring paths)

Out of scope:

- Issues in upstream dependencies (please report to those projects directly; we'll track status)
- Social engineering, DoS against public hosted instances (there are none)
- Attacks requiring root on the host machine — by design, LeSearch trusts the operating system

## Threat model highlights

LeSearch is self-hosted and **trusts the loopback interface** by default. If an attacker has code execution on your machine, they can bypass most of LeSearch's safety guarantees. We treat the daemon as a privileged process and recommend:

- Binding to `127.0.0.1` (the default); exposing remotely only via OpenZiti or Noise-WS with bearer auth
- Rotating bearer tokens if any machine in the trust set is compromised
- Verifying the daemon's Ed25519 public key before pairing new clients (displayed during `lesearch daemon pair`)

Full threat model: [lesearch/docs/SECURITY.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/SECURITY.md) *(coming in Phase A)*.

## Disclosure

We follow coordinated disclosure. Please give us a reasonable window to fix and release before making details public. We'll work with you in good faith and credit your report.
