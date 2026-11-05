# Smart Receipt Agent

A receipt-to-ledger agent for small-business bookkeeping. A vision-language model reads each receipt, a YAML rules engine decides the tax treatment, and a person confirms what neither can know. The output is a year-end package an accountant can check.

**Status:** working prototype (architecture v0.4), single user. It runs as always-on Telegram bots on a home server, one bot per business. Not publicly deployed. The review web UI is localhost-only.

**Stack:** Python 3.12, Gemini (structured output), Pydantic, python-telegram-bot, FastAPI, SQLite, rapidfuzz, openpyxl, pytest.

## The problem

"Ask the model how to book this receipt" fails for bookkeeping:

- **Tax treatment is policy, not a fact.** The accountant owns it. A model answers plausibly, and maybe differently next time.
- **"The model said so" is not an audit trail.** Accountants need readable rules and a change log.
- **Errors are silent.** A misread total or a meal booked twice looks like a correct entry.
- **Some facts are not on the receipt.** A model will invent a business purpose or a list of attendees.

So the system splits the question in four. What does the receipt say? (model) Which account? (model, from a closed list) What tax treatment? (rules) What was it for? (person) **LLMs propose. Code decides.**

## Architecture

```mermaid
flowchart TD
    A[Telegram bot or watch folder] --> B[Normalize image / PDF]
    B --> C{Same file seen?}
    C -- yes --> Z[Skip]
    C -- no --> D[Gemini: extract facts + confidence]
    D -- low confidence or high amount --> D2[Re-run on larger Gemini model]
    D --> E[Gemini: pick account from fixed list]
    D2 --> E
    E --> F[YAML rules engine]
    F --> G{Review needed?}
    G -- no --> H[(SQLite ledger per business)]
    G -- yes --> I[Review card in Telegram]
    I --> H
    J[Bank CSV] --> K[Reconcile: weighted score]
    K --> H
    H --> L[Year-end export: ledger, edit log, receipts]
```

## Where the model stops

| Step | Model | Code | Person |
|---|---|---|---|
| Read receipt | Typed fields, confidence, uncertain fields | Pydantic schema; escalates to larger model | Corrects any field |
| Account category | Picks one ID | Off-list ID becomes `uncategorized_review`; low confidence forces review | Can change it |
| Tax treatment | Never asked | Rules engine decides | Accountant approves rules |
| Purpose, attendees | Guess discarded | Chat will not book a meal without both | Supplies them |
| Which business | — | Channel, then company card, else default + review | Confirms flagged items |
| Duplicates, merges | — | File hash; vendor+date+amount match forces review | Taps "same meal", confirms |
| Bank matching | — | Auto-match at high score; mid scores listed | Checks the list |

## Key design decisions

1. **The model never sees the tax question.** The classifier schema has no tax field. Each YAML rule pairs a condition (category, amount, keyword, confidence, card ownership) with an action (treatment, risk, required fields). Rules only escalate: review is OR-ed, risk takes the max, the most severe treatment wins. *Prevents:* unauthorized tax conclusions, and a later rule that quietly clears an earlier flag.

2. **Closed-world outputs.** Extraction, category and correction calls use Gemini structured output with Pydantic schemas. The category must exist in the chart of accounts. *Prevents:* invented categories and fragile JSON parsing.

3. **Confidence sets cost and review.** The prompt tells the model to flag unclear fields, not guess. Every receipt starts on the cheapest model. Low confidence, uncertain fields or a high amount trigger a re-run on a larger model. *Prevents:* silent misreads, without top-model cost on every coffee receipt.

4. **Missing facts come from a person, in the moment.** The first field test showed that web review hours later is too late: nobody remembers who was at the meal. Review moved into the chat. The same test booked one meal twice: the itemized bill and the card slip came as two photos. Now a person taps a "same meal" button and confirms. Code keeps the slip's amount, moves the line items and marks the other row "merged". *Prevents:* double counting and invented substantiation.

5. **Every change is an audited edit.** One whitelisted function writes all edits and logs original value, new value, editor and time. A chat fix such as "total is 4.50, not 45.00" goes through Gemini into a schema of editable fields only. *Prevents:* overwrites the accountant cannot see.

6. **Hard boundaries in code.** Each business has its own SQLite file. Month-to-date spend is display-only, and a test checks that write paths never call it. A Gemini-screened regulatory news monitor only raises alerts. It never edits rules.

## Testing and evaluation

- 291 pytest tests run offline in about 5 seconds. All pass.
- The Gemini client is injected, so tests use a fake with fixed responses. No network or API key.
- Tests cover each example rule and rule merging, the category guard, escalation, reconciliation scoring, edit provenance, and the Telegram review flow (stale buttons, merges, upload queue).
- **Not done:** a labeled accuracy benchmark. Quality is checked in live use and through the correction log.

## What I'd do next

- Turn the correction log (model value vs. human value) into a labeled eval set. Then measure per-field accuracy and tune the hand-set thresholds.
- Add a confirm step in chat for mid-score bank matches. Today they are only listed.
- Stamp each expense with the rules version that produced it. The column exists but is not written yet.

---

Source is private. Happy to walk through the code in an interview. · [All case studies](../README.md) · [Portfolio](https://dian-mitux.github.io)
