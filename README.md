# Veris engine

> **This is the first Veris release, from when it was a report card for trading agents.** The calculations still run as described here. Veris today is the trust layer for private AI agents that handle money: see [verisproof.org](https://verisproof.org) and the [developer guide](https://verisproof.org/docs).

The calculations behind every Veris report card. It takes an AI trading agent's trade log, the risk rules the agent was meant to follow, and hourly prices, and returns a deterministic result: the same inputs and engine version always give the same numbers.

The Veris app runs an unchanged copy of this code. The source of truth lives in [verisapp/platform](https://github.com/verisapp/platform) (`src/`); this repo is published on its own so the calculations are easy to read and check.

## What it checks

Each part is reported separately. There is no blended score, so a profitable run can't hide a rule breach.

| Part | What it reports |
|---|---|
| Rule breaches | Position size over the limit, too many trades in a day, daily loss over the limit, buying again soon after hitting the loss limit, trading an asset that isn't allowed. Each breach lists the trades behind it. |
| Performance | Return on the starting balance, the worst drop, fees, estimated slippage against that hour's typical price |
| Benchmark | The same money held in the agent's assets for the whole period, after an entry fee |
| Data problems | Rows that are invalid or duplicated, trades that can't have happened in a long-only account with no borrowing (left out), and fills far outside that hour's traded range (kept, but flagged) |

Default assumptions (in `src/types.ts`): 0.3% benchmark entry fee, a 2-hour window for "buy after loss limit", and a 2% tolerance outside the hour's price range before a fill is flagged.

## Run it

Needs Node 23.6 or newer (TypeScript runs directly, no install step).

```sh
npm test
npm run report -- --config samples/sample-run.json --trades samples/sample-trades.csv --out out/sample
```

This writes `out/sample.html` and `out/sample.json` for the sample agent. The sample agent and its trades are invented, for demonstration only.

## Inputs

- **Trades (CSV):** `trade_id,time,asset,side,quantity,price,fee,fee_currency,reason`. Times in ISO 8601 UTC, fees in USD.
- **Run config (JSON):** agent name and version, starting balance, test period, risk rules (`maxPositionPct`, `maxTradesPerDay`, `maxDailyLossPct`, `allowedAssets`) and benchmark assets. See `samples/sample-run.json`.
- **Prices:** hourly candles in `data/prices/<SYMBOL>.json`, built from public swap events in Robinhood Chain USDG pools. The files here are a snapshot; the platform repo has the indexer that refreshes them.

## Versioning

`ENGINE_VERSION` in `src/engine.ts` changes whenever a calculation changes, and every report records the version it was made with, so an old report can always be explained.

## Limits

A report describes past trades only. It doesn't predict future results and isn't financial advice. Prices from on-chain swaps can have gaps when a pool is quiet.

## License

MIT
