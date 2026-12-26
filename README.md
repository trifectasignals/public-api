# Trifecta Signals — Public API

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-trifectasignals-public-api-cac4d078/badge.svg)](https://www.tensorblock.co/mcp/servers/github-trifectasignals-public-api-cac4d078)

We run [Trifecta Signals](https://trifectasignals.com), a small stock-market
research site. Alongside the site, we publish a set of data feeds that anyone
can use. They're free, they need no account and no API key, and this repo is
where we keep the docs and examples in one place.

If you build something with them, we'd like to hear about it. The only
condition is a credit link back to us, the way the feeds themselves do it:
"Data: Trifecta Signals" linking to the page for that feed.

The readings are published for education. They aren't financial advice.

## MCP server

The same readings are also available to AI assistants through a remote
[Model Context Protocol](https://modelcontextprotocol.io) (MCP) server.

- **Endpoint:** https://trifectasignals.com/mcp
- **Transport:** Streamable HTTP
- **Authentication:** none — no account and no API key
- **Access:** read-only

| Tool | What it returns |
| --- | --- |
| `get_put_call_ratio` | The latest settled CBOE put/call ratios — total, equity, index and S&P 500 — with the previous session's total and the 10-day average of the total |
| `get_fear_gauge` | The current Fear Gauge reading (0 to 100) with its zone, plus the previous reading, its date and zone, and the change |
| `get_oscillator` | The current Market Oscillator reading with its zone, plus the previous reading, its date and zone, and the change |
| `get_mcclellan` | The latest McClellan Oscillator readings: the NYSE-listed value and the full-market value, each with its previous reading, change and zone, plus the last 30 sessions for both |
| `get_vix` | The latest VIX close with the previous close, the change, the zone the close falls in, and where the close sits in the full history since 1990 (percentile and median), plus the last 30 closes |
| `get_liquidity` | The latest Federal Reserve liquidity readings: SOFR, the interest rate on reserve balances, overnight reverse repo take-up, Standing Repo Facility take-up, reserve balances and the Treasury General Account, each with its own as-of date, plus the SOFR spread over the reserve rate in basis points |
| `get_consumer_health` | The US consumer health dataset: 44 statistics on household debt, delinquency, income, employment, spending and credit conditions, as a compact summary of all 44 or in full detail by section or by single statistic |
| `get_inflation` | The latest US consumer price inflation readings: the headline all-items CPI and the core CPI (all items less food and energy), each with its index level and its 1-month and 12-month percent changes, plus the eight major CPI categories with their basket weights |
| `get_credit_health` | The Trifecta Credit Health score, a 0 to 100 gauge of corporate credit market health built from credit spreads, with its label and the published spreads behind it. A market indicator, not a personal credit score |
| `get_headline_stats` | The headline track-record statistic: the percentage of confirmed signals that gained 10 percent or more within 180 days of confirmation, and the date the figure is current as of |
| `get_sharpe_ratio` | The Sharpe ratio lookup for one US-listed stock or ETF: the 1-year and 3-year Sharpe ratio, annualized return and annualized volatility for each window |

### Connect it

**Claude** — add a custom connector named "Trifecta Signals" with the URL
`https://trifectasignals.com/mcp` and the authentication fields left empty.

**ChatGPT** — in developer mode, add the MCP server URL
`https://trifectasignals.com/mcp` with authentication set to "none".

**Gemini CLI** — add this to `settings.json`:

```json
{
  "mcpServers": {
    "trifecta-signals": {
      "httpUrl": "https://trifectasignals.com/mcp",
      "trust": true
    }
  }
}
```

Full documentation is on the [docs page](https://docs.trifectasignals.com/api/mcp),
and a step-by-step walkthrough is on the
[connect page](https://trifectasignals.com/mcp-connect).

## The feeds

| Feed | What you get | Updates | Docs page |
| --- | --- | --- | --- |
| [Fear Gauge](https://trifectasignals.com/fear-gauge.json) | A daily US market sentiment score, 0 (extreme fear) to 100 (extreme greed), with components, recent readings, and history | After every market close | [trifectasignals.com/fear-gauge](https://trifectasignals.com/fear-gauge) |
| [Oscillator](https://trifectasignals.com/oscillator.json) | A daily market oscillator on a −30 to +30 scale, with recent readings and history | After every market close | [trifectasignals.com/oscillator](https://trifectasignals.com/oscillator) |
| [Consumer Health](https://trifectasignals.com/consumer-health-data.json) | 44 US household statistics — debt, delinquency, income, saving, jobs, sentiment, credit conditions — each as published by its source agency, with its as-of period and source | As the agencies publish | [trifectasignals.com/consumer-health](https://trifectasignals.com/consumer-health) |
| [Sharpe lookup](https://trifectasignals.com/sharpe-lookup.json) | Precomputed 1-year and 3-year Sharpe ratios for US stocks and ETFs, with the annualized return and volatility behind each ratio | Daily | [trifectasignals.com/sharpe-ratio](https://trifectasignals.com/sharpe-ratio) |
| [Credit Health](https://trifectasignals.com/api/credit-score) | A single 0–100 score for US credit conditions, with the label and the tier spreads behind it | Daily | [trifectasignals.com/credit-spreads](https://trifectasignals.com/credit-spreads) |


The full machine-readable spec for the live feeds is in
[`openapi.yaml`](openapi.yaml). A ready-to-import Postman collection is in
[`postman_collection.json`](postman_collection.json).

## Embeds

Two of the feeds also come as widgets you can drop into a page with a single
iframe. They update themselves after every close, and they carry their own
small credit line, which is the whole deal.

Fear Gauge, full size (640 × 190):

```html
<iframe src="https://trifectasignals.com/embed/fear-gauge?variant=full&theme=dark"
  width="640" height="190" style="border:0" loading="lazy"
  title="Trifecta Fear Gauge"></iframe>
```

There are also a badge (350 × 54), a one-line strip, and a bands panel
(680 × 470) — change `variant` to `badge`, `strip`, or `bands`. The
Oscillator widget is at `https://trifectasignals.com/embed/oscillator` and
takes `theme=dark` or `theme=light`. Working examples are in
[`examples/embed.html`](examples/embed.html).

## A quick example

```bash
curl https://trifectasignals.com/fear-gauge.json
```

```json
{
  "gauge": "Trifecta Fear Gauge",
  "value": 42.76,
  "zone": "Fear",
  "asOf": "2026-12-18"
}
```

## Basic Terms

- Free for any use, personal or commercial.
- Credit Trifecta Signals and link back to the feed's page where you can.
- The data is provided as-is, without warranty. Agency statistics are carried
  as the agencies publish them, and they revise their figures on their own
  schedules.
- If a feed's shape ever has to change, we'll note it on the
  [/api page](https://trifectasignals.com/api) first.

Questions and corrections are welcome at support@trifectasignals.com.

— The Trifecta Signals team

## Rights

© 2026 Sappen LLC. All rights reserved.

This repository and its documentation are proprietary. They are published so
anyone can read and follow them, not as open source, and no license is granted
to copy or redistribute the repository itself. The data feeds are a different
matter: using the data stays free for any use under Basic Terms above. Nothing
here licenses the methods or software that produce the readings, which are not
published.
