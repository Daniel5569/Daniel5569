# Daniel Ciafro

Freelance developer. I build automations for documents, orders and back-office work, where the program does the repetitive part and a person approves what matters.

Everything here is a demo or a small tool made with invented data. Each README says what works, what is simulated, and what is missing.

> **Open to freelance work and contracts.** → danielinociafro@gmail.com

---

## Start here

### [Bolle e fatture](https://github.com/Daniel5569/bolle-e-fatture) (Italian)
Reads an order, a delivery note and an invoice, says what doesn't match and by how many euros, and prepares the email to the supplier. A person decides.
On 26 invented cases it found 18 errors out of 18, with 11 false alarms. Runs in three commands, no keys needed.
**Python · FastAPI · SQLite**

### [Elenco dalla posta](https://github.com/Daniel5569/elenco-dalla-posta) (Italian)
Reads a mailbox in read-only mode: who is waiting for an answer, for how long, and which documents each client still has to send. Tested only on invented mailboxes.
**Python · IMAP**

### [Casework Platform](https://github.com/Daniel5569/aspnetcore-casework-platform)
Back-end for a public office's digital desk: a citizen files a case, the office reviews and closes it, and every change is recorded.
43 unit tests, plus integration tests on a real SQL Server that run in CI.
**.NET 9 · SQL Server · Keycloak · Docker**

### [Financial data search with MCP](https://github.com/Daniel5569/aircfo-rag-demo) · [live demo](https://aircfo-rag-demo.vercel.app)
Ask why a cost went up and get the transactions behind it. The tools work from Claude through MCP; the live page runs without a model and picks the tool by keyword. The first request can take about a minute.
**Python · FastAPI · MCP · React**

### [Ops Workflow Automation](https://github.com/Daniel5569/ops-workflow-automation-platform) · [live demo](https://ops-workflow-automation-platform.vercel.app)
One queue for supplier approvals, customer escalations and invoice exceptions. Fixed rules suggest, a person decides. No AI model.
**Next.js · Prisma · PostgreSQL · Python · Redis Streams**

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

- [LLM evaluation dashboard](https://github.com/Daniel5569/llm-evaluation-observability-platform): screen and scoring rules, sample data
- [Compliance evidence console](https://github.com/Daniel5569/security-compliance-evidence-automation): evidence review and a hash-linked audit log
- [Support reply control](https://github.com/Daniel5569/support-knowledge-agent-control-plane): rules that decide when a person must approve a reply
- [CRM approval flow](https://github.com/Daniel5569/revenue-ops-agent-workflow): risk tiers and approvals, in memory
- [spendcap](https://github.com/Daniel5569/spendcap): a spending limit for programs that call AI models (Python, 19 tests)
- [time-to-budget](https://github.com/Daniel5569/time-to-budget): time saved is not a budget cut, a one-page calculator

---

Email: danielinociafro@gmail.com · GitHub: [Daniel5569](https://github.com/Daniel5569)
