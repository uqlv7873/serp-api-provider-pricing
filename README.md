# SERP API: What It Returns, What It Costs per 1,000 Searches, and How to Pick the Right Provider

A SERP API takes a keyword, runs the search the way a real browser would see it, and hands you back structured JSON instead of a wall of HTML. Instead of writing a parser against Google's markup, you get fields like `position`, `title`, `link` and `snippet`, plus the ads, map results, People Also Ask boxes and knowledge panels that appeared around them. Rank trackers, SEO tools, review monitors and AI agents that need fresh search context all run on this kind of API.

One thing worth knowing before anything else: Google has no official API for its actual results page. The Custom Search JSON API returns a simplified list of links, not the page a person in Austin or Tokyo sees with ads, the map pack and People Also Ask. A SERP API fills that gap, and it also takes over the ugly parts — proxy pools, CAPTCHA solving and parser repairs every time a search engine moves a box around.

This guide covers what a good SERP API returns, what each major provider really costs once you do the per-1,000 math, and where each one genuinely fits. Both products I'll recommend most often — serpstack and Zenserp — come from apilayer, and links in this article are affiliate links to apilayer. That doesn't change any number below; the cheap competitors are called cheap where they're cheap.

## If you want to skip the reading

- Google results only, with CSV export and simple monthly quotas that bill overage instead of cutting you off → **serpstack**
- Google plus Bing, Yandex, YouTube and Google Trends, AI Overview data, and a batch endpoint for big jobs → **Zenserp**
- Both run under one apilayer account, so you can start here: 👉 [create your apilayer account](https://apilayer.com?fpr=li-5f6bd9)
- If the lowest published per-1,000 price for raw Google organic results is your only criterion, JustSERP is cheaper in the 10k–100k searches/month range. I'll show the math and when that tradeoff makes sense.

## serpstack plans and pricing

| Plan | Price | Searches/month | Key differences | Buy |
| --- | --- | --- | --- | --- |
| Free | $0 forever | 100 | Non-commercial use only, JSON only, no support | [claim the free key](https://app.apilayer.com/signup/serpstack/free?fpr=li-5f6bd9) |
| Starter | $29.99/mo ($26.99 on yearly billing) | 5,000 | Adds CSV, commercial use, no rate limits beyond quota; extra searches ~$0.024 each | [start Starter](https://app.apilayer.com/signup/serpstack/starter?fpr=li-5f6bd9) |
| Professional | $99.99/mo | 20,000 | Extra searches ~$0.020 each | [start Professional](https://app.apilayer.com/signup/serpstack/professional?fpr=li-5f6bd9) |
| Enterprise | $199.99/mo | 50,000 | Extra searches ~$0.016 each, best unit price | [start Enterprise](https://app.apilayer.com/signup/serpstack/enterprise?fpr=li-5f6bd9) |

Two details most pricing summaries leave out. First, serpstack bills overage past your quota rather than rejecting requests, which matters if you run scheduled rank checks that can't afford to silently stop mid-month. Second, the checkout page pre-selects an optional support add-on that has been reported to start around $480 a year — untick it unless you actually want it. That single checkbox is the difference between a $29.99 month and a much larger bill.

The free plan is real but limited: 100 requests a month, non-commercial only, JSON only. Fine for testing integration; not fine for anything that touches a client's data.

## Zenserp plans and pricing

| Plan | Price | Searches/month | Key differences | Buy |
| --- | --- | --- | --- | --- |
| Free | $0 forever | 50 | Enough to test every parameter | [try Zenserp free](https://app.zenserp.com/register?plan=free&fpr=li-5f6bd9) |
| Small | $49.99/mo | 25,000 | Core SERP coverage | [start Small](https://app.zenserp.com/register?plan=small-5&fpr=li-5f6bd9) |
| Core | see signup page | 100,000 | Adds batch endpoint, keyword volume + CPC, SLA, concierge onboarding | [start Core](https://app.zenserp.com/register?plan=medium-5&fpr=li-5f6bd9) |
| Large | $299.99/mo | 250,000 | 2.5× the searches at a lower cost per search | [start Large](https://app.zenserp.com/register?plan=large-5&fpr=li-5f6bd9) |
| Premium | $499.99/mo | 500,000 | Adds custom queue | [start Premium](https://app.zenserp.com/register?plan=premium-5&fpr=li-5f6bd9) |
| Top tier | $899/mo | 1,000,000 | Adds priority support | [start at the top tier](https://app.zenserp.com/register?plan=enterprise-5&fpr=li-5f6bd9) |

Zenserp bills only successful requests, sends email alerts at 90% and 100% of your quota, and publishes 99.9% uptime calculated over the past 12 months. One billing quirk to plan around: an AI Overview request costs 3 searches each, so if AI Overview data is a big part of your workload, divide your plan size by more than one.

## What a SERP API actually returns

A good response isn't just ten blue links. From the parsed blocks you should expect:

- **Organic results** — position, title, link, displayed link, snippet, sitelinks where Google shows them
- **Ads** — the paid results at the top and bottom, with titles, links and descriptions
- **People Also Ask** — the questions Google suggests, ready for content research
- **Local results** — map-pack businesses with ratings and addresses when they appear
- **Knowledge graph** — the facts panel for brands, people and places
- **Related searches and pagination** — the next queries to explore and links to following pages

serpstack goes further on search types: web, images, videos, news and shopping, with parameters for device (desktop, mobile, tablet), Google domain, language, country and safe-search, plus a Locations API for city-level geographic searches. Output is JSON or CSV — CSV is a paid-plan feature and it's the main reason rank-tracking teams pick it, since results can go straight into a spreadsheet without a conversion step.

Zenserp's edge is coverage beyond Google: Bing, Yandex, YouTube and Google Trends, plus an asynchronous batch endpoint for very large jobs and keyword volume + CPC data on the Core plan and up. It also exposes AI Overview and Answer Engine results, which is increasingly the part of the page that actually matters for AI-visibility tracking.

## Why not just scrape Google yourself

You can. A headless browser and a few proxies will get you results, and plenty of teams start that way. The bill grows with every search: proxies to buy and rotate, CAPTCHAs to solve, and a parser that breaks every time Google rearranges a component. Each hour spent fixing a scraper is an hour not spent on whatever your customers actually pay you for.

Past a few thousand searches a month, a SERP API usually costs less than the proxies alone. That's the honest break-even point — below it, DIY is defensible; above it, you're paying engineers to maintain plumbing.

## The real cost per 1,000 searches, recalculated

Headline prices mislead. Work everything down to cost per 1,000:

| Provider | Coverage | Cost per 1,000 (published plans) | Free tier |
| --- | --- | --- | --- |
| JustSERP | Google + Maps, Trends, Yelp, Trustpilot and more | $1.00–$1.30 | 2,000 requests, no card |
| Zenserp | Google, Bing, Yandex, YouTube, Google Trends | $2.00 (25k tier) down to $0.90 (1M tier) | 50 searches, forever |
| DataForSEO | Google | $2.00 | none |
| SearchApi | Google | $4.00 | 100 requests |
| serpstack | Google only | $6.00 (5k tier) down to $4.00 (50k tier) | 100/month, non-commercial |
| Apify SERP API | Google | $7.00 ($0.007 per request) | limited free monthly requests |
| Serpent API | Bing, Yahoo, DuckDuckGo, Brave, Naver live; Google in maintenance | ~$11.60 at simple depth on the $29 Starter plan | 500-token trial, 7 days |
| SerpApi | Google | $25.00 | 250 searches/month |
| Bright Data | Google, Bing, DuckDuckGo, Yandex, Baidu, Yahoo, Naver | usage-based, quote on site | — |
| ProxyScrape | Google | credit packages, quote on site | — |

Three things in that table deserve a second look.

Apify's SERP API charges $0.007 per successful request, and each page of results is a separate request — so a keyword crawled five pages deep costs $0.035. Comparison charts floating around (including one from JustSERP) list Apify at $2.50 per 1,000, which doesn't match Apify's own page. Whenever you see a "cheapest provider" chart, recompute it yourself against the vendor's current pricing.

Serpent API looks affordable until you notice two things. A simple search costs 2 tokens, so the $29 Starter plan with 5,000 tokens covers about 2,500 searches — roughly $11.60 per 1,000. And more importantly, Google and Yandex are currently in maintenance there (captcha and anti-bot challenges unresolved), with Baidu intermittent. The five engines that do work reliably are Bing, Yahoo, DuckDuckGo, Brave and Naver. If you need Google data today, this is the wrong provider, no matter the price.

Zenserp's tier curve is steeper than most: $2.00 per 1,000 at 25,000 searches, but $1.00 at 500,000 and $0.90 at a million. If your volume is genuinely large, it's among the cheapest published rates anywhere. At 10k–100k, JustSERP's $1.00–$1.30 is hard to beat on price alone.

## Where each provider fits

**serpstack** is the right call when you want Google only, need CSV output, or already use other apilayer APIs — the same account and key also work for scrapestack and the company's other products, so everything lands on one invoice. The overage-instead-of-cutoff billing suits unattended cron jobs. Its v2 API fixed results at 10 per page and removed the old `num` parameter; older tutorials that show `num` will steer you wrong, so paginate with `page` instead. Browse the full feature list here: 👉 [serpstack product page](https://apilayer.com/products/serpstack?fpr=li-5f6bd9)

**Zenserp** wins when Google isn't the whole story — Bing, Yandex, YouTube and Google Trends in one API — or when you need AI Overview and Answer Engine data, a batch endpoint for large datasets, or an SLA on bigger plans. At high volume its per-search price is also better than serpstack's, which is worth knowing even though both pay you back the same convenience of one apilayer account.

**JustSERP** is the price leader for Google organic in the mid-range, with 2,000 free requests, no credit card, and a live MCP server so AI assistants like Claude or Cursor can run searches themselves (about 130 engines through that one tool). Failed calls aren't charged. If your only requirement is Google results at the lowest published rate, this is the honest pick.

**SerpApi** costs $25 per 1,000 — five to twenty-five times the alternatives — but it's the most established name in the space with the broadest ecosystem of libraries and integrations. You're paying for maturity and community tooling, not price. Nobody should pretend it's cheap.

**Apify's SERP API** is a different shape: an always-on Standby Actor you call with a plain GET request, results returned in the HTTP response and never stored in a dataset. No Google account or API key needed, just an Apify token. Per-page billing means deep crawls add up, but failed and invalid requests are free, and the free plan gives you a limited number of monthly requests.

**Bright Data** and **ProxyScrape** are the scale options without transparent published rates. Bright Data covers seven engines, bills only on successful delivery, offers a `parsed_light` mode for fast top-10 organic results, and handles high volumes with asynchronous requests. ProxyScrape returns parsed Google results via HTTP Basic Auth with a sub-user system, and notably doesn't bill you when Google finds nothing (an empty result is a 200 with an empty organic list) or when a search fails outright.

## How to decide

Start with coverage. If Bing, Yandex, YouTube or Trends are on your roadmap, the choice narrows to Zenserp (or Serpent API if you specifically want Brave and Naver and don't need Google right now). Then look at your monthly volume. Under roughly 100,000 Google-only searches, JustSERP's published rates are lower than either apilayer product — say so to yourself honestly, and pick it if price is truly the only axis. Above that band, Zenserp's Large and Premium tiers drop to $0.90–$1.20 per 1,000, which is competitive with anything published anywhere.

If output format or billing behavior matters, the tradeoffs shift. CSV export points at serpstack. Overage billing instead of hard cutoffs points at serpstack too. Batch endpoints and SLAs point at Zenserp's Core tier and up. And if you want several different APIs — scraping, plus SERP, plus whatever else — on a single account and invoice, staying inside apilayer is its own convenience.

## Getting started with serpstack in five minutes

1. Create an account and grab your `access_key`: 👉 [sign up on apilayer](https://apilayer.com?fpr=li-5f6bd9)
2. Send a plain GET request:


https://api.serpstack.com/search
    ?access_key=YOUR_KEY
    &query=best+coffee+grinder
    &hl=en
    &gl=us


3. Read the JSON. `search_information` gives total results and timing; `organic_results` gives you position, title, url, domain and snippet for each listing. Add `type=news`, `type=images`, `type=videos` or `type=shopping` to switch search verticals, `device=mobile` to emulate a phone, and `page=2` for the next page (ten results per page, fixed).

Test on the free plan first — 100 requests a month is plenty to validate your parsing. When you upgrade, check the checkout page and untick the support add-on unless you want it, and remember the yearly billing option knocks the Starter plan down to $26.99 a month.

## Fine print that saves you money later

- **serpstack** bills overage past your quota at plan-specific rates ($0.023992 per search on Starter, $0.019998 on Professional, $0.0159992 on Enterprise) instead of returning errors. Monitor your usage so a runaway script doesn't surprise you, though never being cut off mid-job is worth something too.
- **Zenserp** bills only successful requests and emails you at 90% and 100% of quota. AI Overview requests cost 3 searches each. Budget accordingly.
- **Apify** charges per page, so five pages deep on 1,000 keywords is $35, not $7.
- **Serpent API** rolls 30% of unused tokens into the next month, capped at 130% of your allotment — rollover is spent first, and it doesn't roll twice.
- Failed and invalid requests are free on JustSERP, Apify and Zenserp; Bright Data and ProxyScrape also avoid billing on failures and empty results.

The sensible path is to claim a free tier, run your actual workload against it for a week, and then commit to the plan your real volume justifies. If that workload is Google-only with CSV reports, 👉 [start with serpstack](https://apilayer.com?fpr=li-5f6bd9). If it spans multiple engines or needs AI Overview data at scale, go Zenserp from the same account. And if raw per-1,000 price on Google organic is all you care about below 100k searches a month, JustSERP's free 2,000 requests will tell you quickly whether it covers you — no hard feelings either way.
