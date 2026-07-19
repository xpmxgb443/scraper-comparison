# ScraperAPI vs Scrapfly: An Honest Head-to-Head on Success Rates, Pricing, and Real-World Performance

When you're hunting for a scraping API, you usually land on the same two names within the first few search results: ScraperAPI and Scrapfly. And honestly, that's where the easy part ends. Both claim sky-high success rates, both have credit-based pricing, both ship SDKs in your favorite language. But the moment you start running real traffic through them, the differences start showing up in ways that marketing pages never quite capture.

This guide walks through what I found when comparing **ScraperAPI vs Scrapfly** across benchmark data, pricing breakdowns, credit multipliers, feature gaps, and actual user feedback. There's no vendor cheerleading here — both tools have legitimate strengths and weak spots, and the right choice depends entirely on what you're scraping and at what scale.

## Quick Verdict: Which One Should You Pick?

If you want the short version before diving in:

- **Pick ScraperAPI** if your targets are Amazon, Google SERPs, Walmart, or Zillow, your team writes code, and you want predictable per-credit pricing on the sites it handles well. The structured data endpoints are genuinely good, and entry pricing starts lower.
- **Pick Scrapfly** if you're hitting protected sites like Instagram, Twitter/X, Booking.com, or LinkedIn, you need 95%+ success rates on difficult anti-bot systems, and you'd rather pay variable credits by target complexity than get blindsided by ultra-premium multipliers.
- **Either is fine** for plain HTML scraping at moderate volume — the cost per 1,000 requests is within 10–20% on simple pages.

Now the longer answer.

## Quick Comparison at a Glance

| Dimension | ScraperAPI | Scrapfly |
| --- | --- | --- |
| Free tier | 1,000 credits/mo + 7-day trial (5,000 credits) | 1,000 credits on signup, no time limit |
| Cheapest paid plan | Hobby: $49/mo (100K credits) | Discovery: $30/mo (200K credits) |
| Mid-tier plan | Startup: $149/mo (1M credits) | Pro: $100/mo (1M credits) |
| High-volume plan | Business: $299/mo (3M credits) | Startup: $250/mo (2.5M credits) |
| Success rate (protected sites) | ~58–63% | ~98% |
| Avg response time | 4.9–7.3s | 8.3–12.8s |
| Anti-bot vendors bypassed | Cloudflare, DataDome, PerimeterX | 20+ vendors incl. Akamai |
| Geotargeting | US/EU on lower tiers; 50+ countries on Business+ | 190+ countries on all plans |
| Failed requests | Charged on 200 and 404 | Not charged |
| JS rendering cost | +10 credits | +5 credits |
| Best for | E-commerce, SERP, real estate | Social media, travel, job boards, login-required |

## ScraperAPI: What It Actually Does Well

ScraperAPI has been around since 2018 and now processes over 36 billion API requests per month across 10,000+ brands. It's a developer-focused proxy-rotation layer — you send a URL, it handles IP rotation across 40M+ proxies in 50+ countries, CAPTCHA solving, JavaScript rendering, and retries, then returns HTML or parsed JSON.

**Where ScraperAPI shines:**

- **Structured data endpoints** for Amazon, Google, Walmart, eBay, and Redfin. These return parsed JSON instead of raw HTML, saving you the parser maintenance work. The Amazon product endpoint alone returns 18+ fields including price, BSR, variants, seller info, and reviews.
- **Strong performance on e-commerce and real estate.** Independent benchmarks put ScraperAPI at 93–100% success on Amazon, Etsy, Zillow, and Walmart.
- **Lower entry pricing.** Hobby at $49/mo for 100K credits is a reasonable starting point for hobby projects, and the documentation is genuinely beginner-friendly (Capterra Ease of Use: 4.9/5).
- **Async scraper service and DataPipeline** for scheduled no-code scraping with webhook delivery.

**Where ScraperAPI struggles:**

- **Social media is a dead zone.** Independent testing shows 0% success on Instagram, Twitter/X, and Booking.com. LinkedIn works at 95% but costs 30 credits per request.
- **Credit multipliers stack non-linearly.** Combining `ultra_premium=true` with `render=true` costs 75 credits — nearly double what you'd expect from adding the two separately.
- **Login-required sites are forbidden** by the ToS. If your target needs auth, ScraperAPI won't help.
- **Geotargeting beyond US/EU requires the Business plan** at $299/mo.

👉 [Get started with ScraperAPI's free trial](https://www.scraperapi.com/?fp_ref=coupons)

## Scrapfly: What It Actually Does Well

Scrapfly is the younger, more aggressive competitor. It owns its entire technology stack — proxies, browsers, fingerprinting, and challenge-solving — rather than reselling third-party infrastructure. That translates into faster bypass restoration when anti-bot vendors update.

**Where Scrapfly shines:**

- **98% success rate on protected sites**, per independent Scrapeway benchmarks across LinkedIn, Walmart, Zillow, Instagram, Twitter/X, and Booking.com.
- **One API key spans five products** — scraping API, unblocker, extraction API, screenshot API, and cloud browser. You pick the tool per request from the same credit pool.
- **No charges on failed requests.** If a scrape returns a 4xx/5xx or gets blocked, you don't pay.
- **Variable credit cost by target complexity.** ASP (Anti-Scraping Protection) costs 30+ credits but adapts to the actual difficulty. You don't overpay for simpler sites.
- **Compliance stack included** — SOC 2 Type II, ISO 27001, GDPR, and HIPAA on every plan, which matters if procurement is involved.
- **Lower entry price.** Discovery at $30/mo for 200K credits is cheaper than ScraperAPI's Hobby at $49/mo for 100K credits.

**Where Scrapfly struggles:**

- **Slower on average.** 8.3–12.8s response time vs ScraperAPI's 4.9–7.3s. The stealth browser work takes time.
- **No structured data endpoints** comparable to ScraperAPI's Amazon/Google/Walmart SDPs. You get an Extraction API powered by LLMs, but it's not the same as a maintained schema for specific platforms.
- **Higher credit cost on protected sites** — 30+ credits per ASP request. The savings come from not paying for failures, not from cheaper successful requests.

## Head-to-Head Success Rate Benchmarks

The most useful independent benchmark I found is Scrapeway's July 2026 run, which tests every major scraping API on identical protected targets with default out-of-box configs. Here's the side-by-side:

| Target Site | ScraperAPI Success | Scrapfly Success |
| --- | --- | --- |
| Amazon.com | 93.5% | 98.6% |
| Booking.com | 0% (failed) | 97.7% |
| Etsy.com | 97.3% | 100.0% |
| Indeed.com | 80.9% | 94.7% |
| Instagram.com | 0% (failed) | 99.0% |
| LinkedIn.com | 93.7% | 97.2% |
| Realtor.com | 16.6% | 97.4% |
| StockX.com | 96.1% | 98.4% |
| Twitter/X.com | 0% (failed) | 97.9% |
| Walmart.com | 88.9% | 99.5% |
| Zillow.com | 92.7% | 99.6% |
| **Overall average** | **62.2%** | **98.2%** |

The pattern is clear: on e-commerce and real estate, both perform well and the gap is small (5–7 percentage points). On social media, travel, and job boards, ScraperAPI fails completely on some targets while Scrapfly holds 95%+. If your workload is e-commerce-heavy, ScraperAPI is competitive. If you need social media or travel data, Scrapfly is the only viable option of the two.

## Pricing Plans Compared

Both vendors use credit-based pricing with multipliers for premium features. Let's break down what each plan actually delivers.

### Full ScraperAPI Plans Table

ScraperAPI offers six tiers from Free through Enterprise. Annual billing saves 10% across all paid plans.

| Plan | Monthly Price | Annual (billed monthly) | API Credits | Concurrent Threads | Geotargeting | Get Started |
| --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 1,000/mo (+ 5,000 in 7-day trial) | 5 | No |  [Start Free](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Hobby | $49 | $44.10 | 100,000 | 20 | US & EU |  [Choose Hobby](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Startup | $149 | $134.10 | 1,000,000 | 50 | US & EU |  [Choose Startup](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Business | $299 | $269.10 | 3,000,000 | 100 | 50+ countries |  [Choose Business](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Scaling | $475 | $427.50 | 5,000,000 | 200 | Global |  [Choose Scaling](https://www.scraperapi.com/pricing/?fp_ref=coupons) |
| Enterprise | Custom | Custom | 5,000,000+ | 200+ | Global |  [Contact Sales](https://www.scraperapi.com/pricing/?fp_ref=coupons) |

**Important note on credits:** ScraperAPI's headline credit numbers don't reflect real capacity. Domain-based multipliers apply automatically:
- Normal websites: 1 credit
- E-commerce (Amazon, Walmart, eBay): 5 credits
- SERP (Google, Bing): 25 credits
- Social media (LinkedIn): 30 credits
- `render=true` (JS rendering): +10 credits
- `premium=true` (residential proxy): +10 credits
- `ultra_premium=true`: +30 credits
- `premium=true` + `render=true` combined: +25 credits (not +20)
- `ultra_premium=true` + `render=true` combined: +75 credits (not +40)
- Anti-bot bypass (Cloudflare, DataDome, PerimeterX): +10 each, auto-detected

That non-linear stacking is what catches most users off guard. A Hobby plan advertised as 100,000 credits delivers only ~1,333 actual requests when scraping protected sites with ultra-premium + JS rendering — about $36.75 per 1,000 pages.

Credits don't roll over month to month, and Pay-As-You-Go is only available on the Scaling plan ($475/mo) and above. Lower tiers simply cut off when credits run out.

### Full Scrapfly Plans Table

Scrapfly's pricing is usage-based with a single API key spanning all five products. Volume scales; feature access does not gate.

| Plan | Monthly Price | API Credits | Concurrent Requests | Log Retention | Overflow Pricing | Get Started |
| --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | 1,000 (one-time, no expiry) | — | — | — | 1,000 free credits, no card |
| Discovery | $30 | 200,000 | 5 | 1 week | No PAYG (caps on quota) | Solo, basic support |
| Pro | $100 | 1,000,000 | 20 | 2 weeks | $3.50 per 10K | Solo, standard support |
| Startup | $250 | 2,500,000 | 50 | 3 weeks | $2.00 per 10K | Team management |
| Enterprise | $500 | 5,500,000 | 100 | 4 weeks | $1.20 per 10K | Premium support |
| Custom | Negotiated | Unlimited | Committed | Custom | Negotiated | MSA/DPA/BAA/HIPAA |

**Scrapfly credit costs:**
- HTTP scrape on datacenter IP: 1 credit
- + JS rendering or anti-bot bypass: +5 credits (so 6 total)
- + residential proxies: 25 credits
- Full-page screenshot: 60 credits
- ASP on protected sites: 30+ credits (varies by target)
- **Failed requests cost zero credits**

The "failed requests are free" policy is a meaningful differentiator. On protected sites where you're paying 30+ credits per request, not paying for blocks adds up quickly.

### Real Cost per 1,000 Requests

To make this concrete, here's the effective cost per 1,000 pages at the mid-tier plans (~$250–$300/mo):

| Scenario | ScraperAPI (Business $299) | Scrapfly (Startup $250) |
| --- | --- | --- |
| Basic HTML (1 credit) | $0.10 | $0.10 |
| JS rendering (5–10 credits) | $1.00 (10 credits) | $0.60 (6 credits) |
| E-commerce (5 credits) | $0.50 | — |
| SERP / Google (25 credits) | $2.49 | — |
| Residential + JS (25–30 credits) | $2.49 (premium + render = 25) | $3.00 (30 credits) |
| Ultra-premium + JS (75 credits) | $7.48 | — (varies, ASP 30+) |

For basic HTML and JS rendering, Scrapfly is cheaper per request. For protected sites with residential proxies, ScraperAPI's `premium=true + render=true` combo at 25 credits edges out Scrapfly's 30. But that's only if the request succeeds — and ScraperAPI's success rate on protected sites is much lower, meaning you'll burn more attempts to get one successful response.

## The Credit Multiplier Trap: What Most Comparisons Skip

This is the part where most "ScraperAPI vs Scrapfly" reviews wave their hands and move on. Don't let them. The credit multiplier system is the single biggest source of bill shock in this category, and it works differently at each vendor.

**ScraperAPI's approach:** Domain-based multipliers are automatic and stack non-linearly with feature flags. Combining `ultra_premium=true` with `render=true` costs 75 credits, not the 40 you'd expect from adding the two. The DataPipeline feature uses a separate, higher credit schedule — a basic normal request costs 6 credits in DataPipeline versus 1 credit via the standard API. Credits don't roll over, and PAYG is only on the Scaling tier ($475/mo).

**Scrapfly's approach:** Credit costs scale with request complexity (HTTP=1, +JS=5, +residential=25, ASP=30+), but there's no domain-based surprise multiplier. You don't suddenly discover that scraping LinkedIn costs 30 credits because Scrapfly detected the domain — you pay based on the features you actually use. Failed requests are free. Credits don't roll over, but pay-as-you-go overflow kicks in on Pro and above so your integration never blocks.

For teams that have been burned by ScraperAPI's "premium domain" surcharges (one Reddit user reported being quoted $3,600 for 60M credits at 1 credit per Amazon request, then having a 5-credit multiplier applied without disclosure, making the plan effectively worth 12M requests), Scrapfly's variable-by-complexity model feels more honest.

## Feature-by-Feature Comparison

| Feature | ScraperAPI | Scrapfly |
| --- | --- | --- |
| SDK languages | Python, JavaScript, Ruby, PHP, Node.js | Python, TypeScript, Go, Rust, Scrapy |
| Structured data endpoints | 18 endpoints (Amazon, Google, Walmart, eBay, Redfin) | Extraction API (LLM-powered, no fixed schemas) |
| JS rendering | Yes, +10 credits | Yes, +5 credits |
| Custom JS evaluation | No | Yes, up to 160s |
| Browser control | No | Yes, up to 160s |
| Screenshots | No | Yes, full page and elements (60 credits) |
| Session persistence | Yes, persistent IP for 15 min | Yes, persistent IP & cookies |
| Webhooks | Yes | Yes |
| Async scraping | Yes (separate service) | Yes (built-in) |
| Anti-bot bypass | Cloudflare, DataDome, PerimeterX (auto-detected, +10 each) | 20+ vendors via `asp=True` flag (incl. Akamai) |
| Geotargeting | 2 countries on lower tiers; 50+ on Business+ | 190+ countries on all plans |
| Compliance certifications | — | SOC 2 Type II, ISO 27001, GDPR, HIPAA |
| Capterra rating | 4.6/5 (62 reviews) | 4.9/5 (237 reviews) |
| Trustpilot | 4.5/5 | — |

The feature gap is real. If you need custom JS evaluation, browser control, screenshots, or compliance paperwork, Scrapfly is the only option of the two. If you need maintained structured data endpoints for Amazon or Google SERPs, ScraperAPI is the only option of the two.

## When to Choose ScraperAPI

Based on the benchmark data and user feedback, ScraperAPI is the right call when:

- **Your primary targets are Amazon, Google SERPs, Walmart, eBay, or Zillow.** ScraperAPI's structured data endpoints deliver parsed JSON with 95–100% success rates on these sites. You save the parser maintenance work, and the per-credit cost is competitive for e-commerce.
- **You're a developer team that already has scraping code.** ScraperAPI is a proxy-rotation layer, not a full platform — if you have your own pipeline, it slots in cleanly.
- **You need predictable pricing on supported sites.** Once you understand the credit multipliers, costs are predictable on the domains ScraperAPI handles well.
- **You need fast response times.** ScraperAPI averages 4.9–7.3s vs Scrapfly's 8.3–12.8s. For real-time or near-real-time use cases, that matters.
- **Your team writes Ruby or PHP.** ScraperAPI ships SDKs in both; Scrapfly doesn't.

👉 [Try ScraperAPI free with 5,000 trial credits](https://www.scraperapi.com/?fp_ref=coupons)

## When to Choose Scrapfly

Scrapfly wins when:

- **You need to scrape Instagram, Twitter/X, Booking.com, Realtor.com, or other hard targets.** ScraperAPI fails completely on several of these. Scrapfly holds 95%+ across all of them.
- **You need browser control, screenshots, or custom JS evaluation.** ScraperAPI doesn't ship any of these.
- **You want compliance paperwork (SOC 2, ISO 27001, HIPAA, GDPR).** ScraperAPI doesn't publish these. Scrapfly includes them on every plan.
- **You've been burned by ScraperAPI's bill shock.** Scrapfly's variable-by-complexity credit model and "no charge on failures" policy reduce surprise costs.
- **You need 190+ countries of geotargeting on a low tier.** ScraperAPI gates country-level geotargeting behind the $299/mo Business plan.
- **You're running an AI/agent workload that needs agentic browser sessions.** Scrapfly's 160s custom JS evaluation and full browser control are built for this.

## Migration Considerations

If you're already on ScraperAPI and considering switching, Scrapfly publishes a migration guide with parameter mappings. The code change is minimal — `render=true` becomes `render_js=True`, `ultra_premium=true` becomes `asp=True`, `country_code` becomes `country`. The recommended approach is parallel evaluation: route 10% of your traffic through Scrapfly while keeping 90% on ScraperAPI, compare success rates and costs over two weeks, then flip the ratio when you're confident. Most teams complete the migration in under two hours with no downtime.

The main gotcha: ScraperAPI's structured data endpoints (Amazon, Google, etc.) don't have direct equivalents in Scrapfly. If you're relying on parsed JSON from those endpoints, you'll need to switch to Scrapfly's Extraction API (LLM-powered) or build your own parser.

## What Real Users Say

Aggregating reviews across G2, Capterra, Trustpilot, and Reddit:

**ScraperAPI sentiment** (4.4–4.6/5 across platforms):
- Praise: easy setup, good documentation, reliable on Amazon and Google, responsive support
- Complaints: credit multiplier surprises, premium domain surcharges, 0% success on social media, prices increased significantly over time, no proactive usage alerts

**Scrapfly sentiment** (4.9/5 on Capterra, 237 reviews):
- Praise: high success rates on protected sites, fast bypass restoration, good support from developers (not tier-1 scripts), reliable on challenging targets
- Complaints: slower response times, higher credit cost on ASP requests, fewer SDK languages

The volume difference is notable — Scrapfly has nearly 4x the Capterra reviews of ScraperAPI, which suggests either a more aggressive review collection strategy or a larger active user base.

## How to Choose Without Getting Burned

Here's the practical decision framework I'd use:

1. **List your top 5 target sites.** If they're Amazon, Google, Walmart, eBay, or Zillow → ScraperAPI is the safer bet. If they include Instagram, Twitter/X, Booking.com, LinkedIn, or Realtor.com → Scrapfly is the only viable option.
2. **Estimate your monthly request volume.** Under 200K → either vendor's entry plan works. 200K–1M → ScraperAPI Startup ($149) or Scrapfly Pro ($100). 1M–5M → ScraperAPI Business ($299) or Scrapfly Startup ($250).
3. **Calculate effective cost per 1,000 pages** using the multiplier tables above for your specific targets. Don't compare headline credit numbers — compare what you'll actually pay.
4. **Test both on your real targets** using the free tiers. ScraperAPI's free tier is 1,000 credits/mo plus a 7-day trial with 5,000 credits. Scrapfly's free tier is 1,000 credits with no time limit. Run the same URLs through both and measure success rate, speed, and credit consumption.
5. **Check for compliance requirements.** If procurement needs SOC 2 or HIPAA paperwork, Scrapfly is the only option here.
6. **Plan for migration cost.** If you're already on ScraperAPI, budget 2–4 hours of dev time for parallel evaluation and parameter mapping.

👉 [Start with ScraperAPI's free trial to test your targets](https://www.scraperapi.com/?fp_ref=coupons)

## Frequently Asked Questions

**Is ScraperAPI cheaper than Scrapfly?**

On entry pricing, yes — ScraperAPI Hobby is $49/mo for 100K credits vs Scrapfly Discovery at $30/mo for 200K credits (Scrapfly is actually cheaper here). At mid-tier, ScraperAPI Startup ($149 for 1M credits) is more expensive than Scrapfly Pro ($100 for 1M credits). The real cost depends on which features and targets you're hitting — multipliers swing the math significantly.

**Which has a higher success rate on protected sites?**

Scrapfly, by a wide margin. Independent benchmarks put Scrapfly at ~98% vs ScraperAPI at ~58–63% on protected targets. The gap is largest on social media, travel, and job boards; on e-commerce the gap is smaller.

**Does ScraperAPI offer a free tier?**

Yes — 1,000 credits per month plus a 7-day trial with 5,000 credits, no credit card required. Credits don't roll over and PAYG isn't available below the $475/mo Scaling plan.

**Does Scrapfly charge for failed requests?**

No. Failed requests (4xx/5xx, bot blocks) cost zero credits. This is a meaningful cost saver on protected sites where you're paying 30+ credits per successful request.

**Can ScraperAPI scrape Instagram or Twitter?**

No — independent benchmarks show 0% success on Instagram and Twitter/X. Scrapfly handles both at 97–99%.

**Does either vendor support sites that require login?**

ScraperAPI explicitly forbids scraping behind login walls. Scrapfly supports session persistence with cookies for authenticated scraping, but you'll need to manage the auth flow yourself.

**Which has better documentation?**

ScraperAPI's docs are widely praised (Capterra Ease of Use: 4.9/5). Scrapfly's docs are solid and include a migration guide with parameter mappings, code examples in 4 languages, and an AI-assisted migration tool.

**Can I get a discount on ScraperAPI?**

Annual billing saves 10% across all paid plans. Affiliate and promo codes circulate online (commonly 10–20% off the first month), but verify any code is current before checkout — most listed codes are user-submitted and may be expired.

## Final Verdict

Both tools are competent, but they serve different niches. **ScraperAPI is the better choice for developer teams scraping e-commerce, SERP, and real estate data at scale** — the structured data endpoints, lower entry pricing, and faster response times make it the more cost-effective option for those use cases. The credit multiplier system is annoying but manageable once you understand it.

**Scrapfly is the better choice for teams that need high success rates on protected sites, social media, or travel data**, or for organizations that need compliance paperwork, browser control, and screenshots in the same API. The 98% success rate on hard targets is the headline feature, and the "no charge on failures" policy genuinely reduces bill shock.

If you're not sure, the right move is to test both on your actual target sites using the free tiers. Headline numbers from benchmarks are useful for narrowing the field, but your specific targets, volume, and feature needs will determine which one actually delivers better value. Run the same URLs through both, measure what matters to you, and let the data decide.

👉 [Start with ScraperAPI free](https://www.scraperapi.com/?fp_ref=coupons) — 1,000 monthly credits plus a 7-day trial with 5,000 credits, no credit card required.
