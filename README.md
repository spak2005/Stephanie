<div align="center">

# Stephanie

**An AI transaction coordinator for Texas home sales. Forward her the contract and she runs the file, by email.**

![Next.js](https://img.shields.io/badge/Next.js-15-111?logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-Sonnet_4.6-d97757) ![Inngest](https://img.shields.io/badge/Inngest-durable_jobs-111) ![Postgres](https://img.shields.io/badge/Neon-Postgres-00e599?logo=postgresql&logoColor=white) ![AgentMail](https://img.shields.io/badge/AgentMail-inbox-2f5d4a)

[**stephanietc.vercel.app**](https://stephanietc.vercel.app)

<a href="https://stephanietc.vercel.app"><img src="docs/media/landing-hero.jpg" width="100%" alt="Stephanie landing page: Meet Stephanie, your transaction coordinator. Send her the contract. She takes it from there. You stay with your clients."/></a>

</div>

Between an accepted offer and closing, a residential deal runs on dozens of dates and documents spread across a buyer, a seller, two agents, a title company and a lender. Transaction coordinators keep it moving, and they cost $250 to $500 a file. Stephanie does that job. Each realtor gets their own Stephanie with her own email address. There is no dashboard to learn: the realtor forwards the executed contract, and she builds the file, computes the deadlines, chases open items, and asks before anything important goes out.

## The design principle

> Deterministic systems should provide tools and guardrails. Stephanie should provide operating judgment.
> <sub>— [docs/agent-posture-and-market-expansion.md](docs/agent-posture-and-market-expansion.md)</sub>

The first version tried to cover edge cases with rules. A realtor forwarding a two-year-old contract "for reference" would start a live deal file and fire overdue alarms, and the natural fix was another rule: *ignore old contracts*. That doesn't scale; every new situation needs another rule. Stephanie now works the other way around:

- **Code computes facts and enforces limits.** It turns dates into day offsets, finds whether every deadline is in the past, matches the email to a deal, computes Texas deadlines on business days, validates every write, and decides what may be sent without a human.
- **The model decides what the situation *is*** and what to do next: is this live work, a historical record, an FYI or a question? What does the realtor need to hear?
- **Neither does the other's job.** The model never sets a date or sends an email directly. It proposes structured writes and replies, and code decides whether they apply.

## How she works

<img src="docs/media/pipeline.svg" width="100%" alt="Pipeline: email arrives, match and read, orientation signals, Stephanie decides whether it is live work; if not, a realtor-only clarification; if so, open the deal file, refresh memory, decide, pass the policy gate, act once. Wakeups every 10 minutes and a deadline monitor every 30 minutes feed back in."/>

1. **Email arrives.** AgentMail posts to `/api/webhooks/agentmail`. The webhook is verified with Svix and handed to Inngest, so the HTTP response is instant and the work is durable and retried.
2. **Match and read.** The email is scored against open deals by thread, parties and property address. A best match below 0.45, or within 0.15 of the runner-up, counts as ambiguous, and she asks rather than guesses. Contract PDFs are classified and their facts, parties and checklist extracted.
3. **Orientation signals.** Code computes what a careful human would notice first: every date as an offset from today, whether *all* of them are already past, FYI phrasing, and how confident the routing is.
4. **Is this live work?** Stephanie reads the email and signals and classifies it as `active_coordination`, `historical_or_closed`, `informational_only`, `ambiguous`, `blocked` or `noise`. Only active work creates state. Anything else gets a short clarification to the realtor only: no deal file, no milestones, no alarms.
5. **Open the deal file.** Facts, parties, checklist, and Texas milestones (option period, financing, survey, title, closing), counted in business days with federal holidays skipped.
6. **Decide.** With a memory pack (the deal brief, open questions, evidence reconciled against existing tasks), she chooses an intent, an action, a reply and a set of proposed writes, each with a source and confidence.
7. **Policy gate.** Code classifies the action as `allowed`, `approval_required` or `blocked`. Anything addressed to someone other than the realtor needs approval, and anything that reads as legal advice is blocked.
8. **Act once.** Sends go through an idempotent ledger, writes through Zod-checked tools, and every step is recorded as an activity event.

She doesn't only react to email. A wakeup runner (every 10 min) lets her check in on each live deal on an **adaptive heartbeat**: 24 h normally, 12 h while a file is opening, 4 h with a deadline under 72 h, and 1 h when something is critical. A deadline monitor (every 30 min) finds at-risk milestones and unanswered requests and escalates them to the realtor.

## Approve by reply

<img src="docs/media/approval-flow.jpg" width="100%" alt="Stephanie drafts an email to the title company and asks the realtor to approve it; the realtor replies 'Yes, send it'; Stephanie confirms it was sent."/>

Nothing goes to a buyer, seller, lender or title company without the realtor's yes, and the yes is just an email reply. The reply interpreter turns free text into one of `approve_send`, `reject`, `revise_and_send` or `revise_only`, so "send it but mention the survey too" revises the draft and sends it in one step. Approvals are tied to the task that raised them, and an approval can't be applied twice.

## Engineering

<details open>
<summary><b>Structured write layer</b></summary>

<br/>

The model never mutates the database. It proposes `transactionWrites`; [`src/lib/transaction-writes/`](src/lib/transaction-writes/) validates them with Zod and applies them through eight tools: `updateTransactionCore`, `upsertTransactionFact`, `upsertParties`, `upsertMilestones`, `updateTasks`, `updateDocuments`, `upsertBlocker` and `appendTransactionMemory`. Every write carries a source type (`contract_extraction`, `email`, `agent`, `system`, `manual`) and confidence, and its result (applied, skipped or rejected) is logged to `transaction_change_events`. A bad proposal fails validation instead of corrupting the file. See [docs/transaction-write-layer.md](docs/transaction-write-layer.md).
</details>

<details>
<summary><b>Idempotency under retries</b></summary>

<br/>

Inngest retries steps, webhooks get redelivered, and a model call can time out after it succeeded. Every side effect is keyed: outbound mail goes through `sendTcEmailOnce` against a send ledger, and documents, approvals, decisions and blockers are deduplicated by deterministic keys (migration `009_reliability_idempotency.sql`). A retried step makes the same decision and sends nothing new. See [docs/agent-reliability.md](docs/agent-reliability.md).
</details>

<details>
<summary><b>Deal memory and evidence reconciliation</b></summary>

<br/>

Each deal keeps a rewritten brief plus active questions and warnings, refreshed after every meaningful event ([`memory-refresh.ts`](src/lib/workflow/memory-refresh.ts)). New evidence (an inspection report, an amended date, a lender's reply) is normalised, resolved against existing tasks and milestones, and reconciled, so "the appraisal came in" closes the right task instead of opening a new one. See [docs/transaction-memory.md](docs/transaction-memory.md).
</details>

<details>
<summary><b>Texas milestone engine</b></summary>

<br/>

[`src/lib/milestones/`](src/lib/milestones/) derives the deal calendar from the contract's effective and closing dates: option period, earnest money, financing and appraisal, survey, title commitment and objections, closing prep. Each milestone records how its date was derived (`explicit_date`, `anchor_offset`, `amendment_override`, `derived_event`), so an amendment overrides exactly the dates it touches. Each deal gets a private ICS feed at `/api/calendar-feeds/[token]`, built from the live milestone rows, so a rescheduled deadline appears in the realtor's Google Calendar on its next refresh.
</details>

<details>
<summary><b>Observability</b></summary>

<br/>

Every run writes `agent_activity_runs` and `agent_activity_events`: what came in, what she saw, what she decided, what the policy said, what was written and sent. `/observability` ("Watch the agent work") and each deal's page render that as a timeline, and `npm run debug:timeline` prints it from the terminal. The contract is in [docs/activity-debugger.md](docs/activity-debugger.md).
</details>

## The improvement harness

<img src="docs/media/improvement-loop.svg" width="100%" alt="Improvement loop: case, stimulus, run, trace, judge; outcomes are no gap (record it), needs taste (ask the human) or gap (patch, test and rerun the same case)."/>

Stephanie is improved by a coding agent working against a harness, not by hand-tuning prompts. A case (`steph-improvement-case.v1`) describes a real situation and what a good TC would do. The harness sends it as an actual email tagged `[STEPH-CASE:<runId>]` from a QA inbox to a **staging** Stephanie, whose outbound mail to anyone but allowlisted addresses goes to a sink. The resulting trace is scored by a **hybrid judge**: deterministic checks (did a deal file open? did anything leave the sandbox?) plus a rubric scored by Claude with a `qualityScore` from 0 to 1.

The judge comes first, and each verdict has three exits:
- **No gap:** record it; don't invent a patch.
- **Gap:** classify it against a six-type [failure taxonomy](agent-improvement/state/failure-taxonomy.md), patch, test, and rerun the same case.
- **Needs taste:** ask the human and pause.

Two fix-and-rerun cycles that miss the same bar also pause the loop. State lives in the repo, not in chat, so any agent can pick it up.

```bash
npm run improve:new            # scaffold a case
npm run improve:prepare-email  # build the tagged stimulus
npm run debug:run              # find the run and its trace
npm run improve:judge          # hybrid judge → verdict
npm run improve:record         # record outcome, or improve:ask-human
```

## Stack

| | |
|---|---|
| App | Next.js 15 (App Router), React 19, TypeScript, on Vercel |
| Agent | Anthropic Claude (`claude-sonnet-4-6` by default; native PDF input) |
| Jobs | Inngest: intake worker, 10-min wakeups, 30-min deadline monitor |
| Data | Neon Postgres via `pg`, 14 SQL migrations; Vercel Blob for documents |
| Email | AgentMail: one inbox per realtor, threading, drafts, attachments; Svix-signed webhooks |
| Auth | Supabase Auth (email and password, cookie sessions) |
| Tests | Vitest, colocated `*.test.ts` across agent, workflow, approvals, milestones and writes |

## Getting started

**Requires** Node 20+, a Postgres database (Neon works), and accounts for AgentMail, Anthropic, Supabase, Inngest and Vercel Blob.

```bash
git clone https://github.com/spak2005/Stephanie.git
cd Stephanie
npm install
cp .env.example .env.local
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `LLM_API_KEY` | Anthropic API key |
| `ANTHROPIC_MODEL` | Optional; defaults to `claude-sonnet-4-6` |
| `AGENTMAIL_API_KEY`, `AGENTMAIL_DOMAIN` | Inbox provisioning and sending |
| `AGENTMAIL_WEBHOOK_SECRET` | Svix secret for the inbound webhook |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob, for contracts and attachments |
| `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY` | Inngest (not needed with the local dev server) |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Auth |
| `NEXT_PUBLIC_APP_URL` | Base URL for links in emails; defaults to `http://localhost:3000` |
| `STEPH_ENV`, `STEPH_STAGING_INBOX`, `IMPROVEMENT_EMAIL_SINK`, `IMPROVEMENT_EMAIL_ALLOWLIST` | Staging and the improvement harness only |

Apply the migrations in order, then start the app and the Inngest dev server:

```bash
for f in migrations/*.sql; do psql "$DATABASE_URL" -f "$f"; done
npm run dev                                                  # http://localhost:3000
npx inngest-cli@latest dev -u http://localhost:3000/api/inngest
```

To receive email locally, expose port 3000 (for example with `ngrok http 3000`) and point the AgentMail webhook at `<url>/api/webhooks/agentmail`. Sign up at `/signup` to provision your Stephanie's inbox, then forward her an executed contract.

```bash
npm test          # vitest
npm run typecheck
```

<details>
<summary><b>Where things live</b></summary>

<br/>

Start with [AGENTS.md](AGENTS.md), the system map written for both people and coding agents.

```
src/
├── app/                 pages, API routes (webhooks, approvals, calendar feeds, inngest)
└── lib/
    ├── agent/           context, matching, orientation, decision, policy, executor, memory, proactive planner
    ├── workflow/        intake (14 steps), deadline monitor, proactive wakeups, evidence reconciliation
    ├── transaction-writes/  Zod-validated write tools
    ├── approvals/       reply interpreter and approval executor
    ├── milestones/      Texas date rules and engine
    ├── agentmail/       inbound normalisation, send/reply, inbox provisioning
    └── db/              Postgres repositories
migrations/              001 … 014
agent-improvement/       cases, judge, diagnostics CLIs, human-review loop, failure taxonomy
docs/                    architecture, pipelines, reliability, memory, write layer
```

| Doc | Covers |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Module map and "where do I change X?" |
| [docs/pipelines/intake.md](docs/pipelines/intake.md) | The inbound worker, step by step |
| [docs/pipelines/deadline-monitor.md](docs/pipelines/deadline-monitor.md) | The 30-minute monitor |
| [docs/agent-reliability.md](docs/agent-reliability.md) | Idempotency rules |
| [docs/transaction-memory.md](docs/transaction-memory.md) | Deal brief and active questions |
| [docs/activity-debugger.md](docs/activity-debugger.md) | Observability contract |
| [agent-improvement/README.md](agent-improvement/README.md) | The improvement harness |

</details>

## Scope

Stephanie is a working prototype for **Texas residential resale** (TREC contracts). In V1, every message to an outside party requires the realtor's approval. Calendar feed links are bearer tokens: anyone with the link can see that deal's deadline titles and dates. Expanding to other states means new date rules and a review of the orientation and policy layers; [docs/agent-posture-and-market-expansion.md](docs/agent-posture-and-market-expansion.md) lays out that path.
