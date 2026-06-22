# Volume Footprint / Absorption Strategy (adaptive)

A **TradingView Pine Script v6 strategy** that fades intraday volume **absorption** in the NY session,
using a gold-futures **overnight (Asia + London)** range for directional bias, with **ATR-adaptive**
stops/trail, **RVOL** volume normalization, a **regime filter**, per-trade dollar-risk sizing,
overtrading controls, and a "free-trade" profit lock.

Script: [`volume_footprint_absorption_strategy.pine`](scripts/volume_footprint_absorption_strategy.pine)
New to trading? Start with the [`BEGINNERS_GUIDE.md`](docs/BEGINNERS_GUIDE.md).
Improvement register: [`STRATEGY_IMPROVEMENTS.md`](docs/STRATEGY_IMPROVEMENTS.md)
Tuning plan: [`PARAMETER_TUNING_PROPOSAL.md`](docs/PARAMETER_TUNING_PROPOSAL.md)

> **Disclaimer.** Educational/backtesting template, not financial advice and not a guaranteed system.
> See [Honest limitations](#honest-limitations). Validate with walk-forward testing before risking
> capital. **Intended chart symbol: micro gold futures (MGC)** — signals use the chart symbol's order
> flow while the bias comes from the gold reference symbol.

---

## What it does

On each confirmed NY-session bar it estimates **order-flow delta** (close-in-range pressure from
lower-timeframe bars), flags **absorption** (a *relative-volume* spike with an ATR-small price range),
and enters against the absorbed side — but only in a **balanced (low-ADX) regime** and only when gold
sits the right side of its **overnight (Asia + London) midpoint**. Each trade is sized so the
**ATR-based initial stop equals a fixed dollar risk**. A resting **limit order** banks ≈1R once price
reaches the lock level and the rest trails from breakeven. Overtrading controls cap entries/day and
enforce cooldowns; a realized **daily-loss** halt blocks new entries; everything is flattened before
the close.

---

## Concepts and math

`mintick` = symbol min price increment, `pointvalue` = currency value of a 1.0 move per contract
(`syminfo.mintick` / `syminfo.pointvalue`).

**Parameter coupling — one volatility unit `R`.** To shrink the optimization surface, a single
`R = atrMult × ATR` (the initial stop distance) drives the adaptive parts. Absorption range, trail
distance/activation, and the bias buffer are **dimensionless ratios of `R`**, and ATR & ADX share one
`volLen`. So there is **one master knob (`atrMult`) to tune** and a few set-and-forget ratios, instead
of five independent ATR multiples.

### 1. Volume delta — close-in-range pressure
Footprint bid/ask data isn't available in Pine. Each lower-TF bar's volume is signed by **where it
closed within its range**, so dojis count ~0 instead of a full "buy":

```
pressure_i = (2·close_i − high_i − low_i) / (high_i − low_i)      # −1 … +1
delta      = Σ volume_i · pressure_i
totalVol   = Σ volume_i
deltaOk    = |delta| ≥ deltaThreshFrac · totalVol
```

### 2. RVOL — same-time-of-day normalization (recency-weighted)
Intraday volume is U-shaped, so a flat average over-fires at the open/close. Instead, volume is
compared to an **EMA of volume at the same minute-of-day** (kept in a `map` keyed by minute, EMA
length = `rvolDays`). The minute-of-day baseline spans the whole 24h, so it inherently covers the
**Asia, London and NY** sessions; the EMA forgets stale volume regimes, and the first occurrence of
each minute is a non-tradable warm-up bar (`rvol = na`):

```
rvol     = totalVol / emaVolume(sameMinuteOfDay)     # na until that minute has been seen once
volSpike = rvolReady AND rvol > rvolMult
```

### 3. Absorption (ATR-adaptive)
```
smallRange = (high − low) < atrAbsorbMult · atr      # price stalled, scaled to volatility
absorption = volSpike AND smallRange
bullAbsorb = absorption AND deltaOk AND delta < 0     # selling absorbed → bullish
bearAbsorb = absorption AND deltaOk AND delta > 0     # buying absorbed  → bearish
```

### 4. Regime filter
Absorption only reliably reverses in balance; in trends it's a pause. Entries require a balanced
regime:

```
[+DI, −DI, ADX] = ta.dmi(adxLen, adxLen)
balanced = (not enableRegime) OR ADX < adxMax
```

### 5. Overnight bias (Asia + London, gold) with buffer
The bias uses the **union of the Asia and London session ranges** on the gold reference symbol (or the
chart symbol, per `biasSource`) — i.e. the full overnight range before the NY open — plus an
**overnight VWAP** (volume-weighted average price across Asia + London). `biasMode` picks the
reference level: the **mid**, the **VWAP**, or **both must agree**:

```
ovHigh   = max(asiaHigh, londonHigh);  ovLow = min(asiaLow, londonLow)   # na-aware union
ovMid    = (ovHigh + ovLow) / 2
ovVWAP   = Σ(close·vol) / Σ(vol)  over Asia + London                     # resets each Asia open
bullBias = srcClose ≥ level + biasBufferR·R          # level = mid | VWAP | max(mid,VWAP)
bearBias = srcClose ≤ level − biasBufferR·R          # buffer avoids chop around the level
```

### 6. ATR-based dollar-risk sizing
The stop distance is `atrStopMult · atr`; size so being stopped loses a fixed dollar amount, rounded
to whole contracts unless fractional is enabled:

```
stopDist        = atrStopMult · atr                          # price distance
riskPerContract = stopDist · pointvalue                      # $ per contract if stopped
qty             = allowFractional ? raw : floor(raw),  raw = riskPerTradeUSD / riskPerContract
```

The ATR distances (stop, trail distance, trail activation) are **frozen at entry** so the stop doesn't
wander as ATR changes.

### 7. Free-trade lock (house money) — resting limit order
The scale-out is a **resting limit order at the lock price**, so it fills at that level (or better) and
**always banks the intended risk** — a market-on-close fill could bank far less. `R` (in price) = the
frozen ATR stop distance, so the lock price is `entry ± lockAtR · R`:

```
limit at entry ± lockAtR·R, qty = (100/lockAtR)%   →   banks ≈ 1R; remainder → breakeven + trail
```

At `lockAtR = 2`, close 50% at the lock price → bank ≈ 1R (full risk), the rest rides breakeven
(`+beOffsetTicks`) and an ATR trailing stop. That remaining position can no longer lose. **Trail
wiring is correct:** `trail_points` = activation (ATR-activation in ticks), `trail_offset` = trailing
distance.

### 8. Risk governors
- **Daily realized-loss halt:** if realized P&L since the NY open ≤ `−maxDailyLoss`, **new entries are
  blocked** but open trades keep their own stop (the protected runner is not liquidated). Day boundary
  is the **NY open**, not the instrument's daily bar.
- **Overtrading controls:** `maxTradesDay`, `minBarsBetween` entries, and `cooldownBars` after a losing
  trade.
- **Pre-close flatten window:** for the final `flattenBeforeCloseMin` minutes (default 15), entries are
  blocked and positions flattened; a hard session-end `close_all()` is the safety net. No overnight
  risk.

### 9. Walk-forward (in-sample / out-of-sample)
Holdout validation to fight overfitting. A **split date** divides history into in-sample (before) and
out-of-sample (on/after). The stats table **always reports IS and OOS separately** (each trade is
attributed by its closing-bar segment), and **Trade segment** can restrict trading to one side for a
pure holdout run:

```
Workflow:  set "In-sample only" → tune atrMult etc. on the IS column
           set "Out-of-sample only" (params frozen) → confirm the OOS column holds up
```

If the OOS profit factor / win rate collapses versus IS, the IS result was curve-fit. The OOS region
is shaded yellow on the chart.

Two **preset scenarios** (assume a ~2-year history load, 2024-06-21 → 2026-06-21) override the custom
date:

| Scenario | Split date | In-sample | Out-of-sample |
| --- | --- | --- | --- |
| A: 50/50 | `2025-06-21` | ~12 months | ~12 months |
| B: 75/25 | `2025-12-21` | ~18 months | ~6 months |

> **Data note.** Pine strategies use TradingView's own chart data — there is nothing to download. To
> backtest the full 2 years intraday you need a chart that loads that range (typically a Premium plan,
> or the Strategy Tester's **Deep Backtesting** mode). With less history, the OOS column is just
> sparse.

---

## Inputs reference

| Group | Input | Default | Meaning |
| --- | --- | --- | --- |
| Sessions | NY trading session | `0930-1600` | Entry window |
| Sessions | Asia reference session | `1800-0200` | Asia window for the overnight range |
| Sessions | London reference session | `0300-0930` | London window for the overnight range |
| Sessions | Reference symbol | `COMEX:MGC1!` | Micro gold futures for the bias |
| Sessions | Overnight bias source | `Reference symbol (gold)` | Use gold or the chart symbol for the bias |
| Sessions | Bias reference level | `Overnight mid` | `Overnight mid`, `Overnight VWAP`, or `Both agree` |
| Sessions | Session timezone | `America/New_York` | Timezone sessions are evaluated in |
| Sessions | Flatten N min before NY close | `15` | Flatten & block entries before close (0 = off) |
| Volume/Footprint | Footprint lower timeframe | `1` | Sub-bar resolution for delta (must be < chart TF) |
| Volume/Footprint | RVOL spike multiple | `1.8` | `rvol` must exceed this |
| Volume/Footprint | RVOL baseline length (days) | `20` | EMA length for the same-time-of-day baseline |
| Volume/Footprint | Min \|delta\| fraction | `0.10` | Min order-flow imbalance vs bar volume |
| Volatility unit | ATR / ADX length (shared) | `14` | Period for ATR **and** ADX |
| Volatility unit | R = initial stop (× ATR) **← master** | `1.5` | Defines `R`; the one knob to optimize |
| Volatility unit | Absorption max range (× R) | `0.4` | Bar range must be below this |
| Volatility unit | Runner trail distance & activation (× R) | `1.0` | Trail distance/activation, coupled to R |
| Volatility unit | Bias buffer (× R) | `0.1` | Dead-band around the overnight mid |
| Regime | Only fade in balanced regime | `true` | Require low ADX to enter |
| Regime | Max ADX to allow entries | `25` | Entry ceiling on ADX |
| Per-trade dollar risk | Risk per trade ($) | `500` | Loss if the initial stop is hit |
| Per-trade dollar risk | Max daily REALIZED loss ($) | `1500` | Realized daily loss that blocks entries (0 = off) |
| Per-trade dollar risk | Allow fractional / odd qty | `false` | Off = whole contracts (`floor`) |
| Overtrading | Max entries per day | `6` | Daily entry cap |
| Overtrading | Min bars between entries | `3` | Spacing between entries |
| Overtrading | Cooldown bars after a loss | `5` | Pause after a losing trade |
| Free-trade lock | Lock trigger (R multiple) | `2.0` | Peak-profit multiple of risk that fires the lock |
| Free-trade lock | Auto scale-out | `true` | Scale-out % = `100 / R` to bank full risk |
| Free-trade lock | Manual scale-out % | `50` | Used when auto is off |
| Free-trade lock | Breakeven offset ticks | `2` | Pad on the breakeven stop |
| Walk-forward | Enable IS/OOS split | `false` | Turn on the in-sample/out-of-sample split |
| Walk-forward | Trade segment | `All history` | Trade all, in-sample only, or out-of-sample only |
| Walk-forward | Split scenario | `Custom date` | `A: 50/50 (2025-06-21)`, `B: 75/25 (2025-12-21)`, or custom |
| Walk-forward | Custom split date | `2024-01-01` | Used when scenario = Custom; OOS = bars on/after |

---

## Visuals

- **Overnight High / Low / Mid / VWAP** — orange/grey/aqua level lines (Asia ∪ London gold bias reference).
- **Active stop** — teal line (ATR stop pre-lock, breakeven post-lock).
- Backgrounds: **NY session** blue, **flatten window** purple, **daily-loss halt** red, **trend
  regime (no entries)** grey, **out-of-sample region** yellow.
- **Long/Short** triangles mark signal bars.
- **Stats table** (top-right): **In-sample vs Out-of-sample** columns for trades, net $, profit factor
  and win %, plus overall **lock-hit %** / max drawdown and the split date/mode.

---

## Honest limitations

1. **No zero-loss strategy exists.** The lock only de-risks winners that reach `lockAtR`; trades
   stopped before then lose ≈ `riskPerTradeUSD`.
2. **Delta is still a proxy.** Close-in-range pressure is far better than bar-colour and handles dojis,
   but it is not true bid/ask tape. Consider `ta.requestVolumeDelta()` for a further upgrade.
3. **`pointvalue` is the chart symbol's.** Chart MGC so risk math matches; charting full-size GC makes
   each contract 10× the intended dollar risk.
4. **Rounding can give qty = 0** (no trade) when risk is too small for one contract — raise risk,
   tighten stop, or enable fractional (only where fractions are accepted).
5. **Backtest is still optimistic on fills.** Slippage (2 ticks) and per-contract commission are now
   modeled, and the lock scale-out is a limit order (fills at the lock price or better), but bar-based
   stop/trail fills remain idealized.
6. **Parameter surface is large** — walk-forward / out-of-sample test before trusting any curve.

---

## How to use

1. TradingView → **Pine Editor**, paste the script, **Add to chart** (chart **MGC**).
2. Confirm `pointvalue`, set `Risk per trade ($)` and the ATR multiples for your instrument.
3. Read the **stats table** and **Strategy Tester**; verify the **lock-hit %** is non-trivial (else the
   lock isn't doing much) before any live use.
