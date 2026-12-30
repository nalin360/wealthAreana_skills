---
name: wealtharena-mcp
description: "Use Wealth Arena Model Context Protocol (MCP) tools for Indian financial markets (NSE/BSE): live quotes, historical OHLCV candlestick data, multi-timeframe technical analysis, institutional FII/DII/Pro/Client positioning & Volume Profile (POC/VAH/VAL), option chains with Greeks and historical replay, Call vs Put OI buildup, instrument search, expiry dates, account tier details, and credit quota usage."
---

# Wealth Arena MCP Tools — Agent Operating Guide

The Wealth Arena Model Context Protocol (MCP) server provides autonomous AI agents (Claude, Cursor, Codex, Gemini CLI, Antigravity) with structured, real-time access to Indian financial markets (NSE & BSE equities, indices, and derivatives).

---

## 1. Core Operating Principles

1. **Fail-Honest Mandate (Zero Synthetic Reconstruction)**:
   - Synthesizing, interpolating, or hallucinating missing financial metrics, option strikes, Greeks, or market quotes is strictly prohibited.
   - If upstream broker connectivity, exchange feeds, or contract data are unavailable or empty, Wealth Arena tools report honest empty states or error notices.
   - Always present these states verbatim to the user; never attempt to fabricate plausible placeholder values.

2. **Token Efficiency (GFM Markdown Contract)**:
   - All tool responses return compact, token-dense GitHub Flavored Markdown (GFM) tables, cards, and key-value ribbons.
   - Eliminates 60%–80% of token overhead compared to raw JSON envelopes while preserving full numeric fidelity.

3. **Compute Credit Economy & Quota Awareness**:
   - Wealth Arena accounts operate on tiered monthly compute credit quotas.
   - Control plane queries (liveness, session, quota, plan, strategy capabilities) are **0 credits** (free).
   - Lightweight market lookups consume **1 credit** (`get_wa_market_quote`, `search_wa_instruments`, `get_wa_expiries`, `get_wa_chain_history_dates`, `get_wa_halt_status`).
   - Analytical, historical, strategy & execution read/session calls consume **5 credits** (`get_wa_chain_snapshot`, `get_wa_gamma_exposure`, `get_wa_vanna_exposure`, `get_wa_delta_exposure`, `get_wa_bell_curve`, `get_wa_vrp_monitor`, `analyze_wa_payoff`, `get_wa_historical_chart_data`, `get_wa_technical_analysis`, `get_wa_institutional_positioning`, `get_wa_volume_profile_microstructure`, `list_wa_strategies`, `get_wa_backtest_trades`, `get_wa_execution_sessions`, `get_wa_execution_session_analytics`, `get_wa_execution_orders`, `get_wa_execution_logs`, `manage_wa_paper_session`, `place_wa_paper_order`, `close_wa_paper_trade`, `get_wa_paper_margin`, `get_wa_live_margin`, `get_wa_broker_status`).
   - Bulk analytics, multi-expiry matrices & backtest history consume **10 credits** (`get_wa_call_put_oi` / alias `get_wa_oi_buildup`, `get_wa_exposure_matrix` / alias `get_wa_gex_heatmap`, `get_wa_iv_surface`, `get_wa_chain_history_bulk`, `get_wa_backtest_history`).
   - Full compute engine runs consume **20 credits** (`run_wa_backtest`, `execute_wa_paper_strategy`).
   - Proactively monitor remaining balance via `get_wa_usage_status` when running multi-step analyses.

---

## 2. Complete MCP Tool Catalog

| Tool Name | Title & Purpose | Credit Weight | Required Arguments | Optional Arguments |
|:---|:---|:---:|:---|:---|
| **`get_wa_status`** | Connection health, broker session, and platform liveness | **0 Credits** | *None* | *None* |
| **`get_wa_plan`** | Active subscription plan tier, monthly quota, and rate limits | **0 Credits** | *None* | *None* |
| **`get_wa_usage_status`** | Current credit consumption, remaining balance, cycle renewal date, and daily pacing budget | **0 Credits** | *None* | *None* |
| **`get_wa_market_quote`** | Real-time quote (LTP, change, volume, prev close) for a single instrument | **1 Credit** | `symbol` *(string)* | *None* |
| **`search_wa_instruments`** | Search tradable stocks, indices, and derivatives by name or keyword | **1 Credit** | `query` or `underlying` *(string)* | `instrument_type` *(exact: `EQ` \| `INDEX` \| `FUTIDX` \| `FUTSTK` \| `OPTIDX` \| `OPTSTK` \| `COMMODITY` \| `All`)*, `limit` *(int, default 15, max 50)* |
| **`get_wa_expiries`** | Active option and futures expiry calendar for an underlying | **1 Credit** | `underlying` *(string)* | *None* |
| **`get_wa_historical_chart_data`** | Historical or intraday OHLCV candlestick bars (1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 1D) with session range and volume | **5 Credits** | `symbol` *(string)* | `resolution` *(string, default "15m")*, `date` *(YYYY-MM-DD, omit for latest session)*, `from` *(string)*, `to` *(string)*, `limit` *(int, max 300)* |
| **`get_wa_chain_snapshot`** | High-density option chain with spot, strikes, OI, PCR, Max Pain, and Greeks (Delta, Gamma, Theta, Vega); pass `date`/`time` to replay a stored historical chain | **5 Credits** | `symbol` *(string)* | `strikes` *(int, default 10)*, `expiry` *(YYYY-MM-DD)*, `date` *(YYYY-MM-DD, omit for live chain)*, `time` *(HH:MM IST, default "15:30")* |
| **`get_wa_gamma_exposure`** | Strike-level Gamma Exposure (GEX) profile with Spot, Call Wall, Put Wall, Net GEX Cross, Gamma Flip, Gamma Zone, and per-strike GEX/OI/IV (alias: `get_wa_gex`) | **5 Credits** | `symbol` *(string)* | `expiry` *(YYYY-MM-DD, up to 3 CSV)*, `strikes` *(int, default 20, 5–40)*, `formula` *("pct" \| "pt")*, `sign` *("standard" \| "inverted")*, `date` *(YYYY-MM-DD or "latest")*, `time` *(HH:MM IST)* |
| **`get_wa_exposure_matrix`** | Multi-expiry Strike × Expiry Greek Exposure Matrix for GEX (Gamma), VEX (Vanna), or DEX (Delta) with per-expiry walls, Gamma Flip, and Net `<GEX\|VEX\|DEX>` Cross (alias: `get_wa_gex_heatmap`) | **10 Credits** | `symbol` *(string)* | `metric` *("gex" \| "vex" \| "dex", default "gex")*, `formula` *("pct" = 1% move for gex / Full Notional INR_Cr for dex; "pt" = per 1 pt; vex always INR_Cr_per_1pct_IV)*, `sign` *("standard" \| "inverted")*, `strikes` *(int, 5–35)*, `max_expiries` *(int, max 8)*, `expiries` *(CSV)*, `date`/`time` *(replay, feature-flagged)* |
| **`get_wa_call_put_oi`** | Call vs Put Open Interest analysis from stored snapshots: Total OI, CE/PE OI, Day/Window ΔOI, Interval PCR Δ, OI-Change PCR, Futures & Basis, and optional Volume & Pressure (alias: `get_wa_oi_buildup`) | **10 Credits** | `symbol` *(string)* | `timeframe` *("1m" \| "3m" \| "5m" \| "15m" \| "30m" \| "1h" \| "live", default "15m")*, `date` *(YYYY-MM-DD, omit for latest)*, `expiry` *(YYYY-MM-DD, CSV, or "all")*, `from`/`to` *(HHMM)*, `strike_limit` *(int)*, `range_start`/`range_end` *(number)*, `include_volume_pressure` *(bool)*, `limit` *(int)* |
| **`get_wa_technical_analysis`** | Multi-timeframe technical indicator & regime breakdown: MA Consensus, Trend Horizons (EMA 9-200), Momentum (RSI/MACD/ROC), Swings, Pivots, Option Chain context | **5 Credits** | `symbol` *(string)* | `timeframe` *(string, default "15m")*, `date` *(YYYY-MM-DD)*, `include_option_chain` *(bool, default true)* |
| **`get_wa_institutional_positioning`** | NSE institutional & participant derivatives positioning (FII/DII/Pro/Client OI, long/short ratios, cash flows, India VIX, F&O ban list), monthly leaderboard, participant time series, and intraday Volume Profile (POC/VAH/VAL) | **5 Credits** | *None* | `view` *(string: `"overview"` \| `"summary"` \| `"time_series"` \| `"leaderboard"` \| `"volume_profile"`)*, `date` *(YYYY-MM-DD or `"latest"`)*, `participant` *(`"FII"` \| `"DII"` \| `"PRO"` \| `"CLIENT"`)*, `month` *(YYYY-MM)*, `symbol` *(string, default `"NSE:NIFTY50-INDEX"`)*, `limit` *(int, max 60)* |
| **`get_wa_volume_profile_microstructure`** | Flexible 6-layer Volume Profile across ANY timeframe (`1m`..`4h`, `1D`, `1W`, `1M`) and ANY day or fixed range: `session`, `sessions` (default 4 traded days), `composite`, or `range` (FRVP `from`/`to`); historical dates/ranges suppress live option chains honestly (aliases: `get_volume_profile_microstructure`, `wa_volume_profile`; legacy `get_wa_volume_profile` maps to `get_wa_institutional_positioning`) | **5 Credits** | `symbol` *(string)* | `mode` *("session" \| "sessions" \| "composite" \| "range")*, `timeframe` *(alias `resolution`: "1m".."4h", "1D", "1W", "1M")*, `date` *(YYYY-MM-DD \| "latest")*, `days` *(int; max 20 intraday / 60 EOD)*, `from`/`to` *(unix sec or YYYY-MM-DD[THH:MM] IST)*, `bin_step`, `rows` *(12–96)*, `va_pct`, `volume_mode`, `include_bins` |
| **`get_wa_bell_curve`** | Options-implied PDF (Breeden-Litzenberger), log-normal baseline, Put-Call Parity synthetic forward, ±1σ/±2σ expected move, 25Δ skew, GEX confluence & ATM±8 strike probability ladder (alias: `wa_bell_curve`) | **5 Credits** | `symbol` *(string)* | `expiry` *(YYYY-MM-DD)*, `skip_0dte` *(bool, default false)*, `date`/`time` *(replay)*, `include_pdf` *(bool)* |
| **`get_wa_vrp_monitor`** | VRP Monitor comparing Live ATM IV vs rolling Yang-Zhang & Close-to-Close RV, variance decomposition, regime, playbook, `gamma_danger`, and 60D z-score for NIFTY only (alias: `get_wa_vrp`) | **5 Credits** | `symbol` *(string)* | `window` *(`5` \| `10` \| `20` \| `60`, default 20)*, `date`/`time` *(replay)*, `include_series` *(bool)*, `series_limit` *(int, max 90)* |
| **`get_wa_iv_surface`** | Full 3D IV Surface covering all 9 `/iv-surface` UI sections: KPI strip, Expected Move (IV÷16 + realized H/L), IV Rank gauge, 4-line digest, Skew, Term Structure (+ Ex-Front), uncapped Bumps/Event Ridges, Surface Twist Hadamard decomposition, SVI slices, 3D bounds & optional Strike Matrix Heatmap (alias: `wa_iv_surface`) | **10 Credits** | `symbol` *(string)* | `skip_0dte` *(bool, default true)*, `date`/`time` *(replay)*, `expiry`, `include_smile` *(bool)*, `include_matrix` *(bool)*, `matrix_metric` *("iv" \| "residual" \| "delta_open" \| "all")*, `matrix_window` *(`10` \| `20`)*, `include_grid` *(bool)* |
| **`analyze_wa_payoff`** | Stateless multi-leg options Payoff Terminal: max profit/loss, breakevens, net debit/credit, live P&L, portfolio Greeks, next-day decay & optional expiry/T+0 curve; fail-honest nulls when spot/IV/LTP missing (alias: `wa_payoff`) | **5 Credits** | `legs` *(array)* | `symbol` *(optional live hydration)*, `spot` *(number)*, `valuation_date`, `rate` *(default 0.065)*, `include_curve` *(bool)*, `curve_points` *(int, max 141)* |
| **`get_wa_strategy_capabilities`** | List canonical strategy evaluation facts, all 58+ streaming O(1) `wa_*` indicators with outputs & default params, and a copy-pasteable `strategy_definition` example (alias: `get_wa_indicators`) | **0 Credits** | *None* | `category` *(optional filter)* |
| **`list_wa_strategies`** | List saved & built-in quantitative trading strategies for Backtesting Engine v2 and Execution v2 (alias: `get_wa_strategies`) | **5 Credits** | *None* | `include_builtins` *(bool, default true)*, `include_archived` *(bool, default false)* |
| **`run_wa_backtest`** | Event-driven Backtesting Engine v2 simulation with NSE statutory fees, slippage, intra-bar OHLC path rules, cash/margin accounting, dynamic SL/TP brackets & institutional KPIs; supports saved `strategy_id` OR inline `strategy_definition` using any 58+ `wa_*` indicator (alias: `wa_backtest_run`) | **20 Credits** | `symbol` *(string)* | `timeframe`, `initial_capital`, `from`, `to` *(YYYY-MM-DD or unix)*, `run_name`, `strategy_id`, `strategy_version`, `strategy_name`, `strategy_definition` *(inline JSON)*, `execution_mode`, `segment`, `slippage_bps`, `bar_execution_path`, `account_mode`, `risk_percent`, `bracket_stop_pct`, `bracket_target_r` |
| **`get_wa_backtest_history`** | List past backtest runs with hydrated Engine v2 institutional KPIs (alias: `wa_backtest_history`) | **10 Credits** | *None* | `limit` *(int, default 15, max 50)* |
| **`get_wa_backtest_trades`** | Executed round-trips (entry/exit, gross/net PnL, R-multiple) for a backtest run (alias: `wa_backtest_trades`) | **5 Credits** | `backtest_id` *(string)* | `limit` *(int, default 50, max 200)* |
| **`get_wa_execution_sessions`** | List active & historical strategy execution runner sessions with v2 equity, PnL, open positions, armed brackets & daily halt status (alias: `get_wa_paper_sessions`) | **5 Credits** | *None* | `limit` *(int)*, `origin` *("ALL" \| "AI" \| "UI")* |
| **`get_wa_execution_session_analytics`** | Full Execution v2 portfolio KPIs (Sharpe/Sortino/Win Rate/Profit Factor/Expectancy), realized/unrealized PnL, NSE fees, daily risk guard, armed OCO bracket & round-trips | **5 Credits** | `session_id` *(string)* | *None* |
| **`get_wa_execution_orders`** | OMS order stream & child fills across PAPER, LIVE, or BACKTEST (alias: `get_wa_paper_orders`) | **5 Credits** | *None* | `environment` *("ALL" \| "PAPER" \| "LIVE" \| "BACKTEST")*, `limit` *(int)* |
| **`get_wa_execution_logs`** | Step-by-step runner evaluation & decision trace logs (alias: `get_wa_paper_logs`) | **5 Credits** | *None* | `session_id`, `strategy_id`, `environment`, `limit` |
| **`execute_wa_paper_strategy`** | Execute a saved strategy OR an inline PAPER-only `wa_*` indicator `strategy_definition` once in simulated **PAPER** mode with Execution v2 NSE fees, slippage, order types, OCO brackets & pre-trade risk guardrails (**refuses LIVE**) | **20 Credits** | `strategy_id` *(or `strategy_definition`)* | `strategy_name`, `capital`, `lot_size`, `segment`, `order_type`, `limit_price`, `trigger_price`, `max_slippage_bps`, `max_risk_percent`, `bracket_stop_pct`, `bracket_target_r`, `max_daily_loss`, `max_trades_per_day`, `disallow_short`, `skip_idempotency` |
| **`manage_wa_paper_session`** | Start, stop, flatten open positions on, or reset virtual capital for simulated **PAPER** runner sessions (supports saved `strategy_id` or inline PAPER-only `strategy_definition`; **refuses LIVE**) | **5 Credits** | `action` *("start" \| "stop" \| "flatten" \| "reset_capital")* | `strategy_id`, `strategy_definition`, `strategy_name`, `session_id`, `capital`, `poll_interval_seconds`, `lot_size`, `segment`, `order_type`, `bracket_stop_pct`, `bracket_target_r`, `max_daily_loss`, `max_trades_per_day`, `disallow_short` |
| **`place_wa_paper_order`** | Place a direct single-leg or multi-leg (up to 10 legs) discretionary **PAPER** order/basket filled at live market LTP with Execution v2 NSE fees & slippage, persisted directly into OMS Orders & Trading Journal with AI origin tagging (**refuses LIVE**; alias: `wa_paper_order`) | **5 Credits** | `symbol` + `side` + `quantity` *(or `legs[]`)* | `lot_size`, `order_type` *("MARKET" \| "LIMIT")*, `limit_price`, `segment`, `stop_loss`, `take_profit`, `slippage_bps`, `setup_name`, `thesis`, `notes` |
| **`close_wa_paper_trade`** | Close an open **PAPER** trade by `trade_id` or `symbol` at live market LTP, recording closing OMS order/fill, realized Gross/Net PnL & R-multiple (**refuses LIVE**; alias: `wa_paper_close`) | **5 Credits** | `trade_id` *(or `symbol`)* | `slippage_bps`, `notes` |
| **`get_wa_broker_status`** | Connected broker matrix and session expiry status | **0 Credits** | *None* | *None* |
| **`get_wa_paper_margin`** | Simulated paper trading account balance & available virtual margin | **5 Credits** | *None* | *None* |
| **`get_wa_live_margin`** | Live broker available funds / margin (read-only) | **5 Credits** | *None* | *None* |
| **`get_wa_halt_status`** | Emergency platform trading halt circuit breaker status | **1 Credit** | *None* | *None* |

### MCP Execution Safety Policy
- **PAPER-Only Action Boundary**: `execute_wa_paper_strategy`, `manage_wa_paper_session`, `place_wa_paper_order`, and `close_wa_paper_trade` operate strictly in simulated `PAPER` mode and refuse any `LIVE` broker order routing or mutation (`SAFETY_REFUSAL`).
- Read-only observability tools (`get_wa_execution_sessions`, `get_wa_execution_session_analytics`, `get_wa_execution_orders`, `get_wa_execution_logs`, `get_wa_live_margin`, `get_wa_broker_status`, `get_wa_halt_status`) safely inspect both `PAPER` and `LIVE` state.

---

## 3. Symbol Notation & Formatting Rules

Indian equity and derivatives markets follow strict identifier conventions:

### Index Underlyings
Always use the broker-prefixed index identifier:
- **NIFTY 50**: `"NSE:NIFTY50-INDEX"`
- **BANK NIFTY**: `"NSE:NIFTYBANK-INDEX"`
- **FINNIFTY**: `"NSE:FINNIFTY-INDEX"`
- **MIDCAP NIFTY**: `"NSE:MIDCPNIFTY-INDEX"`

### Cash Equities
Format as `"NSE:<SYMBOL>-EQ"`:
- Reliance Industries: `"NSE:RELIANCE-EQ"`
- Tata Consultancy Services: `"NSE:TCS-EQ"`
- HDFC Bank: `"NSE:HDFCBANK-EQ"`
- State Bank of India: `"NSE:SBIN-EQ"`

### Expiry Date Formatting
- Always pass dates in standard ISO `YYYY-MM-DD` format (Indian Standard Time, IST).
- Example: `"2026-11-26"`.
- If the exact weekly or monthly expiry date is unknown, query `get_wa_expiries` before guessing.

### Instrument Discovery
If the user mentions an unfamiliar company or ticker, call `search_wa_instruments(query: "...")` first to resolve the exact canonical symbol.

---

## 4. Multi-Turn Agent Workflow Recipes

### Recipe 1: Pre-Flight Health & Quota Verification
Before executing multiple market queries, verify platform reachability and remaining credit quota:
1. Call `get_wa_status()` (0 credits) to confirm Wealth Arena backend is connected and healthy.
2. Call `get_wa_usage_status()` (0 credits) to inspect remaining monthly credits and daily pacing budget.

### Recipe 2: Single Spot Price / Quote Lookup
When the user asks for the current price or performance of a stock or index:
```json
// Call get_wa_market_quote
{
  "symbol": "NSE:NIFTY50-INDEX"
}
```
*Output: Compact GFM card containing Last Traded Price (LTP), net change, percentage change, trading volume, and previous close.*

### Recipe 3: Complete Option Chain & Greeks Analysis
When the user requests option chain analysis, Put-Call Ratio (PCR), Max Pain, or Greek positioning:
1. **Discover Available Expiries**:
   ```json
   // Call get_wa_expiries
   {
     "underlying": "NSE:NIFTY50-INDEX"
   }
   ```
2. **Fetch Chain Snapshot**:
   Select the desired expiry (usually near-week or monthly) and request a focused strike window around ATM:
   ```json
   // Call get_wa_chain_snapshot
   {
     "symbol": "NSE:NIFTY50-INDEX",
     "strikes": 10,
     "expiry": "2026-11-26"
   }
   ```
3. **Interpret Output**:
   - The response includes spot price, overall Put-Call Ratio (PCR), Max Pain strike, and a structured strike table.
   - For each strike: Call OI, Call Delta/Gamma/Theta/Vega, Call LTP, Strike Price, Put LTP, Put Delta/Gamma/Theta/Vega, and Put OI.
   - Use strike concentration and PCR to evaluate bullish/bearish dealer positioning.

### Recipe 4: Resolving Unfamiliar Symbols
When a user refers to an ambiguous company or derivative:
```json
// Call search_wa_instruments
{
  "query": "TATAMOTORS",
  "limit": 5
}
```
Select the corresponding `NSE:TATAMOTORS-EQ` or derivative contract identifier.

### Recipe 5: Intraday & Historical Candlestick Chart Data
When a user asks for the latest or recent intraday candles (especially on weekends, exchange holidays, or pre-open before 09:15 IST), **omit `date`** so the most recent completed trading session is returned automatically:
```json
// Call get_wa_historical_chart_data (latest completed session)
{
  "symbol": "NSE:NIFTY50-INDEX",
  "resolution": "15m",
  "limit": 50
}
```
Pass `date: "YYYY-MM-DD"` only when targeting a specific calendar trading day (passing a Saturday, Sunday, or holiday date returns an honest empty-session notice):
```json
// Call get_wa_historical_chart_data (specific trading day)
{
  "symbol": "NSE:NIFTY50-INDEX",
  "resolution": "15m",
  "date": "2026-11-13"
}
```
*Output: Structured OHLCV Markdown table formatted with IST timestamps, Open, High, Low, Close, and Volume in Indian units (Cr, L, K), preceded by session summary metrics (Period, Session High/Low, Net Range).*

### Recipe 6: Multi-Timeframe Technical & Regime Analysis
When a user requests trend direction, moving averages, momentum indicators, or support/resistance pivots:
```json
// Call get_wa_technical_analysis
{
  "symbol": "NSE:NIFTY50-INDEX",
  "timeframe": "15m",
  "include_option_chain": true
}
```
*Output: Comprehensive 6-section technical dossier covering:*
1. **Consensus Verdict**: Aggregate Buy/Sell/Neutral counts across MAs and Oscillators.
2. **Trend & Moving Averages**: Alignment across EMA 9, 21, 50, 200 plus full 12-row SMA/EMA table.
3. **Momentum & Oscillators**: RSI value & zone, MACD stance/histogram, ROC velocity.
4. **Market Regime & Price Action**: Volatility regime and confirmed swing highs/lows.
5. **Pivot Points**: Classic, Fibonacci, and Camarilla S1-S3 / R1-R3 levels.
6. **Option Chain Sentiment**: PCR, ATM strike, Max Call OI resistance, Max Put OI support.

### Recipe 7: Institutional Positioning (FII/DII/Pro/Client OI) & Volume Profile (POC)
When a user asks for FII/DII positioning, institutional derivatives OI, monthly smart-money leaderboard, or session Volume Profile (POC / Value Area):
```json
// Call get_wa_institutional_positioning (full overview)
{
  "view": "overview",
  "symbol": "NSE:NIFTY50-INDEX"
}
```
To inspect multi-session positioning trends for a specific participant (`FII`, `DII`, `PRO`, or `CLIENT`):
```json
// Call get_wa_institutional_positioning (participant time series)
{
  "view": "time_series",
  "participant": "FII",
  "limit": 15
}
```
*Output: Token-dense GFM tables covering participant Index/Stock Futures & Call/Put OI, net long/short ratios, FII/DII cash flows (₹ Cr), India VIX, F&O ban list, monthly win-rate/bias leaderboard, and intraday Volume Profile (POC, VAH, VAL).*

### Recipe 8: Call vs Put OI Buildup (Intraday & Historical)
When a user asks where call/put writers are building or unwinding open interest, asks for PCR trend across the session, or wants window-on-window OI deltas:
```json
// Call get_wa_oi_buildup (latest stored session, 15-minute windows)
{
  "symbol": "NSE:NIFTY50-INDEX",
  "timeframe": "15m",
  "limit": 20
}
```
**Omit `date`** on weekends, exchange holidays, or pre-open (before 09:15 IST) so the most recent stored trading session resolves automatically. Pass `date: "YYYY-MM-DD"` only for a specific session — a Saturday or holiday returns an honest empty-session notice rather than synthetic rows. Narrow the read with `expiry`, `from`/`to` (HHMM IST) or a strike range:
```json
// Call get_wa_oi_buildup (3-minute windows, bounded strike range)
{
  "symbol": "NIFTY",
  "timeframe": "3m",
  "date": "2026-11-18",
  "from": "0915",
  "to": "1200",
  "range_start": 24000,
  "range_end": 24500
}
```
*Output: session summary (date, window, expiry, strike range, latest PCR/OI/sentiment) followed by a chronological table of rolled windows: CE OI, PE OI, CE ΔOI, PE ΔOI, PCR, OI gap, volume, and sentiment.*

For an exact point-in-time chain instead of rolled windows, call `get_wa_chain_snapshot(symbol: "NIFTY", date: "2026-11-18", time: "14:45")` — omitting `date` always returns the live broker chain.

### Recipe 9: Gamma Exposure (GEX) & Multi-Expiry Exposure Matrix (GEX / VEX / DEX)
When a user asks for dealer Gamma positioning, Call/Put Walls, Gamma Flip, Vanna Exposure (VEX), or Delta Exposure (DEX):
1. **Single/Near-Expiry Strike Profile** (5 credits):
   ```json
   // Call get_wa_gamma_exposure
   {
     "symbol": "NSE:NIFTY50-INDEX",
     "strikes": 20
   }
   ```
2. **Multi-Expiry Strike × Expiry Matrix** (10 credits; alias: `get_wa_gex_heatmap`):
   ```json
   // Call get_wa_exposure_matrix
   {
     "symbol": "NSE:NIFTY50-INDEX",
     "metric": "gex",
     "strikes": 15,
     "max_expiries": 6
   }
   ```
   - Switch `metric` to `"vex"` (Vanna Exposure, always `INR_Cr_per_1pct_IV`) or `"dex"` (Delta Exposure, Full Notional `INR_Cr` by default or `INR_Cr_per_1pt` with `formula="pt"`, `directional_calls_pos_puts_neg` under `sign="standard"`).
   - Output renders Spot, Gamma Zone, Call Wall, Put Wall, Gamma Flip, dynamic `Net <GEX|VEX|DEX> Cross`, per-expiry summary table, and the Strike × Expiry matrix (`CW`, `PW`, `GF` markers). Historical `date`/`time` replay on `get_wa_exposure_matrix` is feature-flagged off by default.

---

## 5. Market Hours & Operating Boundaries

- **Regular Trading Hours**: Monday through Friday, **09:15 to 15:30 IST** (excluding exchange holidays).
- **Pre-Open Market Session**: **09:00 to 09:15 IST**.
- **Platform Operating Window**: **06:30 to 23:30 IST daily**.
- **Off-Hours Queries**: During market off-hours or weekends, queries without a weekend/holiday `date` filter return the last finalized closing session prices, candles, and settled option chain data. Explicit `date` queries for non-trading days report off-market status honestly with zero synthetic candles.

---

## 6. Client Configuration

### Remote Streamable HTTP / SSE MCP (Recommended for Cloud & Web Agents)
- **Endpoint URL**: `https://mcp.wealtharena.in/mcp`
- **Authentication**:
  - OAuth 2.1 PKCE (Claude native connector, OAuth authorization endpoint: `https://dev.wealtharena.in/oauth/authorize`).
  - Or direct Bearer token / header secret: `Authorization: Bearer <WA_ACCESS_TOKEN>`.

### Local Stdio MCP (Cursor, Claude Desktop, Windsurf)
Add to your client configuration file (`claude_desktop_config.json` or `cursor.json`):
```json
{
  "mcpServers": {
    "wealtharena": {
      "command": "npx",
      "args": ["-y", "wealtharena-cli", "mcp"],
      "env": {
        "WA_ACCESS_TOKEN": "<YOUR_ACCESS_TOKEN>"
      }
    }
  }
}
```
*(Or authenticate once via terminal `wac login`; the stdio server automatically reads your stored credentials).*
