---
name: wealtharena-cli
description: "Use the Wealth Arena CLI (wac/wa) for Indian financial markets (NSE/BSE): live quotes, technical analysis, Option Chain with Greeks & historical replay, Call vs Put OI buildup, GEX gamma flips, algorithmic backtests, paper trading, and quota usage."
---

# Wealth Arena CLI (`wac` / `wa`) — Agent Operating Guide

The Wealth Arena CLI is a high-performance terminal interface and Model Context Protocol (MCP) companion designed for quantitative traders and autonomous AI coding agents (Claude Code, Gemini CLI, Cursor, Antigravity, OpenCode).

Both `wa` and `wac` (and `wealtharena-cli`) are identical, interchangeable binary aliases.

---

## 1. Core Operating Principles

1. **Token Efficiency (`--md` Default)**:
   - By default (or with `--md`), `wac` formats all command outputs as token-dense GitHub Flavored Markdown (GFM) tables and cards.
   - Conserves **60%–80% context tokens** compared to verbose raw JSON envelopes.
   - Pass `--json` only when piping directly into `jq`, custom shell pipelines, or automated JSON parsers.
   - AI-tagged calls (`--ai` or `--actor <name>`) with `--json` return a reduced envelope (status/message dropped on success, data intact; errors verbatim).

2. **Data Authenticity (Fail-Honest Mandate)**:
   - Reconstructing, synthesizing, or interpolating missing market data is strictly forbidden.
   - If market snapshots, Greek baselines, or contract metrics are missing or corrupted at the source, surface honest empty states (`-` or `N/A`). Never fabricate placeholder values.

3. **Execution Safety (Live Gate)**:
   - Paper trading is free and unrestricted for experimentation: `wac paper ...`
   - Live broker order placement strictly refuses without `--live --yes` and margin pre-checks: `wac live ...`

---

## 2. Compute Credit Weights

Every authenticated API request consumes credits based on backend compute cost. Free control-plane requests are never billed:
*(Note: Credit weights reflect backend compute tiers and operational costs; refer to `wac usage` for active quota status.)*

| Credit Weight | API & CLI Category | Representative Commands |
|:---|:---|:---|
| **0 Credits** | Control Plane & Reachability | `wac conn` (alias `wac status`), `wac login`, `wac logout`, `wac usage`, `wac plans`, `wac flags list`, `wac skill` |
| **1 Credit** | Lightweight Lookups | `wac market quote`, `wac market depth`, `wac me`, `wac broker status`, `wac market search` |
| **5 Credits** | Analytical Compute | `wac chain snapshot` (live, `--date` replay, or `--hide-illiquid`), `wac chain liquidity`, `wac gex`, `wac market history`, `wac analysis`, `wac institutional`, `wac strategy list`, `wac backtest trades`, `wac paper sessions|analytics|orders|logs|start|stop|flatten|cancel`, Pre-Open Gap analysis |
| **10 Credits** | Bulk Analytics | Bulk multi-strike scans, `wac call-put-oi` (alias `wac oi-buildup`), `wac exposure-matrix` (alias `wac gex-heatmap`), `wac chain-bulk`, `wac backtest history` |
| **20 Credits** | High Compute Engine | Quantitative Backtesting Engine v2 runs (`wac backtest run`) & single-shot Execution v2 strategy evaluation (`wac paper execute`) |

---

## 3. High-Frequency Command Recipes

```bash
# 0. Check Server Liveness & Reachability (Public /health, no login, 0 credits)
wac conn
# (alias: wac status)

# 1. Check Remaining Compute Credits & Cycle Pacing
wac usage

# 2. Inspect Active Session Identity & Roles
wac me

# 3. Real-Time Market Quote
wac market quote --symbol NSE:NIFTY50-INDEX

# 4. Market Depth (5-Level Level 2 Orderbook)
wac market depth --symbol NSE:RELIANCE-EQ

# 4b. Search Instruments (exact --type: EQ | INDEX | FUTIDX | FUTSTK | OPTIDX | OPTSTK | COMMODITY | All)
wac market search --query RELIANCE --type EQ --limit 10
wac market search --underlying NIFTY --type OPTIDX --limit 20

# 5. Live Option Chain with Greeks (10 strikes around ATM; --hide-illiquid filters illiquid/one-sided/dead legs)
wac chain snapshot --symbol NIFTY --strikes 10
wac chain snapshot --symbol NIFTY --strikes 15 --hide-illiquid

# 5b. Option Chain Low Liquidity Detector (regimes, coded flags, ADR-0002 diagnostics)
wac chain liquidity --symbol NIFTY --strikes 20 --profile auto

# 6. Specific Expiry Option Chain Snapshot
wac chain snapshot --symbol NIFTY --expiry 2026-11-26 --strikes 10

# 6b. Stored Historical Chain Replay (point-in-time; --time defaults to 15:30 IST)
wac chain snapshot --symbol NIFTY --date 2026-11-18 --time 14:45 --strikes 10

# 6c. Call vs Put OI Analysis (10 credits; alias: wac oi-buildup; omit --date to resolve the latest stored session)
wac call-put-oi --symbol NIFTY --timeframe 15m --limit 10
wac call-put-oi --symbol NIFTY --timeframe 3m --date 2026-11-18 --range-start 24000 --range-end 24500

# 6d. Gamma Exposure (5 credits) & Multi-Expiry Exposure Matrix (10 credits; alias: wac gex-heatmap)
wac gex --symbol NIFTY --strikes 20
wac exposure-matrix --symbol NIFTY --metric gex --strikes 15 --max-expiries 6
wac exposure-matrix --symbol NIFTY --metric vex --strikes 15
wac exposure-matrix --symbol NIFTY --metric dex --formula pct --strikes 15

# 7. Historical OHLCV Candle Bars (Omit --date for latest session incl. weekends/off-hours)
wac market history --symbol NSE:NIFTY50-INDEX --resolution 15m --limit 50
wac market history --symbol NSE:NIFTY50-INDEX --resolution 15m --date 2026-11-13

# 8. Multi-Timeframe Technical & Regime Analysis
wac analysis --symbol NSE:NIFTY50-INDEX --timeframe 15m

# 8b. Institutional Positioning & Session Volume Profile (POC / VAH / VAL)
wac institutional overview --symbol NSE:NIFTY50-INDEX
wac institutional summary --date 2026-11-13
wac institutional timeseries --participant FII --limit 15
wac institutional leaderboard --month 2026-11
wac institutional volume-profile --symbol NSE:NIFTY50-INDEX

# 9. Check Broker Connectivity (Fyers, Zerodha, INDmoney)
wac broker status

# 10. Backtesting Engine v2 & Strategy Capabilities (saved strategy OR inline wa_* indicator strategy_definition)
wac strategy capabilities
wac strategy list
wac backtest run --payload '{"symbol":"NSE:NIFTY50-INDEX","timeframe":"15m","initial_capital":100000,"segment":"NSE_EQ_INTRADAY","slippage_bps":10,"bar_execution_path":"CONSERVATIVE","strategy_definition":{"schema_version":1,"instrument":"NSE:NIFTY50-INDEX","direction":"long","analysis":{"indicators":[{"alias":"rsi","id":"wa_rsi","timeframe":"15m","params":{"period":14}}]},"entry":{"kind":"comparison","fact":{"source":"indicator","timeframe":"15m","field":"rsi.value"},"operator":"lt","value":30},"exit":{"kind":"comparison","fact":{"source":"indicator","timeframe":"15m","field":"rsi.value"},"operator":"gt","value":70}}}'
wac backtest history --limit 15
wac backtest trades --id <backtest-uuid>

# 11. Execution System v2 (PAPER Mode Only for AI Agents — saved strategy_id OR inline wa_* strategy_definition)
wac paper sessions --limit 25
wac paper analytics --session <session-uuid>
wac paper orders --limit 25
wac paper logs --session <session-uuid> --limit 25
wac paper execute --payload '{"strategy_name":"Quick RSI 14","environment":"PAPER","lot_size":50,"segment":"NSE_EQ_INTRADAY","strategy_definition":{"schema_version":1,"instrument":"NSE:NIFTY50-INDEX","direction":"long","analysis":{"indicators":[{"alias":"rsi","id":"wa_rsi","timeframe":"15m","params":{"period":14}}]},"entry":{"kind":"comparison","fact":{"source":"indicator","timeframe":"15m","field":"rsi.value"},"operator":"lt","value":30},"exit":{"kind":"comparison","fact":{"source":"indicator","timeframe":"15m","field":"rsi.value"},"operator":"gt","value":70}}}'
wac paper order --payload '{"legs":[{"symbol":"NSE:NIFTY2710525850CE","side":"BUY","quantity":65},{"symbol":"NSE:NIFTY2710524800PE","side":"BUY","quantity":65}],"setup_name":"AI Strangle","thesis":"Long gamma breakout"}'
wac paper close --payload '{"trade_id":"<trade-uuid>"}'
wac paper start --payload '{"strategy_id":"<uuid>","environment":"PAPER","capital":1000000,"poll_interval_seconds":15}'
wac paper flatten --session <session-uuid>
wac paper stop --session <session-uuid>
wac paper reset --capital 1000000

# 12. View Canonical Catalog of Subscription Tiers & Capabilities
wac plans
```

---

## 4. Exit Codes, Error Catalog & Diagnostics

### Format Contract: Sanitized `--md` vs Verbatim `--json`

- **`--md` (Default for Humans & AI Agents)**: Sanitized presentation layer. Strips raw payload braces, redacts sensitive bearer tokens/credentials, intercepts internal stack traces and database errors, and renders safe GitHub-style markdown alert cards with an actionable remediation and a support handle (`Reference: req_...`).
- **`--json` (Verbatim for Pipelines & JQ)**: Strictly verbatim by contract. Returns the exact raw HTTP status and structured error envelope without modification so machine consumers can inspect `error_code`, `status_code`, and `metadata`. (When `--ai` or `--actor` is set, success envelopes drop top-level `status` and `message` to conserve context, while error envelopes remain completely verbatim).

### Process Exit Codes & Recovery

The CLI communicates execution states deterministically via standard process exit codes:

| Exit Code | Classification | Representative Codes | Meaning & Recommended Agent Recovery |
|:---:|:---|:---|:---|
| **0** | `SUCCESS` | `OK` | Command completed successfully. Read output from stdout. |
| **2** | `USAGE_ERROR` | `BAD_REQUEST`, syntax | Invalid command syntax, unrecognized flags, or mutually exclusive flags (`--md` and `--json` passed together). |
| **4** | `AUTH_REQUIRED` | `UNAUTHORIZED`, `FORBIDDEN` | Missing or expired token. Recovery: Run `wac login`, set `WA_ACCESS_TOKEN`, or pass `--token <jwt>` in-memory. |
| **5** | `RATE_LIMITED` | `TOO_MANY_REQUESTS` | Request throttled by burst/sliding rate limiters. Recovery: Sleep for interval specified in `Retry-After` header. |
| **6** | `SERVICE_OUTAGE` | `SERVER_UNREACHABLE`, `SERVER_OFF_HOURS`, `SERVER_MAINTENANCE`, `BROKER_NOT_CONNECTED` | Server unreachable (`wac conn`), broker disconnected, or platform off-hours (operating window: 06:30–23:30 IST daily). Never fabricate synthetic numbers on exit 6. |
| **7** | `GATE_REFUSED` | `FLAG_DISABLED`, `HALT_ACTIVE` | Feature flag killed (`kill:*`), live gate refusal without `--live --yes`, or emergency trading halt active (`wa halt`). |
| **8** | `QUOTA_EXHAUSTED` | `QUOTA_EXHAUSTED`, `BILLING_PAST_DUE` | Monthly compute credits exhausted (`HTTP 402 QUOTA_EXHAUSTED`) or plan past due. Recovery: Inspect remaining balance with `wac usage`. |
| **1** | `GENERIC_ERROR` | `INTERNAL_SERVER_ERROR` | Internal server or network transport error. Quote the `Reference: req_...` handle when seeking support. |
