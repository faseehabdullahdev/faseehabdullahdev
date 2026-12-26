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

![Featured engineering projects: mcp-cage, mcp-lock, mcp-auth, ghl-snapshot-validator](assets/featured-projects.svg?v=d856e6e2)

[mcp-cage](https://github.com/faseehabdullahdev/mcp-cage) · [mcp-lock](https://github.com/faseehabdullahdev/mcp-lock) · [mcp-auth](https://github.com/faseehabdullahdev/mcp-auth) · [ghl-snapshot-validator](https://github.com/faseehabdullahdev/ghl-snapshot-validator)

_Ranking: recency, stars/forks, description, tests, CI, Docker, releases, documentation, and repository size. Ties break by stars, then most recent push._

<details>
<summary>Project details</summary>

- **[mcp-cage](https://github.com/faseehabdullahdev/mcp-cage)** — Hardened MCP stdio container sandbox and anti-SSRF/DNS-rebinding egress firewall in Python and Docker.
- **[mcp-lock](https://github.com/faseehabdullahdev/mcp-lock)** — Cryptographic schema-pinning reverse proxy for MCP Streamable HTTP servers — blocks mid-session tool rug pulls and schema drift.
- **[mcp-auth](https://github.com/faseehabdullahdev/mcp-auth)** — No repository description provided.
- **[ghl-snapshot-validator](https://github.com/faseehabdullahdev/ghl-snapshot-validator)** — A CLI that audits GoHighLevel sub-account configuration against a canonical blueprint, detects drift across fields, pipelines, and workflows, and can auto-fix missing resources.

</details>

<!-- featured-projects:end -->

<details>
<summary>Repository index</summary>

<!-- project-index:start -->

| Repository | Focus | Stack | Updated |
| :--- | :--- | :--- | :--- |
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

- **2026-12-26** · [mcp-auth](https://github.com/faseehabdullahdev/mcp-auth) · feat: initial release of mcp-auth capability broker and RFC 7009 kill-switch ([`9e4a5ad`](https://github.com/faseehabdullahdev/mcp-auth/commit/9e4a5ad399334b7cd402213da39e599566639c90))
- **2026-12-17** · [mcp-cage](https://github.com/faseehabdullahdev/mcp-cage) · feat: initial v0.1.0 release of mcp-cage ([`c70f5f2`](https://github.com/faseehabdullahdev/mcp-cage/commit/c70f5f23f3710ad68d0306a4cf582abaecfbbe9d))
- **2026-12-09** · [mcp-lock](https://github.com/faseehabdullahdev/mcp-lock) · feat: initial v0.1.0 release of mcp-lock cryptographic schema-pinning proxy ([`40ae171`](https://github.com/faseehabdullahdev/mcp-lock/commit/40ae17130863ec41b870b66d06fd094d41aeac57))
- **2026-11-13** · [ghl-snapshot-validator](https://github.com/faseehabdullahdev/ghl-snapshot-validator) · Complete GoHighLevel snapshot configuration validator CLI with multi-location batch audit and auto-fix ([`0d3437f`](https://github.com/faseehabdullahdev/ghl-snapshot-validator/commit/0d3437fea73a6f74e566fe5d709c49df64d97e8d))
- **2026-11-13** · [ghl-lead-scoring-service](https://github.com/faseehabdullahdev/ghl-lead-scoring-service) · feat: add inactivity time-decay, webhook idempotency, and speed-to-lead task creation ([`4263aaa`](https://github.com/faseehabdullahdev/ghl-lead-scoring-service/commit/4263aaabe4786719f9240ca9ba1e6b114c7349d4))
- **2026-11-13** · [ghl-lead-scoring-service](https://github.com/faseehabdullahdev/ghl-lead-scoring-service) · Complete GoHighLevel serverless lead scoring microservice ([`3b41206`](https://github.com/faseehabdullahdev/ghl-lead-scoring-service/commit/3b412060d8289a8f310531d8a09df4ea0ce3d299))

<!-- recent-activity:end -->

---

## Latest releases

<!-- latest-releases:start -->

_No published releases across public repositories yet. Tagged releases will appear here automatically._

<!-- latest-releases:end -->

---

## Repository signals

<!-- repository-signals:start -->

![Repository signals: 11 public repositories; test suites detected in 7; CI workflows detected in 4; 0 repositories with published releases.](assets/repository-signals.svg?v=6809dba1)

<details>
<summary>Raw signal values</summary>

| Signal | Value |
| :--- | :--- |
| Public repositories | **11** |
| Primary languages | Python ×7 · HTML ×2 · JavaScript ×1 · TypeScript ×1 |
| Top 3 languages by bytes | Python 86% · JavaScript 6% · TypeScript 4% |
| Test suites detected | **7** of 11 |
| CI workflows detected | **4** of 11 |
| Repositories with releases | **0** |
| Latest public commit | **2026-12-26** |

_Excludes this profile repository. Signals are derived from default branches._

</details>

<!-- repository-signals:end -->

---

## Commit activity

<!-- commit-activity:start -->

![Public commit activity over the last 12 weeks](assets/commit-activity.svg?v=517e785e)

_Public commits on default branches, 2026-10-04 through 2026-12-26 (11 commits; source: repository statistics)._

<!-- commit-activity:end -->

---

## Contact

GitHub: [@faseehabdullah57-blip](https://github.com/faseehabdullah57-blip)

Open to engineering collaborations on AI systems, CRM automation, and backend infrastructure.
The most reliable way to reach me is through a GitHub issue or discussion on the relevant repository.

---

*Build systems that solve real problems. Make them reliable. Keep them maintainable.*
