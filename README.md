# Portkey Alternative: What to Use Now That Palo Alto Networks Owns Portkey — Real Prices, Fees, and the Switches Worth Making

If you searched for a Portkey alternative, you already know the short version: Palo Alto Networks announced it was buying Portkey on April 30, 2026, closed the deal on May 29, and folded the product into its Prisma AIRS security platform. The self-serve plans are gone. The pricing page now redirects to a Palo Alto Networks contact form. If you were on the free Developer plan or paying $49/month for Production, there is no self-serve checkout to renew into anymore — you either buy through enterprise sales or you move.

This article covers what actually happened to Portkey, whether you should stay, the full field of alternatives with prices checked against vendor pages in November and December 2026, and the fee math that decides which one is cheapest at your volume. I'll also introduce you to Vynaris, a gateway that most comparison lists miss because it's newer — and that on raw economics beats every fee-charging router in this space. I earn a commission if you sign up through my link, which I'll say up front so you can judge everything I write accordingly.

## What happened to Portkey, precisely

- **April 30, 2026** — Palo Alto Networks announces the intent to acquire Portkey.
- **May 29, 2026** — the deal closes. Portkey becomes the AI gateway inside Prisma AIRS.
- **July 16, 2026** — Prisma AIRS AI Gateway reaches general availability for enterprises.
- **December 2026** — portkey.ai/pricing serves a Palo Alto Networks contact form. The free Developer tier (10,000 logs/month, 3-day retention) and the $49/mo Production tier (100,000 logs, then $9 per extra 100K, 30-day retention) are no longer sold self-serve.

Three details worth knowing before you decide:

1. **The open-source gateway lives on.** `Portkey-AI/gateway` is still MIT-licensed on GitHub (around 13,500 stars as of late November 2026), and its README describes a "Gateway 2.0" pre-release merging enterprise features into the open-source build. If you self-host it, your routing and guardrail configs keep working.
2. **Air-gapped deployments are closed off.** A warning added to Portkey's docs in August 2026 says they no longer provision new fully air-gapped Enterprise deployments; existing ones stay supported. If air-gapped is a hard requirement for a new install, get written deployment details from any candidate before committing.
3. **Portkey's governance was genuinely good.** Forty-plus guardrails, prompt versioning, virtual keys with budgets, routing to 1,600-plus models behind an OpenAI-compatible API. Whatever replaces it has to be judged against that, not against a strawman.

**Stay if** you're standardizing on Palo Alto for AI security anyway and have the budget for an enterprise conversation. **Move if** you were a startup or mid-size team on the self-serve plans — your plan tier no longer exists, and pricing is now quote-only.

## The alternative I'd point most teams at first: Vynaris

Most "Portkey alternatives" lists rank a familiar set of gateways and stop there. Vynaris is worth putting in front of them because it attacks the thing that actually costs you money with hosted routers: the routing fee, and the opacity around it.

Here's how it works. You get an OpenAI-compatible endpoint and one prepaid balance. Every routed request is billed against the model that actually served it, at that provider's list price plus a Vynaris fee of **3% on your first $500 of monthly usage, then 1% for the rest of the month**. A $500 top-up activates the 1% rate immediately. Compare that to OpenRouter's 5.5% on credit purchases — at $50,000/month of token spend, that difference is roughly $2,240 a month.

The detail that separates it from every router I compared: **each response carries a per-request receipt**. Headers and an exportable ledger show which model ran, the provider cost, the Vynaris fee, and the final charge. One fintech reviewer on Trustpilot in November 2026 described exporting a week of receipts to settle a two-month argument with a co-founder about affordability, and reported monthly spend down about 70% on a classification-heavy workload. That's one user's experience, not a guarantee — but the receipts themselves are a product feature you can verify on your first call.

Spend control is prepaid and absolute: requests stop at a zero balance rather than generating an overage bill, and credit never expires. Support is 24/7 with a 12-hour cap. Vynaris also routes each request toward the cheapest model eligible for the task and shows you the receipt for it — and the vendor publishes big savings claims for that routing that I'd treat with the same skepticism you'd apply to any vendor benchmark. The receipts let you measure it yourself on real traffic, which is worth more than a marketing number.

There's also a self-hosted enterprise build for teams spending $5,000–$100,000/month on model APIs, where the gateway runs inside your own network against your own provider contracts. Pricing for that is by arrangement.

### Vynaris plans and pricing (from the official pricing page)

| Plan | Price | What you get | Buy |
| --- | --- | --- | --- |
| **Prepaid credit** | Top-ups from $20; credit never expires | Full router at provider list price + 3% fee (drops to 1% after $500/month usage; a $500 top-up activates 1% immediately). Requests stop at zero balance — no overages. Card, local methods, or stablecoins. | [get a Vynaris API key](https://vynaris.com/?via=i7m8f9h4) |
| **$50/month plan** | $50/mo, converted to API credit; unused credit rolls over | Everything above, plus access to privately hosted uncensored models. Monero (+20%) accepted. | [start the $50 plan](https://vynaris.com/?via=i7m8f9h4) |
| **$150/month plan** | $150/mo, converted to API credit; unused credit rolls over | Same as the $50 plan. Monero (+20%) accepted. | [start the $150 plan](https://vynaris.com/?via=i7m8f9h4) |
| **Hosted uncensored models** | Published per-token rates from the same balance | Reduced-refusal Qwen, DeepSeek and GLM variants with 128K context, OpenAI-compatible API, no prompt or output retention. Priced per model (e.g. Qwen3.6-35B at $1.00/$5.00 per million input/output tokens). | [browse the hosted models](https://vynaris.com/?via=i7m8f9h4) |

Setup is genuinely one environment variable and one base URL — a ping call verifies the key. The honest gaps: there's no bring-your-own-key option (you route on Vynaris's prepaid balance), and the model catalog is smaller than OpenRouter's 700-plus. If you need a specific exotic model, check the catalog first.

## The fee math, worked out

Hosted routers bill in incompatible ways, so the cheapest option at $200/month is rarely the cheapest at $50,000. Run your own volume through this:

- **OpenRouter** takes 5.5% on card credit purchases (minimum $0.80), 5% on crypto. At $200/month of usage that's $11 — noise. At $50,000/month it's $2,750, every month.
- **Vynaris** takes 3% up to $500/month, then 1%. At $200/month that's $6. At $50,000/month: $15 on the first $500 plus $495 on the rest — about $510.
- **Cloudflare AI Gateway** has a free core, but Unified Billing adds 5% on purchased credits.
- **Requesty** applies a 5% markup to provider rates, BYOK included — so it hits every token.
- **Vercel AI Gateway** takes zero markup on tokens, including BYOK. Its add-on meters (team-wide zero-data-retention runs $0.10 per 1,000 requests) are where the bill hides.

Log-priced products work the other way: they charge per call, not per token, so a high-volume, cheap-model workload costs more there than the token bill suggests. And "$0 open source" is a license price, not a total — add compute, upgrades, secrets management and a share of an engineer's on-call time.

One structural thing to weigh with any hosted router: **every prompt crosses a third party that is not the model vendor**. If that's unacceptable for your data, self-hosting (LiteLLM, Bifrost, Portkey's MIT gateway) is your lane regardless of fees.

## The rest of the field, judged fairly

**LiteLLM — the default self-hosted pick, with a security asterisk.** Open source at $0, virtual keys, budgets, fallbacks and spend tracking across 100+ providers, MIT core with a separately licensed enterprise directory. It's the closest like-for-like swap for Portkey: Portkey virtual keys map to LiteLLM virtual keys, and most teams migrate by changing a base URL. Two cautions. First, supply chain: malicious PyPI versions 1.82.7 and 1.82.8 shipped in March 2026, and version 1.107.0 was compromised on PyPI and Docker in October — pin versions and verify image digests. Second, operations: the virtual-key setup requires PostgreSQL, SSO and audit logs sit in the quote-only Enterprise tier, and prompt management is marked Experimental.

**Bifrost — the performance pick for self-hosting.** Apache 2.0, Go, fast, $0 to run. Spend controls are thinner than LiteLLM's and the community is smaller, but for latency-sensitive teams it's a strong choice. Enterprise governance is quote-based.

**Cloudflare AI Gateway — free, but read the fine print.** Caching, analytics and rate limiting are free on every Cloudflare plan, with spend limits keyed on metadata. The catch: BYOK, custom providers, dynamic routes, the auto router, model aliases, policies and Unified Billing are marked **Beta** in Cloudflare's own docs, while the Universal endpoint, spend limits and the `/compat` endpoint are **Deprecated**. Guardrails don't support streaming requests, log storage is capped, and routing/failover are basic. Good if you're already on Cloudflare and your needs are simple.

**Vercel AI Gateway — zero markup, real budgets, one gap.** Provider list price on every token including BYOK, budgets at team, project, key and user scope, trace drains, $5/month in free credits, team-wide ZDR at $0.10 per 1,000 requests. The gap: BYOK spend doesn't count toward budgets, so heavy BYOK users get incomplete spend visibility.

**TrueFoundry — the enterprise option with a published price list.** Developer is $0 for 50,000 requests/month and 3 users; Pro is $499/month for 1 million requests and 10 users; Pro Plus is $2,999/month for 1 million requests and 25 users (checked December 2026). Closest match to Portkey's enterprise governance if you want a price list instead of a sales cycle. Solo developers and small teams should skip it — LiteLLM or OpenRouter cover the same routing for far less.

**Kong AI Gateway — for teams already running Kong.** Konnect Plus starts at $25/month per serverless control plane ($200 hybrid, $500 dedicated) with 1 million requests included, plus $100/month per unique connected AI model, capped at five models on Plus, $200 per extra million requests. Governs LLM and REST API traffic in one place, which is its real selling point.

**Azure AI Gateway — for Microsoft shops, billing starts soon.** A standalone managed gateway promoted at Ignite 2026, running in 17 Azure regions with token-limit policies in front of Azure OpenAI and others. Every subscription gets 10,000 free requests/month; above that, $500/month per gateway for up to 10 million requests plus $20 per additional million — with paid billing starting January 1, 2027. If you're not on Azure, ignore it.

**Requesty — managed routing with EU data residency.** 5% pay-as-you-go markup on provider rates, guardrails that can mask PII and secrets before requests leave, spend caps. Note the BYOK limit: one key per provider, which matters when teams or environments need separate provider accounts.

**Helicone — not a migration destination right now.** Mintlify acquired Helicone in March 2026 and put it in maintenance mode: security fixes and new models, no new features. It's fine as an observability layer, but I wouldn't move a gateway dependency onto it.

**Self-hosting Portkey's own MIT gateway.** A legitimate option I'd be dishonest to leave out. You keep your existing routing and guardrail config at $0 in license cost, and the "Gateway 2.0" direction suggests enterprise features are flowing into the open-source build. What you give up is the hosted control plane, prompt management UI and the roadmap that a funded team was maintaining. Choose it over LiteLLM specifically when guardrails and role-based access are the requirement rather than an add-on.

## Migrating off Portkey without losing anything

Teams that move cleanly do four things first:

1. **Inventory credentials and model IDs.** Portkey moved Virtual Keys into Model Catalog, and its API uses model identifiers in `@provider-slug/deployment-name` form. List every service calling the Portkey endpoint, and map each destination model ID, provider credential and region explicitly.
2. **Record prompt versions.** A prompt is more than its text. Portkey's versioning treats a bare prompt ID as the published version, `@latest` as the most recent version including unpublished ones, and `@12` as version 12. Note which your production calls use, plus template variables and parameters, and verify how the new gateway selects versions.
3. **Understand your guardrails before you trust a replacement.** Portkey's checks evaluate the last message in the request, with synchronous checks for enforcement and asynchronous ones for observation. For streamed responses, output guardrails run after the stream completes and are informational only — they don't block. Write down what each check detects, whether it blocks or records, and test equivalents at the boundary.
4. **Export your logs before retention closes.** Log export is an Enterprise feature in JSONL, up to 50,000 logs per job. Split larger exports into jobs, and do it before the retention window runs out.

Then move one non-critical service to the new base URL with a new key, check outputs and latency, recreate fallbacks and budgets, and shift the rest one at a time. Keep Portkey running until the logs show zero traffic.

If your fallback behavior matters, one more thing: retry only 429 (honoring `retry-after`), 500, 504, 529 and connection failures with backoff. Never retry 400, 401, 403, 404 or 413 against a second provider — they're permanent, and the second provider rejects them the same way. And don't stack retry loops on top of SDK retries, which already handle transient failures twice.

## Questions people actually ask

**Is Portkey still available?** Yes, but only as Prisma AIRS AI Gateway through Palo Alto Networks enterprise sales. Self-serve plans are gone as of December 2026.

**What's the cheapest Portkey alternative?** LiteLLM, Bifrost and Apache APISIX at $0 self-hosted — you pay only servers and tokens, plus your operations time. Among hosted options, Cloudflare AI Gateway's core is free and Vercel takes zero markup. Vynaris is the cheapest *fee-charging* router at 3% dropping to 1%, and it's the one that shows you exactly what every request cost.

**Which alternative is closest to what Portkey did?** LiteLLM for the self-hosted routing-and-budgets combo; TrueFoundry for enterprise governance with a public price list.

**Does anything replace Portkey's prompt management one-for-one?** Not really. LiteLLM's prompt interface is experimental, and most gateways treat prompts as out of scope. Plan to keep a dedicated prompt tool next to your gateway.

**Is the AI gateway market itself stable?** Mostly, with churn. Gartner expects about 70% of software engineering teams building multimodel apps to use a gateway by 2028, up from 25% in 2025. But Portkey went to Palo Alto, Helicone went to Mintlify, and Stripe agreed to acquire OpenRouter in August 2026. If you're leaving Portkey because of an acquisition, check your next gateway hasn't just changed hands too — and favor options where the exit risk is low either way: an MIT-licensed self-hosted tool, or a prepaid model where you're never locked into a contract.

## Where that leaves you

If you want to self-host and absorb the operations cost, LiteLLM is the sensible default and Bifrost is the performance option. If you're already on Cloudflare or Vercel and your needs are simple, their gateways are free or zero-markup. If you're an enterprise buying governance, TrueFoundry or Kong fit. If you're on Azure, wait for or use Azure AI Gateway.

If you want a hosted router that doesn't take 5.5% off the top and doesn't treat your cost data as a black box, Vynaris is the one to try first — prepaid, no overages, a receipt on every call, and fees of 3% then 1% that you can verify against the ledger on day one. A $20 top-up is enough to test it against your real workload, and credit doesn't expire if it sits.

👉 [create a Vynaris account and get your API key](https://vynaris.com/?via=i7m8f9h4)
