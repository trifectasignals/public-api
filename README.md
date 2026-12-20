# Trifecta Signals — Public API

We run [Trifecta Signals](https://trifectasignals.com), a small stock-market
research site. Alongside the site, we publish a set of data feeds that anyone
can use. They're free, they need no account and no API key, and this repo is
where we keep the docs and examples in one place.

If you build something with them, we'd like to hear about it. The only
condition is a credit link back to us, the way the feeds themselves do it:
"Data: Trifecta Signals" linking to the page for that feed.

The readings are published for education. They aren't financial advice.

## The feeds

| Feed | What you get | Updates | Docs page |
| --- | --- | --- | --- |
| [Fear Gauge](https://trifectasignals.com/fear-gauge.json) | A daily US market sentiment score, 0 (extreme fear) to 100 (extreme greed), with components, recent readings, and history | After every market close | [trifectasignals.com/fear-gauge](https://trifectasignals.com/fear-gauge) |
| [Oscillator](https://trifectasignals.com/oscillator.json) | A daily market oscillator on a −30 to +30 scale, with recent readings and history | After every market close | [trifectasignals.com/oscillator](https://trifectasignals.com/oscillator) |
| [Consumer Health](https://trifectasignals.com/consumer-health-data.json) | 44 US household statistics — debt, delinquency, income, saving, jobs, sentiment, credit conditions — each as published by its source agency, with its as-of period and source | As the agencies publish | [trifectasignals.com/consumer-health](https://trifectasignals.com/consumer-health) |
| [Sharpe lookup](https://trifectasignals.com/sharpe-lookup.json) | Precomputed 1-year and 3-year Sharpe ratios for US stocks and ETFs, with the annualized return and volatility behind each ratio | Daily | [trifectasignals.com/sharpe-ratio](https://trifectasignals.com/sharpe-ratio) |
| Credit Score | A single 0–100 score for US credit conditions, with the label and the tier spreads behind it | — | [trifectasignals.com/credit-spreads](https://trifectasignals.com/credit-spreads) |

The Credit Score endpoint (`GET https://trifectasignals.com/api/credit-score`)
is built and ships with the next update of our
[/api page](https://trifectasignals.com/api). It isn't live yet, so it isn't in
the OpenAPI spec. We'll add it here the day it goes live rather than document
an endpoint that doesn't answer.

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

## Terms, in plain words

- Free for any use, personal or commercial.
- Credit Trifecta Signals and link back to the feed's page where you can.
- The data is provided as-is, without warranty. Agency statistics are carried
  as the agencies publish them, and they revise their figures on their own
  schedules.
- If a feed's shape ever has to change, we'll note it on the
  [/api page](https://trifectasignals.com/api) first.

Questions and corrections are welcome at support@trifectasignals.com.

— The Trifecta Signals team
