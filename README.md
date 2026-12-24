# Daniel Ciafro

I build **Python tools and AI automations** for documents, email and back-office work. The program does the repetitive part, a person approves what matters.

Founder of [Leviathan Solutions](https://leviathansolutions.it). Based in the Rome area, working remotely. I code with AI agents, then check and test what they write.

**1st place out of 54** at Find the Gap, the international AI hackathon by We The Flywheel, where I'm now a Venture Partner. I also designed and built on my own a management system for restaurants: orders at the table, kitchen, receipt.

> **Open to freelance work and contracts** → danielinociafro@gmail.com

---

## Start here: Python

| Project | What it does | Proof |
|---|---|---|
| **[Bolle e fatture](https://github.com/Daniel5569/bolle-e-fatture)** (Italian) | Compares order, delivery note and invoice, says what doesn't match and by how many euros | Found all 18 planted errors in a 26-case test. 212 automated tests |
| **[Elenco dalla posta](https://github.com/Daniel5569/elenco-dalla-posta)** (Italian) | Reads a mailbox in read-only mode: who is waiting for an answer, which documents are missing | Tested on two sample mailboxes of 60 emails each. 103 automated tests |
| **[Financial data search](https://github.com/Daniel5569/aircfo-rag-demo)** · [live demo](https://aircfo-rag-demo.vercel.app) | Ask why a cost went up, get the transactions behind it. Works from Claude through MCP | Live page you can try now |
| **[spendcap](https://github.com/Daniel5569/spendcap)** | Stops an AI agent when its dollar budget is gone | No dependencies. 19 automated tests |

The first two run in three commands, no keys needed.

**Python · FastAPI · Pydantic · SQLite · PostgreSQL · MCP · LangGraph · pytest**

## Also: .NET

**[Casework Platform](https://github.com/Daniel5569/aspnetcore-casework-platform)**: back-end for a public office's digital desk. A clerk opens a case, the office reviews and closes it, every change is recorded. 43 unit tests, plus integration tests on a real SQL Server in CI.

---

## Pipelines with a queue and a database

| Project | What it does |
|---|---|
| [Document pipeline](https://github.com/Daniel5569/multichannel-document-intelligence-platform) | Queue, rule-based extraction of five labelled fields, database, recovery of stuck jobs. 24 automated tests |
| [Text-to-SQL safety steps](https://github.com/Daniel5569/text-to-sql-proactive-data-analyst-engine) | SQL validator, read-only execution, audit |
| [Agent job queue](https://github.com/Daniel5569/stateful-agentic-sandbox-orchestrator) | Command checks, queue, file sync, event log |
| [Supplier golden record](https://github.com/Daniel5569/supplier-golden-record-engine) (Italian) | Merges duplicate suppliers and sends doubtful fields to a person |

Each one has a Docker Compose file to run it locally.

## Interfaces and small tools

- [Ops Workflow Automation](https://github.com/Daniel5569/ops-workflow-automation-platform) · [live demo](https://ops-workflow-automation-platform.vercel.app): one queue for supplier approvals, escalations and invoice exceptions. Fixed rules suggest, a person decides
- [LLM evaluation dashboard](https://github.com/Daniel5569/llm-evaluation-observability-platform): screen and scoring rules
- [Compliance evidence console](https://github.com/Daniel5569/security-compliance-evidence-automation): evidence review and a hash-linked audit log
- [Support reply control](https://github.com/Daniel5569/support-knowledge-agent-control-plane): rules that decide when a person must approve a reply
- [CRM approval flow](https://github.com/Daniel5569/revenue-ops-agent-workflow): risk tiers and approvals
- [time-to-budget](https://github.com/Daniel5569/time-to-budget): time saved is not a budget cut, a one-page calculator

---

Projects run on sample data; each README has the numbers and the limits.

Email: danielinociafro@gmail.com · GitHub: [Daniel5569](https://github.com/Daniel5569)
