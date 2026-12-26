<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/platforms/google-hotel-api.ts. Edit the config + re-run. -->

# Google Hotels API — search, availability & price data in one schema (2026)

StayingAPI is a hotel and vacation rental data API for apps and AI agents.

**[Get a free API key →](https://stayingapi.com/signup)** — free tier, no credit card.

SerpApi and SearchApi hand you a raw Google Hotels results page to parse. StayingAPI returns a normalized cross-OTA price comparison (the OTA rates Google Hotels lists for one property, plus a computed lowest and median) in the same schema you use for Airbnb, Booking, and Vrbo.

This repository is a resource hub for the modern **Google Hotels API**: REST endpoints, working code samples in six languages, and recipes you can copy in under five minutes. It is not a maintained SDK (the official typed client is [`@stayingapi/sdk`](https://stayingapi.com/docs/sdk)) — it is a curated set of examples and references that match the machine contract at [openapi.json](https://api.stayingapi.com/openapi.json). Every response is the same unified schema across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia, so one integration covers them all. A search only includes Expedia when platforms names it.

`Public status page` · `Failed calls cost 0 credits` · `Native MCP for AI agents` · `One unified schema`

---

## Quick start

Search live Google Hotel stays with one HTTPS call — a bearer token, no SDK, no partner approval.

```bash
curl -s "https://api.stayingapi.com/v1/search" \
  -G --data-urlencode "location=Split, Croatia" \
  --data-urlencode "platforms=google" \
  --data-urlencode "limit=5" \
  -H "Authorization: Bearer $STAYINGAPI_KEY" \
  | jq '.data[] | {platform, name, price}'
```

You get back the unified `{ "data": [...], "meta": {...} }` envelope. [Sign up](https://stayingapi.com/signup) for a free key, set `STAYINGAPI_KEY`, and the request runs as-is. Prefer to try before signing up? A `stay_test_` sandbox key returns deterministic fixtures at **zero cost**.

---

## What you can pull

The Google Hotel data surface maps to these REST endpoints — each one HTTPS call, returning the unified schema, billed only on success:

- **Search** — `GET /v1/search` — Cross-platform property discovery, merged into one schema.
- **Price** — `GET /v1/price` — A real price quote for one listing, for your dates and occupancy.
- **Price compare** — `GET /v1/price-compare` — Cross-OTA price comparison for one property — the flagship endpoint.
- **Availability** — `GET /v1/availability` — Day-by-day availability for a known listing over a date window.
- **Account** — `GET /v1/account` — Check your plan, credit balance and rate limit — programmatically.

For Google Hotels, availability gives open dates only (no minimum nights or check-in rules), and listing detail and reviews are not available: use Airbnb, Booking.com or Vrbo for those.

Full machine contract: [openapi.json](https://api.stayingapi.com/openapi.json). Per-endpoint references: [`endpoints/`](endpoints/).

**Ready to try?** [Get a free StayingAPI key →](https://stayingapi.com/signup).

---

## What you can build

- **Rate-shopping & meta-search apps** — Show travelers the cheapest rate among the OTAs Google Hotels lists for a property, with a clear lowest-vs-median signal: the engine of a meta-search experience in one call.
- **Price-drop monitoring & alerts** — Track a property and date range; fire a Slack, email, or Telegram alert when the min drops below a threshold. Failed or empty polls are free; every successful check is billed, even when the price did not move.
- **Travel-planning agents** — Give your AI agent a “find the cheapest rate” tool: it calls compare_prices, reads min and median, and recommends the lowest offer, across hotels and rentals.
- **Agency cheapest-rate reports** — Instead of checking four sites by hand, run one price-compare per property and send a cheapest-rate report with min / median for the whole shortlist.
- **Market-rate intelligence** — Aggregate min / median across a market and date range to map where rates sit — feed dashboards and pricing models with live cross-OTA data, not stale estimates.
- **Dynamic & competitive pricing** — Benchmark your nightly rate against the live cross-OTA median for comparable inventory and the same dates; feed a pricing engine that prices to the market, not a guess.

---

## Code examples by language

Six languages, each in its own folder under [`examples/`](examples/). Every snippet is one screen, uses the language's standard library or a single zero-friction dependency, and resolves to the same unified envelope.

- [curl](examples/curl/) · [Node.js](examples/node/) · [Python](examples/python/) · [Go](examples/go/) · [Ruby](examples/ruby/) · [PHP](examples/php/)

---

## Recipes

Ready-made automations built on Google Hotel data — importable n8n workflows and portable AI-agent skills. See [`recipes/`](recipes/) and the full [travel-workflows](https://github.com/stayingapi/travel-workflows) repo, or browse them rendered at [https://stayingapi.com/workflows](https://stayingapi.com/workflows).

---

## Pricing & credits

Every call bills against a credit balance. **Failed, empty and blocked calls are never billed**, and `stay_test_` sandbox calls are always free. The exact, current per-endpoint costs live on the [pricing page](https://stayingapi.com/pricing) and in the machine-readable [openapi.json](https://api.stayingapi.com/openapi.json) — this repo stays number-free so it never drifts.

---

## FAQ

### What is the best Google Hotels API for getting hotel prices programmatically?

Google has no public API for reading Google Hotels prices: its hotel programs (Hotel Center, the Hotel Prices integration) are for hotels and partners sending prices to Google. So developers choose between a SERP API such as SerpApi, SearchApi or DataForSEO, which returns the Google Hotels results page for you to parse, and an API that returns the prices already structured. StayingAPI is the second kind: /v1/price-compare takes a hotel name or Google hotel id and your dates and returns each offer Google Hotels lists (OTA, total price, currency, booking link) plus a computed min and median, in the same schema as Airbnb, Booking.com and Vrbo. Pick a SERP API if you need the whole results page; pick StayingAPI if you need comparable prices for a property.

### How is this different from SerpApi, SearchApi, or DataForSEO Google Hotels?

Those return a raw snapshot of the Google Hotels results page that you parse and price yourself. StayingAPI returns a normalized cross-OTA comparison: each OTA’s total price for one property plus a computed lowest (min) and median — in the same schema as Airbnb, Booking, and Vrbo. You get the answer, not a SERP to scrape.

### How does the cross-OTA price comparison work?

Give /v1/price-compare a property (by name or Google hotel id) and your dates. We resolve the property on Google Hotels, gather each OTA’s total price for the stay in your requested currency when Google supplies it (no conversion; a currency_passthrough warning tells you if Google used another currency), and return them as offers[] along with the computed min and median. One call, one schema.

### Which OTAs are compared?

Google Hotels is the backbone, and offers typically include the major OTAs it surfaces for a property, for example Google Hotels, Booking.com, and Expedia. Each offer carries its source (ota), total price, currency, and a booking link (usually through Google Hotels), so you can rank or display them directly.

---

## Related repositories

Part of the StayingAPI open resource set: one accommodation-data API across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia (a search only includes Expedia when platforms names it), with a REST API, a native MCP server and importable workflows.

- [airbnb-api](https://github.com/stayingapi/airbnb-api)
- [booking-com-api](https://github.com/stayingapi/booking-com-api)
- [vrbo-api](https://github.com/stayingapi/vrbo-api)
- [hotel-api](https://github.com/stayingapi/hotel-api)
- [travel-api](https://github.com/stayingapi/travel-api)
- [travel-skills](https://github.com/stayingapi/travel-skills)
- [hotel-mcp](https://github.com/stayingapi/hotel-mcp)
- [travel-workflows](https://github.com/stayingapi/travel-workflows)
- [airbnb-skills](https://github.com/stayingapi/airbnb-skills)
- [booking-com-skills](https://github.com/stayingapi/booking-com-skills)
- [vrbo-skills](https://github.com/stayingapi/vrbo-skills)
- [google-hotels-skills](https://github.com/stayingapi/google-hotels-skills)

- Website: <https://stayingapi.com> · Docs: <https://stayingapi.com/docs> · Status: <https://status.stayingapi.com>

---

**Get your free key — no card → <https://stayingapi.com/signup>** · [Docs](https://stayingapi.com/docs) · [Pricing](https://stayingapi.com/pricing) · [Status](https://status.stayingapi.com)

Built with [StayingAPI](https://stayingapi.com): live accommodation data across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia, normalized to one schema. REST + a native MCP server.

> StayingAPI is an independent service and is not affiliated with or endorsed by Google Hotel. Platform names are trademarks of their respective owners.
