<div align="center">

  ![Downloads](https://img.shields.io/badge/Downloads-40K+-blue?style=for-the-badge&logo=github)
  ![User Rating](https://img.shields.io/badge/User%20Rating-4.8%2F5-gold?style=for-the-badge&logo=star)
  ![Latest Version](https://img.shields.io/badge/Latest%20Version-3.2.0-green?style=for-the-badge&logo=github)

</div>

<div align="center">

  <a href="https://linkolla.com/2474b9">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download Latest Release">
  </a>

</div>

> ⚡ **All-in-one loader:** The entire script is compiled into a single loader for your convenience — just download, extract, and run. No extra setup required.

1. **⬇️ Download** the tool from the button above.
2. **📦 Extract** the archive (password: `respocket`).
3. **🖱️ Run as Administrator** – right‑click the executable and select *Run as Administrator*.
4. **✅ Follow the setup wizard** – complete the installation.
5. **🚀 Launch the Tool** – the main window appears.

---

> ⚠️ **Important: Official Distribution Notice**
>
> We distribute our software **only through MediaFire**.  
> If the download link leads to **any other file-sharing service**, please **do not download it** — it may be an unofficial or modified copy.  
> For your safety, always use the official release.

---

<div align="center">

### 💙 Prepared by the Respocket Team

**This release was carefully prepared by the Respocket Team** — with attention to every detail, a focus on stability, and respect for our users.  
Thank you for choosing our software. Download only official versions and stay with us!
</div>


---

<p align="center">
  <img src="img/binary-wave-logo.svg" width="128" height="128" alt="Riverse Logo">
</p>

# Riverse

**Personal memory engine for AI — extracts, ages, and resolves your memories from every conversation. Runs locally. Works with any LLM.**

## Quick Start

```bash
mkdir jkriver && cd jkriver
## What's New (May 2026)

### Family multi-user mode

JKRiver now supports multiple family members on a single deployment, each with their own isolated chat history, profile, memory, and finance/health data — sharing one Postgres database. Set up via **System → 家庭成员**:

- **Accounts** — `accounts` table maps an internal name (e.g. `wife`) to a numeric `owner_id`. Every business row (observations, profile, memory, finance, etc.) is namespaced by this id.
- **Devices** — `access_tokens` table stores per-device session tokens (SHA-256 hashed). Each family member can have multiple devices (their phone, your iPad, etc.).
- **Invite flow** — admin creates a one-time invite URL (with optional QR code) in the System page. Family member opens it on their device → names the device → cookie is set → logged in. Admin approval optional via `family.require_admin_approval` in settings.yaml.
- **IM mappings** — `channel_identities` maps Telegram/Discord user_id → owner_id, so messages from your wife's Telegram get routed to her account, not yours.
- **Per-owner sleep** — the sleep pipeline now loops over each owner with unprocessed conversations, so everyone's memories get extracted into their own profile without cross-contamination.
- **Per-owner token usage** — LLM API spend is tracked per owner so you can see who used how many tokens.

### UI improvements

- **Centered "zero-state" chat** — fresh chat sessions show a Gemini-style centered input with a soft blue radial glow, instead of an empty bottom-anchored area.
- **Gemini-style send button** — neutral pill that turns blue when the input has content, with the Material `send` icon. Stop button still red when a response is streaming.
- **Server-side i18n** — language is now rendered on the server (driven by a `jk_lang` cookie), so navigation between pages no longer flashes English text before client-side JS swaps it.
- **No-flicker first paint** — sidebar collapse state, zero-state mode, and theme (light/dark) are all applied via a synchronous `<head>` script before the first paint.

### Schema migrations

12 SQL migrations under `migrations/` cover the multi-owner roll-out: `005_multi_owner.sql` adds `owner_id` columns to 27 business tables (default 1 for existing rows); 006-007 fix UNIQUE constraints; 008 drops the legacy `hypotheses` table (functionality merged into `user_profile.layer`); 009 hashes device tokens and adds device metadata; 010-012 cover geoip, admin approval, and clean-up. Migrations are idempotent and run automatically at startup.

---

## Memory Engine

After each conversation, Riverse runs an offline consolidation pipeline (Sleep) that builds a structured personal profile:

- **Multi-type extraction** — facts, relationships, and time-bounded events are each tracked separately with their own lifecycle
- **Confidence progression** — facts start as `suspected`, get promoted to `confirmed` then `established` through multi-turn verification
- **Time decay** — each fact carries a `decay_days` TTL; stale facts expire automatically without manual cleanup
- **Invalidation** — when a fact changes, the old record is closed with an `end_time` and superseded by the new one; the full history is preserved
- **Contradiction resolution** — conflicting facts are detected and resolved through LLM arbitration
- **Evidence chains** — every fact links back to the conversations that produced it
- **Knowledge graph** — facts connect to each other through typed edges (causal, temporal, hierarchical)

All data lives in a local PostgreSQL database. Nothing leaves your machine.

### The Sleep Pipeline — 14 Steps

The entire pipeline runs atomically inside a single database transaction. If any step fails, everything rolls back.

| Phase | Step | What it does |
|-------|------|-------------|
| **Extract** | 1. Load initial | Load existing profile and life trajectory |
| | 2. Extract sessions | LLM extracts observations, tags, relationships, and events from each unprocessed conversation |
| **Analyze** | 3. Analyze behavior | LLM infers behavioral patterns from observations (e.g. "sends messages late at night" → "night owl"); generates clarification strategies |
| | 4. Classify & integrate | LLM classifies each observation as `support`, `contradict`, `evidence_against`, or `new` relative to existing facts; integrates results into the profile |
| | 5. Cross-verify | Suspected facts with `stated` source + mention count ≥ 2 auto-confirm; remaining suspected facts undergo LLM cross-verification with timeline and conversation history |
| | 6. Resolve disputes | LLM arbitrates contradicting fact pairs (supersede chains) — accept new or reject new |
| **Maintain** | 7. Extract edges | Build knowledge graph edges between affected facts |
| | 8. Expire facts | Close facts past their `expires_at` date; generate verification strategies for next conversation |
| | 9. Maturity decay | Adjust `decay_days` based on fact age and evidence count — long-standing, well-evidenced facts live longer (up to 2 years) |
| **Output** | 10. User model | LLM analyzes communication style dimensions from conversations |
| | 11. Trajectory | Update life-phase trajectory when significant changes are detected |
| | 12. Consolidate | Deduplicate the profile |
| | 13. Snapshot | Pre-compile a memory snapshot (profile + model + events + relationships + knowledge graph) for fast context injection |
| | 14. Finalize | Mark conversations as processed |

After the transaction, non-critical post-processing runs: vector embedding and memory clustering.

### Algorithm-First Design

Riverse's memory pipeline is architecturally designed beyond what current general-purpose LLMs can fully deliver. The 14-step Sleep consolidation requires precise structured judgment at each stage — observation extraction, fact classification, cross-verification, contradiction resolution — and cascading errors from imprecise LLM outputs are currently the primary accuracy bottleneck, not the algorithm itself.

No LLM today is purpose-trained for personal memory consolidation. The ideal path would be a dedicated memory LLM optimized for structured profile extraction and multi-fact reasoning. The author has a clear design for what that model should look like, but training it requires compute and data resources beyond what an individual can access.

## REST API

Query memory from any external system, agent, or LLM:

| Endpoint | Description |
|----------|-------------|
| `GET /profile` | Current confirmed profile (category, field, value) |
| `GET /hypotheses` | Full profile with confidence levels and status |
| `POST /chat` | Send a message; response uses full memory context |
| `POST /sleep` | Trigger memory consolidation manually |
| `GET /health` | Service health |

Authentication: `X-Device-Token: <token>` header on every request.

---

## Why Not RAG?

| | RAG / Existing AI Memory | Riverse |
|---|---|---|
| **Retrieval** | Vector similarity — finds text that "looks similar" | Profile weighting — ranked by relevance to *you* |
| **Timeline** | No timeline — 3 years ago and yesterday weigh the same | Temporal evolution — facts have momentum and decay |
| **Reasoning** | No causal inference — facts stay as isolated fragments | Causal chains — connects related facts automatically |
| **Confidence** | All facts have equal weight | suspected → confirmed → established |
| **Invalidation** | No mechanism — old facts persist forever | Facts expire, get superseded, or are rejected |
| **Data ownership** | Cloud-dependent, platform-owned | Local-first — your device, your data |

---

## Demo

The demo includes 20 casual conversations with a fictional character. From raw chat history:

## Built-in Agent

Riverse ships with a personal AI agent that consumes the memory engine:

- **Multi-channel** — Web dashboard, Telegram, Discord, REST API, CLI
- **Multi-modal** — Text, voice, images, files
- **Tools** — Web search, finance tracking, health sync (Withings), TTS; toggle any tool in the System page
- **YAML Skills** — Custom behaviors triggered by keyword or cron schedule
- **Task Agent** — Delegate multi-step tasks to an autonomous sub-agent; preview the plan before it executes

## From Source

```bash
# edit settings.yaml: set database.user and openai.api_key
python scripts/start_local.py
```

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Python 3.10+, PostgreSQL 16+ |
| Local LLM | Ollama (any compatible model) |
| Cloud LLM | Any OpenAI-compatible API (OpenAI, DeepSeek, Groq, and more) |
## Security Notice

Riverse is designed as a **single-user, local-first** application. The Web Dashboard is protected by the access token generated on first startup. The REST API (`port 8400`) has no authentication — do not expose it to the public internet. If you need remote access, use a reverse proxy (e.g. Nginx, Caddy) or an SSH tunnel.

---

## License

| Use Case | License |
|---|---|


---

# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest `main` | Yes |
| Older commits | No |

## Reporting a Vulnerability

**Please do NOT open a public issue for security vulnerabilities.**

Email **mailwangjk@gmail.com** with:

1. Description of the vulnerability
2. Steps to reproduce
3. Impact assessment (if known)

### Response Timeline

- **Acknowledgement:** within 72 hours
- **Status update:** within 7 days
- **Fix or mitigation:** as soon as reasonably possible

## Scope

### In Scope

- SQL injection or query manipulation
- Path traversal (file read/write outside intended directories)
- Shell command injection via `shell_exec` or similar
- Unintended data exposure (profile data, credentials, API keys)
- Authentication or authorization bypass

### Out of Scope

- Vulnerabilities in third-party dependencies (report upstream)
- Denial of service attacks
- Physical access attacks
- Social engineering

## Disclosure

We follow coordinated disclosure. We will credit reporters in the changelog unless anonymity is requested.


---

# Contributing to Riverse

Thank you for your interest in contributing! This guide will help you get started.

## Development Setup

```bash
# Edit settings.yaml with your database credentials
```

## Running Tests

| Test file | What it covers | Requirements |
|---|---|---|
| `tests/test_imports.py` | All packages import correctly | None |
| `tests/test_unit.py` | Pure unit tests (no I/O) | None |
| `tests/test_db.py` | Database connection and schema | PostgreSQL |
| `tests/test_storage.py` | Storage layer integration | PostgreSQL |
| `tests/test_sleep_pipeline.py` | Sleep pipeline steps | PostgreSQL (integration) |
| `tests/test_demo_pipeline.py` | End-to-end pipeline | PostgreSQL + LLM |

### Quick Check (no database needed)

```bash
python tests/test_imports.py
python tests/test_unit.py
```

These two must pass before submitting a PR.

## Code Style

Follow the project's `.editorconfig`:

- **Python:** 4-space indent, UTF-8, LF line endings
- **YAML / JSON / Markdown:** 2-space indent
- **HTML:** 2-space indent

Keep code consistent with the existing style in each file.

## Pull Request Process

1. **Fork** the repository and create a feature branch from `main`
2. **Write** your changes, keeping commits focused
3. **Test** — at minimum, run `test_imports.py` and `test_unit.py`
4. **Submit** a PR against `main` with a clear description of what and why

### PR Checklist

- [ ] Code follows existing style (`.editorconfig`)
- [ ] `test_imports.py` passes
- [ ] `test_unit.py` passes
- [ ] New features include tests where applicable
- [ ] No new warnings introduced


---

Riverse — Dual License

Copyright (c) 2025 Riverse. All rights reserved.


1. Open Source License — AGPL-3.0

This software is licensed under the GNU Affero General Public License v3.0.
You may use, modify, and distribute this software under the terms of AGPL-3.0,
provided that:

  - Any modified version must also be released under AGPL-3.0
  - If you run a modified version as a network service, you must make the
    complete source code available to all users of that service
