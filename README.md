# OddsRelay

Odds API for bookmakers in the UK & Ireland and 20 more regions: raw prices everywhere, and UK and Irish books, bet365 included, matched to Betfair, Smarkets and Matchbook lay prices. Matched boards, raw prices, in-play prices and historical odds as JSON, over one REST API. History runs from 17 October 2026 in the UK & Ireland and from 16 November 2026 (bookmakers only) in the other regions.

## Get a key

Sign up at [app.oddsrelay.io/signup](https://app.oddsrelay.io/signup) and copy your key from the dashboard.
Free gives you 50,000 tokens for 14 days from sign-up, with no card, then no tokens until you choose a plan, on the same key. [Plans and token prices](https://oddsrelay.io/pricing).
Paid plans are for personal use. Any business, even one using the data only in-house, and any product that serves other people runs on Enterprise; a business can try the data on Free first.

## Code

| Repository | What it is |
|---|---|
| [oddsrelay-python](https://github.com/oddsrelay/oddsrelay-python) | The Python client, `pip install oddsrelay` |
| [oddsrelay-js](https://github.com/oddsrelay/oddsrelay-js) | The JavaScript and TypeScript client, `npm install oddsrelay` |
| [oddsrelay-r](https://github.com/oddsrelay/oddsrelay-r) | The R client |
| [oddsrelay-mcp](https://github.com/oddsrelay/oddsrelay-mcp) | An MCP server that gives Claude, Cursor and other AI assistants read access, with a token cap |
| [oddsrelay-sheets](https://github.com/oddsrelay/oddsrelay-sheets) | Formulas and a template spreadsheet for Google Sheets |
| [examples](https://github.com/oddsrelay/examples) | Short programs to copy, one folder each |
| [odds-board](https://github.com/oddsrelay/odds-board) | An odds board with price alerts, to run under your own name. A recorded day plays with no key |
| [arbitrage-betting-finder](https://github.com/oddsrelay/arbitrage-betting-finder) | Arbitrage between bookmakers, price drops and extra places in Python. A recorded day runs with no key |
| [uk-horse-racing-odds](https://github.com/oddsrelay/uk-horse-racing-odds) | UK and Irish horse racing odds as CSV files. A recorded day needs no key, and a Python program writes today's |

The code is MIT licensed and follows the public OpenAPI file. The recorded day in the last three is under CC BY 4.0.

## Docs

[Libraries and tools](https://oddsrelay.io/docs/libraries), the [docs](https://oddsrelay.io/docs), the [API reference](https://oddsrelay.io/docs/reference) and the [OpenAPI file](https://api.oddsrelay.io/v2/openapi.json).

Website: [oddsrelay.io](https://oddsrelay.io). Contact: hello@oddsrelay.io
