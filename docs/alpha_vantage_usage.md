# Alpha Vantage Usage Overview

This document explains how the project integrates with the Alpha Vantage API, how much data is fetched per run, where the NASDAQ-100 universe is defined, how prices are cached, and what limitations exist today. It also provides recommendations for staying within the free API tier.

## 1. Scripts that call the Alpha Vantage API

| Script | Purpose | Requests per full execution |
| ------ | ------- | ---------------------------- |
| `data/get_daily_price.py` | Fetches **TIME_SERIES_DAILY** data for every enabled symbol and writes `data/daily_prices_<SYMBOL>.json` files. | 102 requests (101 NASDAQ-100 components + `QQQ`). |
| `data/get_interdaily_price.py` (optional) | Fetches **TIME_SERIES_INTRADAY** data on the same symbol set. Not invoked by default but repeats the same 102-call loop. | 102 requests. |

Each script iterates through the full symbol list, issuing one request per symbol. The scripts do not batch or reuse results across runs, so a fresh execution always incurs 102 API calls.

## 2. Run flow and request volume

`main.sh` is the orchestration entry point. At startup it executes:

```bash
cd ./data
python get_daily_price.py
python merge_jsonl.py
```

Because `get_daily_price.py` runs on every invocation of `main.sh`, **every complete trading run starts by making 102 Alpha Vantage requests**. After the fetch step finishes, the trading agent itself works exclusively with previously downloaded local files (`data/daily_prices_*.json` and the merged `data/merged.jsonl`). No further Alpha Vantage calls are made during the trading loop.

## 3. Stock universe definition

The NASDAQ-100 universe (101 stocks plus `QQQ`) is hard-coded in two locations:

- `prompts/agent_prompt.py` – used when constructing prompt context for the LLM agent.
- `agent/base_agent/base_agent.py` (`BaseAgent.DEFAULT_STOCK_SYMBOLS`) – the default list used whenever a custom symbol list is not provided.

The list currently contains the following tickers:

```
NVDA, MSFT, AAPL, GOOG, GOOGL, AMZN, META, AVGO, TSLA,
NFLX, PLTR, COST, ASML, AMD, CSCO, AZN, TMUS, MU, LIN,
PEP, SHOP, APP, INTU, AMAT, LRCX, PDD, QCOM, ARM, INTC,
BKNG, AMGN, TXN, ISRG, GILD, KLAC, PANW, ADBE, HON,
CRWD, CEG, ADI, ADP, DASH, CMCSA, VRTX, MELI, SBUX,
CDNS, ORLY, SNPS, MSTR, MDLZ, ABNB, MRVL, CTAS, TRI,
MAR, MNST, CSX, ADSK, PYPL, FTNT, AEP, WDAY, REGN, ROP,
NXPI, DDOG, AXON, ROST, IDXX, EA, PCAR, FAST, EXC, TTWO,
XEL, ZS, PAYX, WBD, BKR, CPRT, CCEP, FANG, TEAM, CHTR,
KDP, MCHP, GEHC, VRSK, CTSH, CSGP, KHC, ODFL, DXCM, TTD,
ON, BIIB, LULU, CDW, GFS, QQQ
```

All 102 symbols are processed every day. There is **no subset selection, staggering, or per-symbol throttling** in the fetch scripts.

## 4. Caching and downstream usage

1. **Per-symbol JSON files** – `data/get_daily_price.py` writes `data/daily_prices_<SYMBOL>.json` (plus an extra `data/Adaily_prices_QQQ.json`). These files contain raw Alpha Vantage payloads.
2. **Merged dataset** – `data/merge_jsonl.py` consolidates every `daily_prices_*.json` file into `data/merged.jsonl`, normalizing field names (e.g., `1. open` → `1. buy price`).
3. **MCP access** – `agent_tools/tool_get_price_local.py` exposes a `get_price_local` MCP tool that reads `data/merged.jsonl` to serve OHLCV data to agents.
4. **Trading utilities** – `tools/price_tools.py` parses `data/merged.jsonl` for opening/closing prices, portfolio initialization, and profit calculations.

The end-to-end flow ensures that, after the initial fetch phase, the agent reads prices exclusively from cached local data.

## 5. Current limitations

- **No rate limiting** – the scripts immediately iterate over all symbols, ignoring Alpha Vantage’s per-minute and daily caps.
- **No batching or retries** – every request is standalone; there is no pause between calls and no retry/backoff logic for the common "Thank you for using Alpha Vantage" throttling response.
- **No incremental updates** – `get_daily_price.py` does not detect unchanged symbols or skip files that already contain the latest date. Each run re-downloads every symbol.

## 6. Recommendations for staying within the 25-call/day free tier

To avoid hitting Alpha Vantage limits, consider the following mitigations:

1. **Throttle requests** – introduce explicit delays or a token bucket so that each run issues ≤ 25 calls (e.g., fetch only once every four days or spread calls across multiple hours).
2. **Cache unchanged symbols** – check the latest date in each `daily_prices_<SYMBOL>.json` file and skip downloads when the newest bar is already present.
3. **Stagger updates** – rotate through subsets of symbols on different days (e.g., 25/day across a four-day cycle) so that every symbol is refreshed weekly instead of daily.
4. **Implement incremental fetching** – use Alpha Vantage’s full history only once, then request an "update" endpoint or alternative data source that supports partial refreshes.
5. **Upgrade the data plan or swap providers** – for uninterrupted daily coverage of all 102 symbols, upgrade to a higher Alpha Vantage tier or integrate a data vendor with higher free limits.

These strategies will help keep the system operational without exceeding the API’s 25-call/day free plan while retaining the benefits of the existing caching pipeline.
