<p align="center">
  <img src="assets/hero.svg" alt="Faseeh Abdullah — AI Systems Engineer, Automation Architect, Backend Developer. I build reliable systems where CRM data, webhooks, and APIs meet." width="100%">
</p>

<p align="center">
  <a href="#selected-engineering-work">Work</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#repository-signals">Signals</a> ·
  <a href="#contact">Contact</a>
</p>

I build backend systems that make business operations legible: event-driven integrations,
reliable data pipelines, and AI-assisted workflows. My work sits where CRM data,
webhooks, and APIs meet.

Currently building a GoHighLevel integration suite — webhook ingestion, lead scoring,
data migration, and configuration QA.

---

## Operating principles

I optimize for systems that can be operated, not just demonstrated.

- **Explicit contracts.** Validate at the boundary. Make failure modes visible.
- **Idempotency by default.** Webhooks retry, imports rerun, people double-click.
- **Observability over silence.** Correlation IDs and structured logs are part of the interface.
- **Boring reliability.** Backoff, dead-letter queues, and row-level error reports beat clever failure handling.

---

## Engineering focus

| Area | What I work on |
| :--- | :--- |
| **AI systems** | Applied LLM integration, tool calling, and AI-assisted qualification workflows |
| **Automation** | Webhook pipelines, event-driven processing, retries, dead-letter queues |
| **Backend** | Python/FastAPI and Node/Express services with typed boundaries and tests |
| **CRM infrastructure** | GoHighLevel API v2, configuration drift detection, migration and validation |

---

## Technical range

![Technology stack: Python; FastAPI and Pydantic; Node.js and Express; GoHighLevel API v2; AWS Lambda; Docker; GitHub Actions; testing with retries and idempotency](assets/tech-stack.svg)

**Languages** Python · JavaScript · TypeScript

**Backend & APIs** FastAPI · Pydantic · Node.js · Express · REST APIs

**Integration & data** Webhooks · CSV/ETL pipelines · GoHighLevel API v2

**Runtime & delivery** AWS Lambda · Serverless Framework · Docker · GitHub Actions

**Engineering practice** Unit tests · retry/backoff · idempotency · structured logging · configuration-as-code

---

## Selected engineering work

<!-- featured-projects:start -->

![Featured engineering projects: agent-loop-guard, mcp-lock, mcp-cage, webhook-drift-guard](assets/featured-projects.svg?v=e656c6e0)

[agent-loop-guard](https://github.com/faseehabdullahdev/agent-loop-guard) · [mcp-lock](https://github.com/faseehabdullahdev/mcp-lock) · [mcp-cage](https://github.com/faseehabdullahdev/mcp-cage) · [webhook-drift-guard](https://github.com/faseehabdullahdev/webhook-drift-guard)

_Ranking: recency, stars/forks, description, tests, CI, Docker, releases, documentation, and repository size. Ties break by stars, then most recent push._

<details>
<summary>Project details</summary>

- **[agent-loop-guard](https://github.com/faseehabdullahdev/agent-loop-guard)** — Local-first circuit breaker & cost ceiling proxy for runaway AI agent tool loops. Stops MCP & OpenAI infinite retries in &lt;10ms before API credits burn.
- **[mcp-lock](https://github.com/faseehabdullahdev/mcp-lock)** — Cryptographic schema-pinning reverse proxy for MCP Streamable HTTP servers — blocks mid-session tool rug pulls and schema drift.
- **[mcp-cage](https://github.com/faseehabdullahdev/mcp-cage)** — Hardened Streamable HTTP gateway, ephemeral Docker sandbox (internal: true, cap\_drop=ALL, read\_only), and anti-SSRF / anti-DNS-rebinding egress proxy for untrusted Model Context Protocol (MCP) servers.
- **[webhook-drift-guard](https://github.com/faseehabdullahdev/webhook-drift-guard)** — Open-source webhook schema drift detector, dead-pipeline heartbeat monitor, and payload guard proxy for AI agents. Catches breaking JSON changes (&lt;5ms) and silent webhooks before they poison downstream workflows

</details>

<!-- featured-projects:end -->

<details>
<summary>Repository index</summary>

<!-- project-index:start -->

| Repository | Focus | Stack | Updated |
| :--- | :--- | :--- | :--- |
| [callgate-ai](https://github.com/faseehabdullahdev/callgate-ai) | Deterministic TCPA, DNC & local-timezone compliance middleware + PII scrubber for AI voice & SMS agents. Millisecond pre-call gates (quiet hours, D... | Python | 2026-12-26 |
| [mcp-auth](https://github.com/faseehabdullahdev/mcp-auth) | Per-call capability broker, least-privilege argument policy engine, and instant RFC 7009 token revocation kill-switch for MCP (Model Context Protoc... | Python | 2026-12-26 |
| [ghl-snapshot-validator](https://github.com/faseehabdullahdev/ghl-snapshot-validator) | A CLI that audits GoHighLevel sub-account configuration against a canonical blueprint, detects drift across fields, pipelines, and workflows, and c... | Python | 2026-11-13 |
| [ghl-webhook-processor.](https://github.com/faseehabdullahdev/ghl-webhook-processor.) | An Express service that authenticates and normalizes GoHighLevel webhooks, acknowledges fast, then forwards events with retries, a dead-letter queu... | JavaScript | 2026-11-13 |
| [ghl-data-migration-tool](https://github.com/faseehabdullahdev/ghl-data-migration-tool) | A config-driven migration pipeline that maps legacy CSV exports, validates contacts, opportunities, and notes, and loads them into GoHighLevel API... | Python | 2026-11-13 |
| [ghl-lead-scoring-service](https://github.com/faseehabdullahdev/ghl-lead-scoring-service) | A serverless, event-driven lead scoring engine with configurable rules, inactivity decay, webhook idempotency, and speed-to-lead task creation. | Python | 2026-11-13 |
| [leadflow-crm](https://github.com/faseehabdullahdev/leadflow-crm) | A FastAPI foundation for an AI-assisted CRM: API scaffolding for lead capture, qualification, and follow-up workflows. Early-stage. | Python | 2026-11-10 |
| [pddg-cybersecurity](https://github.com/faseehabdullahdev/pddg-cybersecurity) | A TypeScript content and site build for Pinnacle Digital Defense Group, a cybersecurity services brand. | TypeScript | 2026-07-16 |
| [Ai-checker](https://github.com/faseehabdullahdev/Ai-checker) | A static HTML/CSS/JavaScript portfolio site for Faseeh Digital's SEO, social media, and advertising services. | HTML | 2026-03-31 |
| [fadigital.github.io](https://github.com/faseehabdullahdev/fadigital.github.io) | A single-page GitHub Pages site for Faseeh Digital's services. | HTML | 2025-08-21 |

<!-- project-index:end -->

</details>

---

## Architecture

The public repositories document four integration paths and one shared reliability model.

![Integration architecture: GoHighLevel webhook processing with DLQ and replay, Lambda lead scoring, CSV data migration, and snapshot configuration QA](assets/architecture.svg)

![Webhook reliability model: fast acknowledgement, signature authentication, idempotent processing, retry with backoff, dead-letter queue, and replay](assets/reliability-flow.svg)

- **Webhook processing** — authenticate, normalize, retry, dead-letter, replay
- **Lead scoring** — API Gateway → Lambda rules → score/decay → GHL API
- **Data migration** — CSV → validate/map → dedupe → GHL API → row-level errors
- **Configuration QA** — blueprint → validator → drift checks → auto-fix → QA report

Each path is designed around the same failure boundaries: authenticated ingress, idempotent
processing, bounded retries, and an auditable recovery path.

---

## Current focus

- hardening webhook ingestion with idempotency, retry/backoff, and replay
- detecting sub-account configuration drift before client onboarding
- validating and migrating CRM records without silent data loss
- exploring AI-assisted lead qualification in [LeadFlow CRM](https://github.com/faseehabdullah57-blip/leadflow-crm) (early-stage)

The common thread is failure handling: what happens when a webhook arrives twice, a CSV
row is malformed, or a client's configuration silently changes.

---

## Recent activity

<!-- recent-activity:start -->

- **2026-12-27** · [agent-loop-guard](https://github.com/faseehabdullahdev/agent-loop-guard) · feat: initial v0.1.0 release of agent-loop-guard ([`02d2b9a`](https://github.com/faseehabdullahdev/agent-loop-guard/commit/02d2b9a10e44305a86ebae5268bc8676103ee89f))
- **2026-12-26** · [mcp-lock](https://github.com/faseehabdullahdev/mcp-lock) · docs: redesign README with hero assets, badges, and contributor guide ([`0b36af4`](https://github.com/faseehabdullahdev/mcp-lock/commit/0b36af47a0e75e2e3b22187bf628b1d37bc5e9b9))
- **2026-12-26** · [mcp-cage](https://github.com/faseehabdullahdev/mcp-cage) · docs: upgrade README to launch standard with SVG branding and contributing guide ([`794bd61`](https://github.com/faseehabdullahdev/mcp-cage/commit/794bd616c2200a79b5a33be87e884de53dc80030))
- **2026-12-26** · [webhook-drift-guard](https://github.com/faseehabdullahdev/webhook-drift-guard) · feat: initial release of webhook-drift-guard v0.1.0 ([`690e8cb`](https://github.com/faseehabdullahdev/webhook-drift-guard/commit/690e8cb0bc0cf34760331501082c7a5df0e2ed6b))
- **2026-12-26** · [callgate-ai](https://github.com/faseehabdullahdev/callgate-ai) · feat: callgate-ai v0.1.0 - deterministic TCPA/DNC/PII compliance middleware ([`dda62cb`](https://github.com/faseehabdullahdev/callgate-ai/commit/dda62cb94f21ce6f7d2686527b6792293ce46f43))
- **2026-12-26** · [callgate-ai](https://github.com/faseehabdullahdev/callgate-ai) · Initial commit ([`5df1a30`](https://github.com/faseehabdullahdev/callgate-ai/commit/5df1a30b2c30e3c937038e933d8b669f1df49fd9))

<!-- recent-activity:end -->

---

## Latest releases

<!-- latest-releases:start -->

_No published releases across public repositories yet. Tagged releases will appear here automatically._

<!-- latest-releases:end -->

---

## Repository signals

<!-- repository-signals:start -->

![Repository signals: 14 public repositories; test suites detected in 10; CI workflows detected in 7; 0 repositories with published releases.](assets/repository-signals.svg?v=28230e46)

<details>
<summary>Raw signal values</summary>

| Signal | Value |
| :--- | :--- |
| Public repositories | **14** |
| Primary languages | Python ×10 · HTML ×2 · JavaScript ×1 · TypeScript ×1 |
| Top 3 languages by bytes | Python 90% · JavaScript 4% · TypeScript 3% |
| Test suites detected | **10** of 14 |
| CI workflows detected | **7** of 14 |
| Repositories with releases | **0** |
| Latest public commit | **2026-12-27** |

_Excludes this profile repository. Signals are derived from default branches._

</details>

<!-- repository-signals:end -->

---

## Commit activity

<!-- commit-activity:start -->

![Public commit activity over the last 12 weeks](assets/commit-activity.svg?v=e6536cc1)

_Public commits on default branches, 2026-10-11 through 2027-01-02 (17 commits; source: repository statistics + recent commit history)._

<!-- commit-activity:end -->

---

## Contact

GitHub: [@faseehabdullah57-blip](https://github.com/faseehabdullah57-blip)

Open to engineering collaborations on AI systems, CRM automation, and backend infrastructure.
The most reliable way to reach me is through a GitHub issue or discussion on the relevant repository.

---

*Build systems that solve real problems. Make them reliable. Keep them maintainable.*
