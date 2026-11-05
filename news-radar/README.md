# News Radar

A personal news pipeline: about 185 public sources in, one ranked page and one daily digest out. LLMs propose. Code decides.

**Status:** in daily personal use since September 2026. Python 3.13, SQLite, Claude Haiku 4.5, Claude Sonnet 5, Cloudflare Pages. This repo explains the design.

## Problem

I follow China, the US, world affairs, markets and AI in English and Chinese feeds. One event appears dozens of times, old articles return with new dates, and most items are noise. I wanted one ranked page and one Chinese morning digest where every link is real.

## Architecture

```mermaid
flowchart LR
  S["~185 feeds<br/>RSS, JSON, SEC"] --> C["Collect<br/>URL + headline dedup"]
  C --> DB[("SQLite")]
  DB --> SC["Score<br/>Haiku"]
  SC --> DT["Date check<br/>publisher page"]
  DT --> EV["Same-event check<br/>Haiku proposes"]
  EV --> DB
  DB --> DG["Daily digest<br/>Sonnet"]
  DG --> F["ID filter"]
  F --> DB
  DB --> R["Render HTML<br/>links from DB"]
  R --> E["Encrypt pages<br/>AES-GCM"]
  E --> P["Cloudflare Pages"]
```

The pipeline runs every 30 minutes, and a morning job adds the digest. A file lock stops overlapping runs.

**Scoring rubric.** Each story gets importance to the reader and likely market impact (both 0-100), a region, and one of 13 categories. Bands run from major breaking events (90+) down to PR, listicles, clickbait and repeats (under 30). Content counts, not source fame, and first-hand reports beat relays.

## Where the model stops

| Step | Model | Code | Person |
|---|---|---|---|
| Scoring | Importance and market scores (0-100), region, category, Chinese headline | Schema checks; keeps requested IDs only, once each | Set the rubric and priorities |
| Date check | Nothing | Fetches the page, compares dates, caps stale stories | Re-posted news is not news |
| Same event | An earlier story's ID, or nothing | Accepts only IDs it showed; performs the merge | Unsure means not the same |
| Digest | Groups IDs into stories, writes summaries | Preselects candidates; drops unknown or reused IDs; caps sections | Set sections and limits |
| Page | Nothing new; its text is escaped | Every link, source name, timestamp, source count | The original article is the authority |

## Key design decisions

**1. The model cites IDs, never links.** The digest writer gets candidate stories with IDs and returns stories as lists of IDs. Code drops IDs that were not in its input or that an earlier story used, then drops stories left with none. The renderer reads URLs, publishers and timestamps from SQLite. *Prevents:* invented sources, because an invented ID matches no row. Summaries are still model text, and the page footer says so.

**2. Model calls are narrow.** Each call is one request with a JSON output schema. Tools and MCP servers are off, and no session is kept. The system prompt marks headlines as untrusted data. *Prevents:* a headline written as an instruction from triggering anything (there is nothing to call), and malformed output reaching the database.

**3. Check the article's own date.** A feed date says when a feed listed an item. A government site once re-posted a two-week-old article under a new URL, and it led the digest. Now each story of importance 50+ (or market 80+) is opened once. Code compares the feed date with the page's own date (metadata, else a timestamp in the text, never a bare date) and any date in the URL. Three or more days earlier caps importance at 20. A missing date never counts as stale. *Prevents:* old news presented as new.

**4. Same-event merges are conservative and cycle-free.** Haiku compares new stories of importance 50+ with the strongest kept ones, plus five look-alikes from the past week that code finds by headline overlap. Code accepts a target only if it was shown or comes earlier in the batch, so answers cannot loop. A merge keeps the first-seen time and shows the higher-scored report. Identical Chinese headlines fold without a model call, except official notices, which reuse headlines by design. *Prevents:* one event filling the page, or an old event returning as new.

**5. Cheap model for volume, strong model once a day.** Haiku scores in batches of 40 and runs the same-event check. Sonnet writes one digest a day from candidates that code preselects per region and topic. Each run checks at most 120 stories for repeats and 300 dates, so a backlog clears over several runs. If the digest has fewer than 20 stories, code retries once and keeps the better reply. *Prevents:* runaway cost, a stalled page after downtime, and an empty digest.

**6. A static site, encrypted per page.** Each page is gzipped and sealed with AES-GCM, and the browser decrypts it with Web Crypto. The host serves only a small shell and ciphertext, with no-index headers. The nonce is derived from an HMAC of the content, so unchanged pages are not re-uploaded. *Prevents:* private pages exposed on a public host, with no server to patch.

## Testing and evaluation

- 45 pytest tests run offline in about 0.1 s. Fakes replace model calls, fetches and the upload.
- They pin the guardrails: unknown IDs dropped, model text escaped, no plaintext in published pages, merges never loop.
- There is no labeled set for scoring quality. I read the output daily, and failures I find become regression tests: the re-posted article, a stalled page, an empty digest.
- Live database, late September to early November 2026: about 218,000 stories, 34 digests, about 31,000 reports folded into events, 384 stories capped as old news. About 21% of 58,000 date checks found no readable date.

## What I'd do next

- Label a few hundred stories for importance and same-event pairs, so rubric or model changes are measured.
- Count wrong merges. The rules prefer a missed merge, but nothing measures errors today.
- Recover more unknown dates, for example with a headless browser.

---

Source is private. Happy to walk through the code in an interview. · [All case studies](../README.md) · [Portfolio](https://dian-mitux.github.io)
