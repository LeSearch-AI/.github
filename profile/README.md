# LeSearch AI

> **Less search, more agents.** Tools for people who run AI coding agents on their own machines — local-first, no cloud in the middle.

## Shipping now — LeSearch Mesh

**Answer your coding agents from your wrist.** An agent hits a permission prompt on
your Mac and stops dead; your Apple Watch buzzes with the machine, the session and the
actual question; you tap **Continue** and it carries on. No account, no relay — your
phone talks straight to a daemon on a machine you own, over your own Tailscale
tailnet or LAN.

**[mesh.lesearch.ai](https://mesh.lesearch.ai)** ·
**[Join the TestFlight beta](https://testflight.apple.com/join/pVYPTxc7)** ·
**[Source](https://github.com/LeSearch-AI/mesh)** (MIT — apps, daemon, CLI, all of it)

```sh
curl -fsSL https://github.com/LeSearch-AI/mesh-install/releases/latest/download/install.sh | sh
mesh pair            # 8-character code — pairs your phone, no signup
mesh hooks install   # a blocked agent now reaches your wrist
```

| Repo | What it is |
|---|---|
| [**mesh**](https://github.com/LeSearch-AI/mesh) | The product: watchOS + iOS + Mac menu bar apps, `meshd` daemon (Bun/TS), `mesh` CLI, landing page |
| [**mesh-install**](https://github.com/LeSearch-AI/mesh-install) | One curl command to install/upgrade/uninstall the mesh stack — launchd/systemd, reboot-persistent |

---

## In research — the LeSearch control plane

> One Rust daemon. One protocol. Any CLI coding agent.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Status: Phase A.0](https://img.shields.io/badge/status-Phase%20A.0-orange)](https://github.com/LeSearch-AI/lesearch)
[![Rust MSRV](https://img.shields.io/badge/rust-1.85+-orange)](https://www.rust-lang.org)

**LeSearch** is a self-hosted control plane for CLI coding agents. A single Rust daemon spawns, observes, isolates, and policy-gates Claude Code and Codex today — with a wire protocol designed so any A2A-compatible agent can plug in tomorrow.

Built because your terminal shouldn't be a zoo of competing CLIs — each with its own session model, observability story, and security posture.

---

## What it gives you

| Capability | How |
|---|---|
| **Run any agent through one interface** | `lesearch run --provider claude "..."` — uniform CLI, a thin Tauri desktop, and a responsive web UI served on loopback |
| **Pluggable storage** | `StorageBackend` trait — `PlainDirBackend` by default (no external deps), `AgentFsBackend` opt-in via `--features agentfs` for per-agent filesystem namespaces |
| **Signed, tamper-evident session history** | JSONL + [JCS (RFC 8785)](https://datatracker.ietf.org/doc/html/rfc8785) canonicalization + Ed25519 signature per event + `prev_hash` chain + signed segment manifests + key-rotation transition manifest |
| **Path-regex search** | `lesearch sessions search '$..data.tool[?(@.command=~"^rm ")]'` via [jsongrep](https://github.com/micahkepe/jsongrep), plus SQLite FTS5 for substring |
| **Localhost hardening** | Per-session bearer token + Origin/Host allowlist + OS-auth on sensitive ops. Default bind `127.0.0.1`; remote access is an explicit opt-in in Phase B |
| **Per-provider policy** | In-process `PolicyEngine` with `enforcement_mode = strict \| audit-only` per provider. Codex runs audit-only with a loud spawn-time warning until it exposes structured tool events |
| **A2A interop from day 1** | Every agent exposes `/.well-known/agent-card.json`. A2A **1.0.0** is native; older 0.2.x clients connect through a version-negotiated adapter shim |

---

## Repositories

### Active (rev-0.2 = **monorepo**)

| Repo | Purpose | Status |
|---|---|---|
| [**lesearch**](https://github.com/LeSearch-AI/lesearch) | Monorepo — daemon, CLI, Tauri shell, responsive web UI, 5–7 crates | Phase A.0 scaffold + implementation in progress |
| [**lesearch-protocol**](https://github.com/LeSearch-AI/lesearch-protocol) | Wire protocol spec (separate repo so external A2A clients can cite a stable URL) | v0.1 draft |
| [**mesh**](https://github.com/LeSearch-AI/mesh) | LeSearch Mesh — the shipping product (see above) | Beta on TestFlight |
| [**mesh-install**](https://github.com/LeSearch-AI/mesh-install) | Installer for the mesh stack | Shipping |
| [**.github**](https://github.com/LeSearch-AI/.github) | This page — org profile, Code of Conduct, CONTRIBUTING, SECURITY | Active |

Everything else — native macOS/iOS apps (if/when Phase B), CGVirtualDisplay research, AVM sidecar split — lives inside the `lesearch` monorepo. **No separate native-app repos.**

### Archived

| Repo | Purpose |
|---|---|
| [**lesearch-platform**](https://github.com/LeSearch-AI/lesearch-platform) | Pre-rewrite spec hub for the v1 product direction — archived 2026-04-14 |
| [**Old-product**](https://github.com/LeSearch-AI/Old-product) | Historical v1 application code |

---

## Design principles

1. **Self-hosted only.** No cloud, no phone-home, no default telemetry.
2. **Apache-2.0.** Commercial downstream friction = zero. Forks welcome. No copyleft contagion.
3. **Single binary.** `brew install lesearch && lesearch run "hello"` — no external daemons required.
4. **Protocol-first.** Wire format versioned and additive-only. Clients ≥ 6 months back still work.
5. **Rust.** MSRV 1.85, edition 2024, `#![forbid(unsafe_code)]`.
6. **Open by construction.** Every agent exposes A2A. Every session is searchable. Every decision is signed-auditable.
7. **Small surface, big story.** 5–7 crates in one repo, not 19 spread across 6. The reviewers were right.

---

## Architecture (v0.1.0)

```
┌────────────────────────────────────────────────────────────────┐
│  Clients:  CLI · Tauri shell · Responsive web UI (loopback)    │
└──────────────────────────────┬─────────────────────────────────┘
                               │  WebSocket  JSON-RPC 2.0
                               │  + binary PTY mux
┌──────────────────────────────▼─────────────────────────────────┐
│  LeSearch Daemon (Rust, tokio + axum, single binary)           │
│  ┌ Protocol router ─┐ ┌ Agent manager ─┐ ┌ A2A gateway ─┐      │
│  │ JSON-RPC dispatch│ │ state machine  │ │ agent-card   │      │
│  └──────────────────┘ └────────────────┘ └──────────────┘      │
│  ┌ In-process policy┐ ┌ Session writer ┐ ┌ FTS5 + jsongrep ┐   │
│  │ strict | audit   │ │ JCS + Ed25519  │ │ substring + path│   │
│  └──────────────────┘ └────────────────┘ └─────────────────┘   │
└──────────┬───────────────────┬───────────────────┬─────────────┘
           │                   │                   │
     AgentProvider       StorageBackend      loopback only
      (trait)              (trait)          (Phase B: Ziti)
           │                   │
┌──────────▼─────┐ ┌──────────▼─────┐
│ claude (strict)│ │ PlainDir (dflt)│
│ codex  (audit) │ │ AgentFS (feat) │
└────────────────┘ └────────────────┘
```

Remote transport (OpenZiti + Noise-WS), native SwiftUI apps, AVM sidecar split, and additional providers (OpenCode, Gemini CLI, generic-A2A importer) land in Phase B.

---

## Strategy

LeSearch takes a **hybrid posture** toward [paseo](https://github.com/paseo-ai/paseo), the incumbent multi-agent control plane:

- **Contribute upstream** — observability (OTEL tracing), guardrails, input-arbiter as paseo PRs
- **Keep moats separate** — signed sessions, A2A-from-day-1, provider-agnostic adapter layer, in-process policy engine live in Apache-2.0 repos under this org
- **Interop, not replace** — paseo sessions can be launched from LeSearch's dispatch verb; LeSearch agents expose A2A so paseo (or anything else) can drive them

Why Apache-2.0 instead of AGPL-3.0 (paseo's license): enterprises and downstream products can embed LeSearch without copyleft contagion. See [ADR 0001](https://github.com/LeSearch-AI/lesearch/blob/main/docs/adrs/0001-apache-2.0-license.md).

---

## Release gate (v0.1.0)

Dogfood is a signal, not the gate. Five hard engineering criteria must pass before cutting v0.1.0:

1. **Provider coverage** — Claude Code and Codex both spawn, stream, tool-call, and terminate cleanly
2. **7-day soak** — daemon runs continuously without restart; memory and handles within NFR budgets
3. **Memory-leak budget** — RSS growth ≤ 10% over 7 days idle
4. **Cross-version protocol round-trip** — vN client ↔ vN−1 daemon still handshakes and drives an agent
5. **Crash + power-loss recovery** — `kill -9` or pull-plug mid-session; daemon restart resumes with signed-session integrity intact

Full plan: [`lesearch/docs/PRD.md`](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRD.md) · [EPICS_AND_STORIES.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/EPICS_AND_STORIES.md) · [SYSTEM_DESIGN.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/SYSTEM_DESIGN.md) · [PRODUCT_SPEC.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRODUCT_SPEC.md)

---

## Getting involved

- **Star** [LeSearch-AI/lesearch](https://github.com/LeSearch-AI/lesearch) if this direction resonates
- **Read** [the PRD](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRD.md) — functional requirements, non-functional budgets, personas
- **Seed issues** live in [`docs/issues/`](https://github.com/LeSearch-AI/lesearch/tree/main/docs/issues) for the first five workstreams
- **Contribute** — see [CONTRIBUTING.md](https://github.com/LeSearch-AI/.github/blob/main/CONTRIBUTING.md). DCO sign-off required; no CLA.
- **Security** — see [SECURITY.md](https://github.com/LeSearch-AI/.github/blob/main/SECURITY.md) for disclosure policy.

External dependencies must be MIT, Apache-2.0, BSD, or ISC. AGPL/GPLv3 are disallowed.

---

## Contact

- **Maintainer:** [Arya Teja Rudraraju](https://github.com/aryateja2106) — [aryateja.com](https://aryateja.com)
- **Website:** [lesearch.ai](https://lesearch.ai) · [mesh.lesearch.ai](https://mesh.lesearch.ai)
- **License:** Apache License 2.0

---

*Built in the open. Built for the terminal that agents actually live in.*
