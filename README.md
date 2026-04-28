# SEC Insider Signals Scraper

Standalone Node script that pulls three high-value insider/M&A signals from **SEC EDGAR**, parses the issuer + filer, and optionally returns a verified contact email via MailsFinder.

| Signal | Form code | What it means |
|---|---|---|
| **Insider transactions** | `4` | Officers / directors / 10%+ owners report stock purchases & sales (filed within 2 business days). Pure liquidity / sentiment signal. |
| **Intent to sell** | `144` | An insider has filed notice they plan to sell restricted stock within 90 days. Forward-looking liquidity event. |
| **Tender offer (third party)** | `SC TO-T` | A third party is making a tender offer to acquire a public company. Active M&A signal. |

Single file. Zero dependencies beyond Node 20+. Public EDGAR API, no auth.

## Quick start

```bash
git clone https://github.com/harsh719/sec-insider-signals-scraper.git
cd sec-insider-signals-scraper

# Last 7 days of Form 4 filings
node scrape.js --form=4 --days=7

# Last 30 days of Form 144 filings
node scrape.js --form=144 --days=30

# Last 180 days of SC TO-T (tender offers — much rarer)
node scrape.js --form=sc_to_t --days=180

# With MailsFinder enrichment (verified insider emails)
MAILSFINDER_API_KEY=your_key node scrape.js --form=4 --days=7
```

## CLI flags

| Flag | Default | Purpose |
|---|---|---|
| `--form=4 \| 144 \| sc_to_t` | `4` | Which form to pull. |
| `--days=7` | `7` | Trailing window. EDGAR returns filings from `today - days` to `today`. |
| `--max=200` | `200` | Hard cap on filings per run. EDGAR pages 100 at a time. |
| `--config=path` | none | Optional config file (see schema). |

Form 4 has very high daily volume (1,000+ filings/day across all US public companies). Form 144 is a few hundred per day. SC TO-T is single-digit per day.

## Config (optional)

```json
{
  "enableEmailEnrichment": true,
  "mailsfinderApiKey": "YOUR_KEY",
  "domainResolveConcurrency": 6,
  "emailLookupConcurrency": 6,
  "outputCsv": "signals.csv",
  "outputJson": "signals.json"
}
```

`MAILSFINDER_API_KEY` env var auto-enables enrichment if config is absent.

## Output

CSV + JSON, columns:

| Column | Notes |
|---|---|
| `form` | `4` / `144` / `SC TO-T` |
| `accession` | EDGAR accession number — unique per filing |
| `filed_at` | Filing timestamp |
| `issuer_name` | The company that issued the stock |
| `issuer_ticker` | Stock ticker (when listed) |
| `issuer_cik` | EDGAR's CIK identifier |
| `issuer_domain` | Resolved via SearXNG (only when enrichment is enabled) |
| `party_name` | The insider (Form 4 / 144) or offeror (SC TO-T) |
| `party_cik` | EDGAR CIK if registered |
| `first_name`, `last_name` | Best-effort split of `party_name` (EDGAR uses LAST FIRST sometimes) |
| `email`, `email_status` | MailsFinder result. `verified` / `not_found` / `error` / `not_enriched` / `no_domain` |
| `primary_doc_url` | EDGAR browse URL for that filer's recent filings |

## How email enrichment works

For each filing's "party" (the insider on Form 4 / 144, or the offeror on SC TO-T):

1. Resolve the issuer's website by querying SearXNG with `"{ticker}" "{name}" investor relations`. Strips well-known financial-news/SEC/aggregator hostnames.
2. Try MailsFinder with `(first_name, last_name, issuer_domain)` — and re-try with the name reversed if EDGAR formatted it `LAST FIRST`.
3. Output `email` only when MailsFinder returns a verified address.

Issuer-domain resolution is one SearXNG query per **unique issuer** (deduped). MailsFinder is one call per filing. At default concurrency (6) a 200-filing run takes 1–3 minutes.

## Caveats

- **EDGAR rate limit** — 10 requests/second. Script paces itself but if you bump concurrency high, you'll get 429s.
- **Insider names on Form 4** are usually `LAST FIRST [MIDDLE]`. The split helper tries both orderings; ambiguous names (compound surnames, ethnic-name patterns the heuristic can't parse) may verify with the wrong split. Always sanity-check before bulk outreach.
- **Issuer domain resolution is best-effort** — for well-known public companies it works ~90%+ of the time. For obscure micro-caps it can return false-positive financial-news sites; the email lookup will then return `not_found` rather than emailing the wrong domain. That's the safer failure mode.
- **Form 144 went 100% electronic in April 2023.** Pre-2023 paper filings aren't searchable here.

## What this is NOT

- Not a substitute for an institutional EDGAR feed (Capital IQ, FactSet, etc.) — those have richer normalized data.
- Not a financial-advice tool. Insider buying/selling has many drivers; treat each filing as a signal, not a thesis.

## Companion repos

- [`b2b-intent-signals-scraper`](https://github.com/harsh719/b2b-intent-signals-scraper) — full Apify orchestrator across 7 sources for B2B intent signals.
- [`yc-startup-leads-scraper`](https://github.com/harsh719/yc-startup-leads-scraper) — Y Combinator hiring-startup leads.

## License

MIT.
