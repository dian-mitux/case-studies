# AI Trader: LLM research, deterministic execution

A live equity trading system where Claude researches and proposes trades, and deterministic Python decides whether any order is sent.

**Status:** Live on my own brokerage account since Sep 2026 · private source · 1,649 tests

## The problem

An LLM reads filings and news well. It is a poor owner of money movement:

- It can be confidently wrong about prices, dates and amounts.
- The same inputs can produce a different answer on the next run.
- Text from the web or a broker tool can carry instructions (prompt injection).
- A timeout followed by a retry can send the same order twice.

So the rule is: **LLMs propose. Code decides.** The model never holds a tool that can move money.

## Architecture

```mermaid
flowchart TB
  subgraph R["Research lane: read-only"]
    C["Bounded read plan"] --> M["Claude: triage + research"]
    M --> V["Schema + citation checks"]
  end
  subgraph X["Execution lane: deterministic"]
    G["Gates: mandate, freshness,<br/>reconciliation, size caps"] --> J[("Hash-chained<br/>SQLite journal")]
    J --> T["One-shot exact call<br/>+ PreToolUse guard"]
    E["Exit monitor"] --> G
  end
  O["Owner: written mandate"] -.-> G
  V -- proposals --> G
  T --> B["Brokerage MCP server"]
  B -- raw receipts --> J
  J --> N["Telegram reports"]
```

- Three launchd jobs run independent lanes: research, execution, notification. A research failure never stops exit monitoring.
- Research runs after the close and is re-checked against fresh quotes after the next open.
- The research model (Claude, run headless through the Claude Code CLI) has no broker tools. It reads data that code collected and answers through a JSON schema.
- The repo has two layers. A stricter core (append-only event store, event-sourced order state machine) was built first and proven offline. The live service is a smaller path that applies the same rules in its own journal.

## Where the model stops

| Decision | Model | Code | Person |
|---|---|---|---|
| What to research | Triages every pool name | A trend filter gates eligibility; a ranking score sets priority; every verdict is recorded | Sets the pool |
| Buy or wait | Proposes BUY/WATCH with reasons, counter-evidence, cited sources | Rejects bad citations; downgrades a rule-breaking BUY to WATCH and records why | — |
| How much | Requests a dollar amount | Caps it by per-trade risk, per-entry cap and buying power | Sets the caps |
| When to sell | May propose an event exit, with evidence | Owns stops; exits run even while entries are paused | Sets exit policy |
| Placing the order | Nothing | Preview, freshness check, single exact call, reconciliation | Grants preview/submit/cancel |
| Changing strategy | Nothing | Replay and paper scoring | Signs a written instruction file; shadow period unless waived |

## Key design decisions

**1. Default-deny broker access, enforced three times.**
Each write runs in a fresh one-shot session with no built-in tools, a strict MCP config and one allowed tool. A PreToolUse hook re-checks the tool name and argument hash, then writes a single-use permit. Reads must stay inside an immutable, code-generated read plan. A grep and AST check fails the build if a write-tool name appears outside the two transport files.
*Prevents:* a model error or injected text placing or cancelling an order.

**2. Intent before send; an unclear outcome is UNKNOWN.**
The executor journals the intent and its idempotency reference before the call. A write's dispatch slot is keyed by its request hash, so recovery returns stored evidence instead of resending. A lost reply makes the order UNKNOWN, which blocks new entries until the broker confirms by order ID. Journal checkpoints are hash-chained, and a mismatch is a hard error.
*Prevents:* duplicate orders after timeouts, and silent state corruption.

**3. A written mandate, checked by a separate process.**
My authorization file holds the account binding, order mode, permissions, entry window, sizing and exit terms. No code default grants money movement. The file is hashed per order and frozen with the position. The hook re-validates it, plus ticket age, release identity and the exact sized amount. Exit authority outlives entry authority.
*Prevents:* trading outside approved terms, or on a mandate that changed mid-decision.

**4. Stale data blocks entries, not exits.**
Entries need a very recent regular-session price, an unexpired decision, and an account reconciled against the system's own fills. Exit monitoring tolerates quiet quotes. A mismatch pauses entries. Only transient quote gaps resume automatically.
*Prevents:* buying on old prices or a wrong account picture.

**5. Model output is data under a contract.**
Python checks symbols against the pool and every cited source and event ID against the evidence it supplied. A rule-breaking BUY becomes WATCH, keeping the model's words and a downgrade code. Reports take numbers from stored records, not model text.
*Prevents:* invented citations or numbers reaching an order or a report.

**6. Immutable, pinned releases.**
A release is built from a clean commit into a read-only directory. Each process start re-hashes every release file and the interpreter, and each model launch checks the pinned CLI binary. A code fix can be rebound only if the mandate terms are unchanged for every held position.
*Lesson:* one early rebind re-pointed only some holdings. The exit path correctly refused sells bound to the old release, which also blocked those exits until fixed. Rebind now moves every holding in one transaction, with a regression test.

## Testing and verification

- **1,649 tests:** unit 1,272 · integration 234 · replay 64 · contract 56 · chaos 23. About 1,000 unit tests target the live service.
- **Chaos:** 20,000+ random broker-report sequences checked by an independent oracle, multi-process write races, crash windows.
- **Replay:** every known incident from the previous version is a fixture. Confirmed audit findings became tests that fail on the audited commit and pass on the fix.
- **Contract:** the broker adapter against recorded, sanitized fixtures.
- **`make check`:** ruff, `mypy --strict`, static tripwires (no broker-write surface, secret sentinel, pinned CI actions), pytest. GitHub Actions runs the same.
- **Review:** a different AI model from the author reviews every change before merge. Milestones also got full independent audits.

Stack: Python 3.13, uv, SQLite, Claude, MCP, launchd, Telegram.

## What I'd do next

- Move the live executor onto the core's event-sourced order aggregate, so the chaos and replay suites test the exact path that trades.
- Turn the paper ledger, which scores each BUY/WATCH against benchmarks, into a regular evaluation report.
- Remove the single-machine dependency: broker calls currently need one Mac's GUI session.

---

Source is private. Happy to walk through the code in an interview. · [All case studies](../README.md) · [Portfolio](https://dian-mitux.github.io)
