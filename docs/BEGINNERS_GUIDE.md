# Beginner's Guide to the Volume Footprint / Absorption Strategy

A plain-English walkthrough for someone with **little or no trading background**. It explains the
trading ideas, what the script actually does, how the Pine code is organised, and exactly how to
backtest it on a **TradingView Premium** account.

> **Read this first — honest expectations.** This is a *learning and testing* tool, **not** a money
> machine and **not** financial advice. No trading strategy wins every time, and a good-looking
> backtest often fails in live trading. The goal here is to *understand* and *test* an idea carefully,
> not to get rich. Never trade money you can't afford to lose. If in doubt, paper-trade only.

---

## Part 1 — The trading words you need (30-second each)

- **Instrument / symbol:** the thing you trade. Here it's **micro gold futures**, ticker **MGC**.
- **Futures contract:** an agreement to buy/sell something later at a set price. **Micro** = a small
  version, so each price move is worth less money — friendlier for small accounts. For MGC, gold
  moving **\$1** is worth **\$10** per contract.
- **Long:** you bet the price goes **up** (buy now, hope to sell higher).
- **Short:** you bet the price goes **down** (sell now, hope to buy back lower).
- **Tick:** the smallest price step. For MGC a tick is **0.1** (= \$1 per contract).
- **Stop (stop-loss):** an automatic exit that caps your loss if price goes against you.
- **Trailing stop:** a stop that *follows* price when you're winning, locking in more profit as it
  rises (for a long).
- **Take-profit:** an automatic exit that banks profit at a set level.
- **Risk (R):** the dollars you'd lose if your stop is hit. "1R" = one unit of that risk. Pros think
  in R, not dollars — "I made 2R" means "I made twice what I risked."
- **Session:** the hours a market is active. This strategy trades the **New York** session and uses
  **Asia** and **London** hours for context.
- **Backtest:** replaying history to see how the strategy *would* have done. Useful, but past results
  don't guarantee the future.

---

## Part 2 — What this strategy is trying to do (the idea)

The core idea is **absorption**. Imagine a wall of buyers and sellers at a price. Sometimes a *lot* of
trading happens but the price **barely moves** — that means one side is quietly "absorbing" all the
pressure from the other side. When sellers throw everything at the market and price *doesn't* fall, the
buyers are strong → price often bounces **up**. The reverse gives a move **down**.

The strategy looks for exactly that, then adds sensible filters so it doesn't trade randomly:

1. **Big activity, tiny move** — lots of volume but a small price bar (the absorption signal).
2. **Who got absorbed?** — it measures buying vs selling pressure ("delta") to pick the direction.
3. **Which way is gold leaning?** — it checks whether gold is above or below its **overnight range**
   (Asia + London) midpoint/VWAP, and only trades in that direction.
4. **Is the market calm enough?** — it skips strong trends (using ADX) because absorption works best in
   balanced markets.
5. **Trade only in New York hours**, and stop trading near the close so nothing is held overnight.

When it enters a trade it:
- sizes the position so a stop-out loses a **fixed dollar amount** (your chosen risk),
- sets a protective **stop** immediately,
- once the trade is winning by a chosen multiple of risk, **banks enough profit to cover the risk**
  (a resting take-profit order) and moves the rest to **breakeven + trailing stop** — the leftover
  position then "can't lose". This is the **free-trade / house-money** idea.

It also has **safety rails**: a maximum number of trades per day, a pause after a loss, and a
**maximum daily loss** that stops new trades for the day.

> **Reality check:** "can't lose" applies only to a trade that *already reached* the profit target.
> Trades that hit the stop first still lose. There is no magic that removes losing trades.

---

## Part 3 — How the Pine script is organised (map of the code)

You don't need to code to use it, but here's the lay of the land if you open
[`volume_footprint_absorption_strategy.pine`](../scripts/volume_footprint_absorption_strategy.pine):

| Section (top → bottom) | What it does |
| --- | --- |
| `strategy(...)` header | Names it, sets starting cash, **commission**, **slippage** (realistic costs) |
| **Inputs** | Every setting you can change (sessions, risk, ATR, regime, lock, walk-forward) |
| **Volatility & regime** | Computes `ATR` (how much it moves) and `ADX` (trend strength) |
| **Volume delta** | Estimates buying vs selling pressure from smaller time-frame bars |
| **RVOL** | "Relative volume" — is volume unusually high *for this time of day*? |
| **Overnight reference** | Asia + London range high/low/mid and **VWAP** on gold |
| **Session & daily gate** | NY hours, pre-close flatten window, daily-loss halt |
| **Signals** | Combines absorption + direction + bias + regime into a Long/Short signal |
| **Position size** | Turns "risk \$X" into a whole number of contracts |
| **Entries / lock / exits** | Places the entry, the protective stop, the profit lock, the trail |
| **Walk-forward** | Splits history into in-sample / out-of-sample for honest testing |
| **Visuals & stats table** | Lines, shaded zones, and a results table on the chart |

**One key concept — `R`:** to keep things simple, almost every distance (stop, trail, how "small" a
bar must be, the bias buffer) is expressed as a multiple of **one number, `R = atrMult × ATR`**. So you
mostly tune **one knob** instead of ten.

---

## Part 4 — Step-by-step: backtest it on TradingView Premium

**Why Premium?** Backtesting an intraday strategy over ~2 years needs lots of historical bars and the
**Deep Backtesting** feature — both are Premium-tier.

### A. Load the script
1. Open **tradingview.com** and log in.
2. Top search box → type **MGC** → pick **Micro Gold Futures** (e.g. `COMEX:MGC1!`). *(The strategy is
   designed to be charted on MGC — see the warning below.)*
3. Set the timeframe (top-left of the chart) to something intraday, e.g. **5 minutes**. The
   "footprint lower timeframe" input must be *smaller* than this (default `1` minute is fine).
4. Bottom of screen → open the **Pine Editor** tab.
5. Delete any sample code, paste the entire contents of the `.pine` file, click **Save**, then **Add
   to chart**.

### B. First look
- You'll see triangles (Long/Short signals), coloured background zones (NY session, etc.), the
  overnight lines, and a **stats table** in the top-right.
- A panel called **Strategy Tester** opens at the bottom (Overview / Performance / List of Trades).

### C. Turn on realistic settings (important!)
1. Click the **settings gear** on the strategy name (top-left of chart) → **Inputs / Properties**.
2. In **Properties**, confirm **Commission** and **Slippage** look right for your broker (the script
   pre-fills sensible MGC values). Wrong costs = misleading results.
3. In **Inputs**, set **Risk per trade (\$)** to something small relative to the \$100,000 test
   account (e.g. \$200–\$500). Leave the rest at defaults to start.

### D. Run a deep (2-year) backtest
1. In the **Strategy Tester** panel, find **Deep Backtesting** (Premium) and toggle it on.
2. Set the date range to about **2 years** and click **Generate report**.
3. Read the **Overview**: net profit, **profit factor** (>1 means it made money before doubt;
   higher is better), **max drawdown** (worst peak-to-valley loss — can you stomach it?), and
   **number of trades** (too few = the result is luck, not edge).

### E. Do the honest test (walk-forward)
This is the step most beginners skip — and it's the most important.
1. In **Inputs**, set **Enable IS/OOS split** = on, and **Split scenario** = `A: 50/50 (2025-06-21)`.
2. Set **Trade segment** = `In-sample only`. Adjust settings (mainly **`atrMult`**) until the
   **In-sample** column of the stats table looks good.
3. **Freeze your settings.** Now switch **Trade segment** = `Out-of-sample only`.
4. Look at the **Out-of-sample** column. If it's still decent → encouraging. If it collapses → you
   "curve-fit" (tuned to noise) and the edge probably isn't real. Try scenario **B (75/25)** too.

### F. Inspect individual trades
- Strategy Tester → **List of Trades** shows each entry/exit. Click one to jump to it on the chart and
  see the stop, the profit lock, and the trail in action. This builds intuition fast.

---

## Part 5 — How to read the on-chart stats table

| Row | Meaning | What's "good" |
| --- | --- | --- |
| Trades | how many completed (split In-sample vs Out-of-sample) | enough to be meaningful (rule of thumb: 100+) |
| Net \$ | total profit/loss per segment | positive, and *similar* IS vs OOS |
| Profit factor | gross win ÷ gross loss | > 1.0; > 1.3 is encouraging |
| Win % | share of winning trades | context-dependent (a low win % can still profit if winners are big) |
| Lock-hit % | how often the "free-trade" profit lock fired | if near 0%, the lock barely matters — tune or ignore it |
| Max drawdown | worst losing streak in \$ | small enough that you'd actually keep trading through it |

---

## Part 6 — Things that will bite you (please read)

- **Chart the right symbol.** Costs and risk are based on the *charted* symbol. Use **MGC**. If you
  chart full-size **GC** by mistake, every contract is **10× bigger** and your risk is 10× what you
  think.
- **Not enough history = thin results.** If your plan/timeframe only loads a few months, the
  out-of-sample column will be sparse and unreliable.
- **A great backtest is not a promise.** Markets change. Slippage, fees, and gaps are worse live.
- **Few trades = no conclusion.** If the strategy trades 12 times in 2 years, you've learned almost
  nothing statistically.
- **One split is not the whole story.** The built-in walk-forward is a single holdout per scenario —
  helpful, but professionals also re-test across many periods and instruments.
- **Start in simulation.** If you ever go live, use the smallest size and a demo/paper account first.

---

## Part 7 — A simple workflow to follow

1. Load on **MGC**, 5-minute chart, realistic commission/slippage.
2. Deep-backtest 2 years → check trade count and drawdown are sane.
3. Walk-forward: tune on **in-sample**, then check **out-of-sample** (scenarios A and B).
4. If OOS holds up, paper-trade it for weeks before risking a cent.
5. Re-test periodically — an edge that worked last year can fade.

When you're comfortable, the deeper write-ups are in
[`README.md`](../README.md) (full mechanics & math) and
[`STRATEGY_IMPROVEMENTS.md`](STRATEGY_IMPROVEMENTS.md) (what's been improved and what's still open).
