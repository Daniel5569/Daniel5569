# Daniel Ciafro

I build **Python tools and AI automations** for documents, email and back-office work. The program does the repetitive part, a person approves what matters.

Founder of [Leviathan Solutions](https://leviathansolutions.it). Based in the Rome area, working remotely. I code with AI agents, then check and test what they write.

Everything here is a demo or a small tool made with invented data. Each README says what works and what doesn't.

> **Open to freelance work and contracts** → danielinociafro@gmail.com

---

## Start here: Python

| Project | What it does | Proof |
|---|---|---|
| **[Bolle e fatture](https://github.com/Daniel5569/bolle-e-fatture)** (Italian) | Compares order, delivery note and invoice, says what doesn't match and by how many euros | 18 errors found out of 18 on 26 invented cases, 11 false alarms. 212 tests |
| **[Elenco dalla posta](https://github.com/Daniel5569/elenco-dalla-posta)** (Italian) | Reads a mailbox in read-only mode: who is waiting for an answer, which documents are missing | Two invented mailboxes, 60 emails each. 103 tests |
| **[Financial data search](https://github.com/Daniel5569/aircfo-rag-demo)** · [live demo](https://aircfo-rag-demo.vercel.app) | Ask why a cost went up, get the transactions behind it. Works from Claude through MCP | The live page runs without a model. No tests yet |
| **[spendcap](https://github.com/Daniel5569/spendcap)** | Stops an AI agent when its dollar budget is gone | No dependencies. 19 tests |

The first two run in three commands, no keys needed.

**Python · FastAPI · Pydantic · SQLite · PostgreSQL · MCP · LangGraph · pytest**

## Also: .NET

**[Casework Platform](https://github.com/Daniel5569/aspnetcore-casework-platform)**: back-end for a public office's digital desk. A citizen files a case, the office reviews and closes it, every change is recorded. 43 unit tests, plus integration tests on a real SQL Server in CI.

---

## Pipelines with a queue and a database

| Project | What works | What it is not |
|---|---|---|
| [Document pipeline](https://github.com/Daniel5569/multichannel-document-intelligence-platform) | Queue, extraction of five labelled fields from text, database, recovery of stuck jobs | No AI, no OCR |
| [Text-to-SQL safety steps](https://github.com/Daniel5569/text-to-sql-proactive-data-analyst-engine) | SQL validator, read-only execution, audit | Two known questions, no AI |
| [Agent job queue](https://github.com/Daniel5569/stateful-agentic-sandbox-orchestrator) | Command checks, queue, file sync, event log | Not a secure sandbox |
| [Supplier golden record](https://github.com/Daniel5569/supplier-golden-record-engine) (Italian) | Duplicate suppliers merged; doubtful fields go to a person. Claude is optional | Few tests so far |

Each one has a Docker Compose file to run it locally.

## Interface demos and small tools

- [Ops Workflow Automation](https://github.com/Daniel5569/ops-workflow-automation-platform) · [live demo](https://ops-workflow-automation-platform.vercel.app): one queue for supplier approvals, escalations and invoice exceptions. Fixed rules suggest, a person decides
- [LLM evaluation dashboard](https://github.com/Daniel5569/llm-evaluation-observability-platform): screen and scoring rules, sample data
- [Compliance evidence console](https://github.com/Daniel5569/security-compliance-evidence-automation): evidence review and a hash-linked audit log
- [Support reply control](https://github.com/Daniel5569/support-knowledge-agent-control-plane): rules that decide when a person must approve a reply
- [CRM approval flow](https://github.com/Daniel5569/revenue-ops-agent-workflow): risk tiers and approvals, in memory
- [time-to-budget](https://github.com/Daniel5569/time-to-budget): time saved is not a budget cut, a one-page calculator

---

Email: danielinociafro@gmail.com · GitHub: [Daniel5569](https://github.com/Daniel5569)
