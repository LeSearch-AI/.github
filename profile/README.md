# LeSearch AI

> **One daemon. One protocol. Any CLI coding agent.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Status: Phase A.0](https://img.shields.io/badge/status-Phase%20A.0-orange)](https://github.com/LeSearch-AI/lesearch)
[![Rust MSRV](https://img.shields.io/badge/rust-1.85+-orange)](https://www.rust-lang.org)

**LeSearch** is a self-hosted agent control plane — a single Rust daemon that spawns, observes, isolates, and remotely drives any CLI coding agent: Claude Code, Codex, OpenCode, Gemini CLI, and anything that speaks A2A.

Built because your terminal shouldn't be a zoo of competing CLIs, each with its own session model, observability story, and security posture.

---

## What it gives you

| Capability | How |
|---|---|
| **Run any agent through one interface** | `lesearch run --provider claude "..."` — uniform CLI, web, Tauri, and (Phase B) native iOS/macOS clients |
| **Isolation by construction** | Each agent gets a private AgentFS filesystem namespace; one agent can't read another's files |
| **Signed session history** | Every tool call, output, and state transition lands in JSONL CloudEvents, Ed25519-signed, replayable |
| **Path-regex search** | `lesearch sessions search '$..data.tool[?(@.command=~"^rm ")]'` via [jsongrep](https://github.com/micahkepe/jsongrep) |
| **Zero-trust remote access** | OpenZiti overlay + Noise-WS fallback — control agents from phone over LTE |
| **Policy engine** | AVM sidecar blocks `rm -rf /`, `curl \| sh`, writes to `/etc` — every decision signed-audited |
| **A2A interop** | Every agent exposes `/.well-known/agent-card.json` — external A2A clients (OpenAI, Google) drive your local agents natively |

---

## Repositories

### Core

| Repo | Purpose | Status |
|---|---|---|
| [**lesearch**](https://github.com/LeSearch-AI/lesearch) | Daemon + CLI + web console + Tauri desktop | Phase A.0 scaffold |
| [**lesearch-protocol**](https://github.com/LeSearch-AI/lesearch-protocol) | Wire protocol specification (JSON-RPC 2.0 + A2A HTTP) | v0.1 draft |

### Phase B (planned)

| Repo | Purpose |
|---|---|
| **lesearch-macos** | Native SwiftUI Mac app with per-agent CGVirtualDisplay isolation |
| **lesearch-ios** | Native SwiftUI iOS app (Ziti + Secure Enclave identity) |
| **lesearch-macos-display** | CGVirtualDisplay library — visual isolation per agent |
| **lesearch-avm** | Policy daemon (Rust, lifts from karna + cmux) |

### Archived

| Repo | Purpose |
|---|---|
| [**Old-product**](https://github.com/LeSearch-AI/Old-product) | Historical context — the v1 product direction that preceded this rewrite |
| **lesearch-platform** (private) | Pre-rewrite spec and roadmap hub |

---

## Design principles

1. **Self-hosted only.** No cloud, no phone-home, no default telemetry.
2. **Apache-2.0.** Commercial downstream friction = zero. Forks welcome. No copyleft.
3. **Single binary.** `brew install lesearch && lesearch run "hello"` in under 60 seconds.
4. **Protocol-first.** Wire format versioned and additive-only. Clients ≥ 6 months back still work.
5. **Rust daemon.** MSRV 1.85, edition 2024, `#![forbid(unsafe_code)]`.
6. **Open by construction.** Every agent exposes A2A; every session is searchable; every decision is auditable.

---

## Architecture

```
L6  Clients                Tauri desktop + web console (Phase A)
                           Native SwiftUI macOS + iOS (Phase B)
         ↓ WebSocket + JSON-RPC 2.0 + E2E crypto (X25519 + ChaCha20-Poly1305)
L5  Transport              OpenZiti overlay + Noise-WS fallback + zrok
         ↓
L4  LeSearch Daemon        Rust — protocol router, agent manager, PTY pool, MCP server
         ├─ L3  AVM        policy + sandbox (signed audit)
         ├─ L2  A2A        /.well-known/agent-card.json, /message/send, /tasks/*
         └─ L1  Providers  Claude Code, Codex, OpenCode, Gemini, generic-A2A
                ↓
L0  Storage & Context      AgentFS per-agent namespace + JSONL CloudEvents
                           + jsongrep index + Ed25519 keyring
```

---

## Strategy

LeSearch takes a **hybrid posture** toward [paseo](https://github.com/paseo-ai/paseo), the incumbent multi-agent control plane:

- **Contribute upstream** — observability (OTEL tracing), guardrails, input-arbiter as paseo PRs
- **Keep moats separate** — AgentFS isolation, A2A facade, signed sessions, AVM, Rust daemon live in Apache-2.0 repos under this org
- **Interop, not replace** — paseo sessions can be launched via LeSearch's dispatch layer; LeSearch agents expose A2A so paseo (or anything else) can drive them

Why Apache-2.0 instead of AGPL-3.0 (paseo's license): enterprises and downstream products can embed LeSearch without copyleft contagion. See [ADR 0001](https://github.com/LeSearch-AI/lesearch/blob/main/docs/adrs/0001-apache-2.0-license.md) for the full rationale.

---

## Roadmap

### Phase A — Dogfoodable daily driver *(in progress)*

Daemon core + providers (Claude/Codex/OpenCode) + session storage + A2A facade + session search + web console + Tauri desktop.

**Exit criterion:** author uses `lesearch` for ≥80% of Claude Code work, two consecutive weeks.

### Phase B — Remote + native + policy

Zero-trust remote via Ziti, native SwiftUI macOS (with CGVirtualDisplay per-agent virtual displays), native SwiftUI iOS, full AVM policy enforcement, dispatch layer for external A2A agents, remote desktop integration.

Full plan: [lesearch/docs/PRD.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRD.md) · [EPICS_AND_STORIES.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/EPICS_AND_STORIES.md) · [SYSTEM_DESIGN.md](https://github.com/LeSearch-AI/lesearch/blob/main/docs/SYSTEM_DESIGN.md)

---

## Getting involved

- **Star** [LeSearch-AI/lesearch](https://github.com/LeSearch-AI/lesearch) if this direction resonates
- **Read** [the PRD](https://github.com/LeSearch-AI/lesearch/blob/main/docs/PRD.md) — 38 functional requirements, 38 non-functional, 12 use cases
- **Open issues** — the seed issues live in [`docs/issues/`](https://github.com/LeSearch-AI/lesearch/tree/main/docs/issues) for the first five workstreams
- **Discuss** — organization-wide Discussions are on the way

Contributions require a Developer Certificate of Origin (`Signed-off-by` on commits). No CLA. External dependencies must be MIT, Apache-2.0, BSD, or ISC.

---

## Contact

- **Maintainer:** [Arya Teja Rudraraju](https://github.com/aryateja2106) — [aryateja.com](https://aryateja.com)
- **Website:** `lesearch.ai` *(coming soon)*
- **License:** Apache License 2.0

---

*Built in the open. Built in SF. Built for the terminal that agents actually live in.*
