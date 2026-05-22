# Briefings — Personalized Fintech Intelligence Digest

An automated pipeline that turns 50+ RSS feeds into a personalized weekly intelligence briefing, running entirely on Cloudflare's edge infrastructure. No servers, no cron jobs to babysit, no manual curation.

---

## The Problem

Fintech moves faster than any PM can track manually. OCC charter applications, stablecoin infrastructure announcements, BaaS collapses, ISO 20022 migration deadlines — the signal is out there, but it's buried across dozens of trade publications, substack newsletters, and regulatory filings. Reading everything takes 3-4 hours a week. Not reading means blind spots in interviews and strategy meetings.

The existing options are either too broad (generic AI news roundups) or too slow (weekly newsletters written by humans on a delay). What I needed was a system that filters for *my* interests, in *my* voice, delivered before my morning coffee.

---

## The Solution

Briefings runs as a Cloudflare Worker with four queue-based stages:

1. **Feed Fetch** (every 4 hours): Pulls articles from configured RSS feeds, deduplicates, stores in D1
2. **Daily Summary** (10 AM UTC): Gemini Flash reads each feed's articles and generates structured summaries — headlines, key points, entities, sentiment scores
3. **Weekly Digest** (Monday): Gemini Pro synthesizes the week's summaries using previous digest context from R2, then emails the final briefing
4. **Monthly Synthesis**: Hermes (Claude-powered) reads all weekly digests and extracts trending entities, sentiment shifts, and strategic implications — the analysis layer on top of the news layer

The personalization layer is a `profile.yaml` that tells the AI who I am, what I track, and how to pitch explanations. The same fintech story reads differently to a payments PM than to a generalist investor.

---

## Architecture Decisions

**Why Cloudflare Workers over a traditional server?**
The workload is inherently bursty — lots of compute at 10 AM UTC, nothing the rest of the day. Workers' queue-based fan-out handles this naturally. D1, KV, R2, and Queues are all native to the platform, which means zero infrastructure glue. The total monthly cost for the whole system is under $5.

**Why Gemini Flash for daily summaries, Gemini Pro for weekly digests?**
Daily summaries are fact extraction — get the headlines, key points, and entities right, fast. Flash handles this at 0.7 temperature (low creativity, high accuracy). Weekly digests require synthesis and thematic analysis across 50+ summaries. Pro handles the larger context window and produces better cross-story pattern recognition. Using the heavy model for everything would 5x the cost with no quality gain on daily summaries.

**Why queue-based rather than a single cron job?**
Worker CPU limits. Processing 50 feeds sequentially in one invocation hits the 30-second wall. The queue fans out to parallel workers, each processing a batch of 5-10 articles. It also gives you automatic retries when a feed times out, which happens with surprising regularity.

**Why store digest history in R2?**
The weekly digest is better when the AI knows what it already covered. Without context, it re-explains the same OCC charter story three weeks in a row. Storing the last 4 weeks of digests as Markdown in R2 and injecting them as context eliminates this. The tradeoff is prompt size — the context window grows each week — but Gemini Pro's 2M token limit makes this a non-issue in practice.

**Anti-hallucination design**
The hardest problem with AI summarization is keeping the model honest. Every prompt includes explicit constraints: "only write about stories in the input," "do not infer or fabricate details," "every claim must cite a URL from the source articles." Temperature tuned to 0.7-0.8 rather than the default 1.0. The result is summaries I can trust without spot-checking every item.

---

## What I Learned

The gap between "AI summarizes news" and "AI summarizes news accurately" is almost entirely in prompt engineering and temperature tuning. At temperature 1.0, Gemini would occasionally add plausible-sounding context that wasn't in the source — not obvious hallucinations, but subtle additions that shift the meaning. Dropping to 0.7 and adding explicit source-only constraints eliminated this.

Personalization changes the product more than I expected. The same story filtered through "payments PM preparing for Capital One interviews" versus a generic profile produces fundamentally different emphasis. The OCC charter race is a regulatory footnote in a generic digest; it's the lead story when the profile knows you're tracking fintech licensing strategy.

The monthly synthesis layer (added after running the system for 3 months) turned out to be the most valuable part. Weekly digests capture events; monthly synthesis captures trends. Seeing 8 weeks of OCC charter applications, BaaS collapses, and stablecoin legitimacy moves in one view reveals the underlying narrative that individual digests miss.

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Cloudflare Workers |
| Database | D1 (SQLite), Kysely ORM |
| Storage | R2 (digest history) |
| Config | KV namespace |
| Queues | Cloudflare Queues |
| Daily AI | Google Gemini Flash |
| Weekly AI | Google Gemini Pro |
| Monthly Synthesis | Claude Sonnet (via Hermes) |
| Email | Resend |
| Framework | Hono |

---

## Architecture

```
RSS Feeds (50+)
    ↓ every 4 hours
Feed Fetch Queue → D1 (articles)
    ↓ 10 AM UTC daily
Daily Summary Queue → Gemini Flash → D1 (structured summaries)
    ↓ Monday morning
Weekly Digest Queue → Gemini Pro + R2 context → Email
    ↓ monthly
Hermes (Claude) → Trend synthesis + strategic implications
```

---

## Quick Start

```bash
# Prerequisites: Node 20+, pnpm 8+, Cloudflare account, Gemini API key

pnpm install
cp wrangler.example.toml wrangler.toml
cp .env.example .env
cp config/profile.example.yaml config/profile.yaml

# Create Cloudflare resources
npx wrangler d1 create briefings-db
npx wrangler kv namespace create BRIEFINGS_CONFIG_KV
npx wrangler r2 bucket create briefings-md-output

# Run migrations and deploy
npx wrangler d1 migrations apply briefings-db
npx wrangler deploy
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for full system diagram and detailed configuration.

---

## Queue Pipeline

| Queue | Batch | Purpose |
|---|---|---|
| `briefings-feed-fetch` | 10 | Parse RSS, store articles |
| `briefings-daily-summary-initiator` | 1 | Find unprocessed articles, fan out |
| `briefings-daily-summary-processor` | 5 | Call Gemini Flash, save summaries |
| `briefings-weekly-digest` | 1 | Aggregate, generate digest, email |

## Scheduled Triggers

| Cron | Purpose |
|---|---|
| `0 */4 * * *` | Feed fetch |
| `0 10 * * *` | Daily summary generation |
| `0 6 * * *` | Feed URL validation |

---

## Personalization

Edit `config/profile.yaml` (gitignored — never commit your actual profile):

```yaml
background: "Payments PM focused on card infrastructure and fintech regulation"
interests:
  - OCC charter applications
  - Stablecoin settlement rails
  - BaaS model risk
companies_watching:
  - Stripe
  - Lithic
  - Marqeta
  - Unit
```

The profile is injected into AI prompts at runtime. Same feeds, completely different emphasis.

---

*Personal project. Not accepting contributions, but architecture questions are welcome.*
