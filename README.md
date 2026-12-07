# Firecrawl vs Exa: Do You Need a Search Index or a Scraper? (Pricing, Benchmark Caveats, and the Real Cost of a 20,000-Page Crawl)

Exa is a search index. You hand it a question, and it returns pages from its own crawl of the web, ranked by meaning. Firecrawl is a fetcher. You hand it URLs, and it returns rendered markdown, typed JSON, screenshots, or a scripted browser session you can click through.

Most agents that reach production end up with both, because finding a URL and reading a URL fail in different ways. If you're buying one this month, answer a single question first: do you already know which site the content sits on?

Current prices, checked against both vendors' own pages: Exa's Lite search runs **$4 per 1,000 requests** with page text and highlights included, Auto $7. Firecrawl's free tier gives **1,000 credits a month**, and paid plans start at **$19 a month, or $16 a month billed annually**, for 5,000 credits.

> - **You can't name the site, or you're looking up people, companies, or papers:** Exa. Entity and publication retrieval is where its own benchmarks show the widest gap.
> - **You know the site and need it as clean markdown, typed JSON, or behind a login and a click:** Firecrawl.
> - **You need browser actions, a self-hosted deployment, or one API key covering search plus crawl:** only Firecrawl does those.
>
> 👉 [Compare Firecrawl's plans and start on the free 1,000 credits](https://firecrawl.link/frvps)

## What each API actually does

Firecrawl exposes `/scrape`, `/crawl`, `/map`, `/search`, `/interact`, `/agent`, `/monitor` and `/parse`; `/extract` is deprecated. Exa exposes `/search` (with `lite`, `auto` and `deep` modes), `/contents`, `/answer`, deep search, `/monitors`, an Agent, and Websets.

The difference that decides your bill is what comes back. Firecrawl returns markdown, HTML, raw HTML, screenshots, links, images or schema-shaped JSON on every call. Exa returns markdown or light HTML, plus highlights selected against your query, an LLM summary, or JSON built from a schema.

That sounds cosmetic until you price the tokens. Exa's own documentation claims 500 characters of query-selected highlights retrieve about as well as 8,000 characters of raw page. Firecrawl's argument runs the other way: it returns the whole document, so the passage you need is definitely present, and you pay your model provider to read past everything else.

## What a Firecrawl credit buys

One credit is one page only on the plainest request. Scrape and crawl bill at 1 credit per page, map at 1 credit per call, and search at 2 credits per 10 results (rounded up), plus 1 credit for each result you attach full content to. Structured JSON output adds 4 credits per page, PDF parsing adds 1 credit per PDF page, and `/interact` browser sessions run 2 credits per browser minute without a prompt, 7 with one.

| Plan | Credits/month | Billed monthly | Billed annually (per month) | Concurrency and rate limit | Start |
| --- | --- | --- | --- | --- | --- |
| Free | 1,000 | $0 | — | 2 browsers, 10 requests/min | [Free tier](https://firecrawl.link/frvps) |
| Hobby | 5,000 | $19 | $16 | 5 browsers, 100 requests/min | [Hobby](https://firecrawl.link/frvps) |
| Standard | 100,000 | $99 | $83 | 25 browsers, 500 requests/min | [Standard](https://firecrawl.link/frvps) |
| Growth | 500,000 | $399 | $333 | 50 browsers, 5,000 requests/min | [Growth](https://firecrawl.link/frvps) |
| Scale | 1,000,000 | $749 | $599 | 100 browsers, 10,000 requests/min | [Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom | Quoted | Quoted | Custom | [Enterprise](https://firecrawl.link/frvps) |

Two mechanics matter more than the headline numbers. Credits don't roll over between months except on Scale. Run past your allotment and you get an overage allowance (1,500 credits on Hobby, 30,000 on Standard, 150,000 on Growth, 600,000 on Scale), after which requests return HTTP 402 until the cycle resets. The allowance is headroom, not credits you keep.

## The two billing models side by side

Exa charges dollars per request; Firecrawl charges credits against a subscription. Converting one into the other is where most comparisons go wrong.

| What you're buying | Exa | Firecrawl |
| --- | --- | --- |
| A 10-result search | $0.004 (Lite) or $0.007 (Auto), page text and highlights included | 2 credits per 10 results, plus 1 credit per page if you attach content |
| Reading one URL you already have | $1 per 1,000 pages | 1 credit per page |
| Whole-site crawl | No crawl endpoint; up to 100 subpages per URL | `/crawl` at 1 credit per page, 10,000-page default |
| Typed JSON output | JSON schema through `summary` | +4 credits per page (5 total) |
| Browser interaction | None | `/interact`, 2 to 7 credits per browser minute |
| Free tier | $10 credit per month (about 2,500 Lite searches), plus a one-time $10 | 1,000 credits per month; the first call needs no key |
| Published rate limits | 10 QPS on search for Starter, 25 Developer, 50 Growth; Contents 100 QPS on every plan | 10 requests/min on Free; 500/min and 25 browsers on Standard |
| Self-hosting | Not offered | AGPL-3.0 core, without the anti-bot service |

Firecrawl's free tier is smaller than it looks: 1,000 credits is 500 ten-result searches, or 1,000 scraped pages, not 1,000 searches. Exa's $10 monthly credit is roughly 2,500 Lite searches, which is a genuinely usable evaluation budget.

On a Standard plan, 1,000 ten-result searches cost about $1.98 worth of credits, against $4 at Exa's Lite rate. Search calls are the cheap part of both products. The expensive part is what you do with the results.

## How to read the two sets of benchmarks

Both vendors publish head-to-head numbers and both win their own test. That isn't a contradiction, because they measure different jobs.

| Benchmark | What it measured | Result |
| --- | --- | --- |
| Exa's retrieval suite (run by Exa, Aug 2026, 200 queries per set) | Top-1 recall on entity and paper lookups | Companies 81.5% vs 61.7%; people 75.5% vs 41.6%; papers 63.3% vs 26.3% |
| Firecrawl's scrape benchmark (run by Firecrawl, Jan 2026, 1,000 URLs) | Whether a scrape returned at least 10% of the expected body text | 96% coverage, extraction F1 0.638, P95 latency 3,387 ms |
| scrape-evals (Firecrawl) | Coverage and extraction quality on scraping | 77.2% coverage / 0.638 F1 vs Exa's 69.2% / 0.508 |
| Legal Retrieval Benchmark (Firecrawl, 581 requests) | Whether the official document ranked first | 76.2% vs 59.6%, at $0 per run against $4.07 |
| OpenBenchmarks coding-agent board (third party, cited by Firecrawl) | Median model tokens per task and completion rate | Search-only: 7,456 tokens / 70.3% vs Exa fast 22,344 / 66.3% |

Read the first row and the second row together and the shape becomes obvious. Exa's suite tests whether the right company, person, or paper comes back first. Firecrawl's tests whether a page you already targeted arrives intact. Firecrawl has no adapter in Exa's harness, so Exa wrote one; Exa has no crawl endpoint, so it never appears in Firecrawl's crawl tests. Each vendor chose the task it is built for.

One number worth flagging as directional: Exa puts Lite at 472 ms against Firecrawl at 1.41 s, but labels it a side-metric from a retrieval eval rather than a latency benchmark. Firecrawl publishes no search latency at all, only P95 scrape latency of 3,387 ms. Don't build an SLA on either.

## The 20,000-page documentation site

Say you need to ingest a docs site with 20,000 pages into a vector store. Two paths, priced from published rates:

**You have the URL list already.** Exa's `/contents` at $1 per 1,000 pages returns 20,000 pages for **$20**, in markdown, with subpage following capped at 100 per URL if you need to expand from seeds.

**You have one starting URL.** Firecrawl's `/crawl` at 1 credit per page costs **20,000 credits**, about $19.80 at Standard's monthly rate or $16.60 at the annual rate, for 20% of a Standard month. That includes link discovery, JavaScript rendering, and a 10,000-page default limit you'll need to raise explicitly.

The money lands in the same place, near $20 either way. The real difference is upstream work: Exa needs you to bring the URLs, Firecrawl will go find them. For a single known docs domain, the crawl is usually the cheaper engineering decision even when the invoice is identical.

👉 [Price your own page count against Firecrawl's credit tiers](https://firecrawl.link/frvps)

## Six details that change the bill

**1. Exa's `lite` type never fetches anything live.** Results come from Exa's cache unless you request a fresh copy with `maxAgeHours`, and `lite` drops any result with no cached copy. Speed is real; freshness is not guaranteed. If your agent answers questions about things that changed this morning, budget for Auto or higher.

**2. Firecrawl's full pages are billed by your model provider.** The search API charges 2 credits per 10 results. The full-page markdown you attach with `scrapeOptions` costs 1 credit per page plus whatever your LLM charges to read it. Exa's highlights exist to avoid that second bill, and it's a legitimate reason to route discovery through Exa even when Firecrawl does the fetching.

**3. Structured output multiplies credits.** JSON extraction on Firecrawl costs 5 credits per page instead of 1. A 50,000-page extraction job quoted at 50,000 credits is really 250,000. Run the arithmetic on the output format before you pick a plan.

**4. Browser sessions are the priciest unit.** `/interact` runs 2 to 7 credits per browser minute with a one-minute minimum, so a handful of long sessions can outspend thousands of scrapes. Keep sessions short and scripted.

**5. Alexandria and Exa Connect are not equivalent products.** Firecrawl's Alexandria, launched September 2026, advertises 550+ data providers reachable through the same `sources` parameter as web search, alongside its own Developer Index (70M+ READMEs, issues, PRs and docs), Research Index (43M+ paper abstracts), and first-party sources like SEC EDGAR, FRED and the World Bank. Finding a tool is free; running one bills at the tool's listed price. Exa Connect, live since June 2026, covers nine partner datasets, only inside Agent runs, billed at each provider's rate from free up to $1.00 for a commercial check, and four of the nine are usable by zero-retention teams. Fewer integrations, tighter scope.

Two hard limits sit on Alexandria: it doesn't work under zero data retention, and it isn't included in the self-hosted build. If either of those applies to you, plan around it.

**6. Retention costs money on both sides.** Firecrawl's zero data retention is Enterprise-only and adds 1 credit per page. Exa's is Enterprise at $12,000 a year, with the EU endpoint enabling it by default. Neither is a checkbox you flip on a $19 plan.

## When Firecrawl is the wrong buy

If your workload is "find the right page across the open web," Firecrawl's search is a secondary endpoint competing against a company whose entire product is that index. On entity retrieval, the gap in Exa's own testing is widest exactly where Firecrawl has no index to draw on: people at 75.5% versus 41.6%, papers at 63.3% versus 26.3%.

Cached, sub-second lookups over frequently asked questions are also a poor fit. Exa documents roughly 200 ms for Lite on cached pages. Firecrawl's P95 scrape latency is measured in seconds because it renders live pages, which is the point of the product and also the reason it will never win a latency comparison.

And if you need 100 subpages per seed URL rather than a full domain enumeration, Exa's bounded hop may be all you want. There's no reason to buy a crawler for a job that stops at 100 pages.

## How to decide, and what to check before you pay

- **Search only, token-sensitive:** Exa Lite at $4 per 1,000 requests, highlights by default. Ask for `maxAgeHours` if freshness matters.
- **Known sites, markdown or typed JSON:** Firecrawl Hobby at $19 handles 5,000 pages; Standard at $99 covers 100,000 and raises you to 500 requests/min and 25 concurrent browsers.
- **Both:** Exa (or Firecrawl's own `/search`) to decide which URLs are worth reading, Firecrawl's `/scrape` or `/crawl` to read them properly. That split is why both companies keep showing up in the same stack.

Before you enter a card number, run 20 to 50 of your real URLs through the plan you're considering and count what actually gets consumed. A JSON extraction job at 5 credits per page, a PDF-heavy corpus with per-page surcharges, and a crawl that quietly hits its page limit all produce very different invoices from the same plan tier.

👉 [Start on Firecrawl's free 1,000 credits and see what your URLs actually cost](https://firecrawl.link/frvps)
