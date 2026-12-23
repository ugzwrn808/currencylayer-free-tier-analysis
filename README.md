# Free Currency Conversion API: What Currencylayer Actually Gives You for Free, Where It Falls Short, and When the Paid Plans Are Worth It

Almost every "free currency conversion API" search ends the same way: you find a service, sign up, hit a key against a wall of limits, and then spend an hour figuring out whether the paid plan is a ripoff. This article walks through Currencylayer — the currency API sold on APILayer — with its real plan table, its real free-tier restrictions, and a fair comparison against the genuinely free no-key APIs you'll also find in the search results. By the end you should know exactly whether to grab the free key, skip to a no-key alternative, or pay.

One thing upfront so there's no awkward surprise later: the APILayer links in this article are affiliate links. If you subscribe through one, I earn a commission at no extra cost to you. Everything below is checked against the official pricing and documentation pages, and I've pointed out where the free tier genuinely doesn't cut it.

## Currencylayer plans at a glance

All prices are monthly, straight from the official plan table:

| Plan | Price | Requests/month | Update frequency | What it unlocks |  |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 100 | Daily | Live rates, historical rates, currency list — USD as base only, non-commercial | [ claim the free key](https://apilayer.com?fpr=li-5f6bd9) |
| Basic | $14.99 | 10,000 | Hourly | Adds currency conversion, source-currency switching, commercial use | [ start Basic](https://apilayer.com?fpr=li-5f6bd9) |
| Enterprise | $59.99 | 100,000 | Every 10 minutes | Adds timeframe queries (date ranges up to 365 days) | [ start Enterprise](https://apilayer.com?fpr=li-5f6bd9) |
| Enterprise+ | $99.99 | 500,000 | Every 60 seconds | Adds change data and bid/ask spread | [ start Enterprise+](https://apilayer.com?fpr=li-5f6bd9) |
| Custom | Contact sales | Unlimited | Every 60 seconds | High-volume pricing | [ request a custom plan](https://apilayer.com?fpr=li-5f6bd9) |

If you already know you need hourly updates and a non-USD base, the Basic plan is the entry point — [👉 you can subscribe to Currencylayer Basic here](https://apilayer.com?fpr=li-5f6bd9). If you're still weighing it up, keep reading; the rest of this article is the reasoning.

## What the free plan actually includes

The free plan is real: $0, no payment details, 256-bit HTTPS encryption, and three working endpoints:

- `/live` — real-time rates for 170+ world currencies and precious metals, quoted as midpoint values aggregated from multiple commercial forex sources and banks
- `/historical` — rates for any specific past date, with history going back to 1999
- `/list` — supported currency codes and names

Authentication is an `access_key` query parameter you get after signup. A typical call looks like `https://api.currencylayer.com/live?access_key=YOUR_ACCESS_KEY`.

Now the restrictions, because they matter more than the features:

1. **100 requests a month.** That's roughly three calls a day. Fine for a cron job that caches rates once daily; useless for a live converter with real traffic.
2. **USD as the only source currency.** You can't request rates against EUR, GBP, or anything else — that's a Basic-plan feature.
3. **No conversion endpoint.** `/convert` doesn't exist for you until Basic. On the free plan you get rates and do the multiplication yourself.
4. **Non-commercial.** The free tier is for evaluation and personal projects. Commercial use requires Basic or above.
5. **Daily updates.** The free plan refreshes once a day. The 10-minute and 60-second windows are Enterprise features.

Independent trackers that log free-tier terms have flagged Currencylayer's free quota as too small to matter on its own, and I'd agree with that verdict. Treat the free plan as a way to validate that the data quality, response format, and endpoint design fit your project before you pay — not as a free production tier.

One genuinely useful free-tier detail: a request counts once no matter how many currencies or endpoints it touches, so one `/live` call covering your full currency list burns a single request out of your 100.

## The competition, honestly assessed

Your search results will surface two very different kinds of "free," and it's worth being clear about which is which.

**Free with an API key and a monthly quota.** ExchangeRate-API gives 1,500 free requests a month. FreeCurrencyAPI gives 1,000 (its own FAQ insists the real figure is 1,000, not the 5,000 some third-party articles claim). Open Exchange Rates gives 1,000. Fixer gives just 100. Of these, note that FreeCurrencyAPI's free plan is explicitly hobby-and-personal only — commercial use requires its paid sibling. Currencylayer's 100 sits at the bottom of this group on volume, but it's the only one in the group that includes historical rates on the free plan and covers precious metals alongside fiat currencies.

**Free with no key at all.** These are the honest answer for a lot of projects, and I'd be doing you a disservice not to say so:

- **Frankfurter** — unlimited requests, no key, European Central Bank daily rates, roughly 30 currencies. The best choice if ECB daily reference rates are good enough, and for most display widgets they are.
- **Currency Exchange Tool** — 100+ currencies at live mid-market rates pulled from Yahoo Finance on each request, no monthly cap, per-minute rate limiting, historical data up to five years.
- **irfanokr/currency-api** — open source, 170+ currencies including crypto and metals, daily updates served as static JSON files over a CDN, public domain license.
- **moneymorph** — open source, latest rates and conversion only, explicitly no historical or time-series data.

If your project needs nothing more than today's rates and a bit of headroom, one of these no-key APIs will cost you nothing and no signup. I'm not linking to them — pick whichever fits and move on.

## So why would anyone pay Currencylayer?

Because there's a cluster of requirements the no-key APIs either don't meet or explicitly refuse, and this is where the paid ladder starts making sense:

- **Commercial use from $14.99/month.** The no-key options have unclear or restrictive commercial terms; Currencylayer makes commercial use a paid-plan feature with a clear line.
- **Base currency other than USD.** Free plan locks you to USD; Basic and above let you switch the source currency.
- **Hourly to 60-second updates.** Frankfurter and most quota-based free tiers update daily. If you're building anything where intraday drift matters, you need the 10-minute (Enterprise) or 60-second (Enterprise+) window.
- **Timeframe and change queries.** Rates across a date range up to 365 days per request is an Enterprise feature; change margins and percentages, plus bid/ask spread data, sit at Enterprise+. Most competitors don't offer equivalent endpoints at any price.
- **Data quality.** Rates are aggregated from multiple forex providers with a validation-and-fallback algorithm, precision to six decimal places, and the company reports roughly 99.9% average uptime over twelve months with a public status page.

The overage pricing is also worth reading before you subscribe, because it tells you what happens when you exceed your quota rather than getting cut off. On Basic, extra requests bill at $0.005996 each; on Enterprise it's $0.0023996, and on Enterprise+ $0.00079992. If your traffic is spiky, that predictability beats a hard 403.

For context on value: ExchangeRate-API's Pro tier sells 30,000 requests for $10, and its Business tier at $30/month updates every 5 minutes — both cheaper than Currencylayer's equivalents. If raw request volume per dollar is your only criterion, that rival wins. If you need timeframe queries, metals, or 60-second updates, Currencylayer has endpoints the other simply doesn't list. Match the endpoint list to your feature list before matching prices.

## A straightforward decision guide

- **Personal widget, dashboard hobby project, rates checked once a day:** use a no-key API (Frankfurter first). Zero cost, zero signup, done.
- **Prototype or evaluation, need to test conversion logic against professional-grade data, historical date lookups, metals quotes:** Currencylayer's free plan covers /live, /historical and /list with HTTPS — [👉 get the free key here](https://apilayer.com?fpr=li-5f6bd9) and be ready to move within 100 requests.
- **Commercial product, non-USD base, hourly refresh:** Basic at $14.99/month is the minimum viable plan, and it's the cheapest tier that includes /convert.
- **Date-range analysis or backtesting:** Enterprise, because /timeframe only exists there — and remember the 365-day cap per request.
- **Trading-adjacent tooling where the rate moves matter:** Enterprise+ for 60-second updates, change data, and bid/ask spreads.
- **Anything above roughly 500,000 requests/month:** contact sales for Custom instead of stacking overage fees.

One practical note on renewals: these are standard monthly subscriptions at the listed prices with no first-year discount gimmick, so the bill you see in the table is the bill you'll keep getting. That's a feature — you can budget against it — but if your usage grows, check whether the next tier up beats your overage charges. On Basic, more than about 2,500 overage requests a month already costs more than upgrading to Enterprise.

## Getting started

Signup takes an email and hands you an access key immediately. Start with `/live` and one `/historical` call to confirm the data shape fits your stack — the API is plain JSON and works with anything that can issue an HTTPS GET. If the free tier's limits bite within your first week, that's your answer: you're a paid-plan user, and the $14.99 Basic plan is the honest price of running a currency feature in a real product.

[👉 Set up your Currencylayer API key on APILayer](https://apilayer.com?fpr=li-5f6bd9)
