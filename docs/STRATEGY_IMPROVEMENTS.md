# Strategy Improvements

Prioritized improvement register for
[`volume_footprint_absorption_strategy.pine`](../scripts/volume_footprint_absorption_strategy.pine), written from
a quant/strategist review of the current code.

> **How to read "Likely improvement".** These are **directional, qualitative estimates**, not
> guarantees — they reflect the *expected* effect on out-of-sample performance and which failure mode
> each change addresses. Real impact must be confirmed by walk-forward testing. "Effectiveness" here
> means the blend of net expectancy, robustness across regimes, and backtest-to-live fidelity (i.e.
> how much the live result will resemble the backtest).

---

## Summary table

Status: ✅ implemented in the script · 🔬 methodology (user-run, can't be coded).

| # | Suggestion | Area | Severity | Status | Likely improvement to effectiveness | Why / what it fixes |
|---|------------|------|----------|--------|--------------------------------------|---------------------|
| 1 | **ATR-based stops, trail & absorption range** (replace fixed ticks) | Strategy | 🔴 High | ✅ | **High** — biggest robustness gain | Fixed 40-tick stops mean wildly different risk across regimes; ATR adapts so the edge survives volatility changes |
| 2 | **Time-of-day volume normalization (RVOL)** before the spike test | Strategy | 🔴 High | ✅ | **High** | Flat volume SMA fires mostly at open/close; current "edge" is partly a time-of-day artifact |
| 3 | **Fix trail parameter label/semantics swap** | Code bug | 🔴 High | ✅ | **Medium** (correctness) | `trail_points`=activation, `trail_offset`=distance now wired and labelled correctly |
| 4 | **Realistic costs: `cash_per_contract` commission + `slippage`** | Code/realism | 🔴 High | ✅ | **High** (backtest fidelity) | Per-contract commission + 2-tick slippage now modeled |
| 5 | **Improve delta (close-in-range pressure); fix doji bias** | Strategy | 🔴 High | ✅* | **Medium–High** | Volume signed by close-in-range; dojis ≈ 0. *Compile-safe estimator used; `ta.requestVolumeDelta()` remains a further upgrade |
| 6 | **Regime filter (trend vs balance) before fading absorption** | Strategy | 🟠 Med | ✅ | **High** | ADX gate: only fade absorption when balanced |
| 7 | **Guard `ltf` < chart timeframe** | Code bug | 🟠 Med | ✅ | **Low** (prevents silent failure) | `runtime.error` if footprint TF ≥ chart TF |
| 8 | **Base lock target & daily cap on *actual* risk; don't liquidate the runner on daily trip** | Risk | 🟠 Med | ✅ | **Medium** | Lock uses frozen stop × actual contracts; daily halt blocks entries only, runner kept on its stop |
| 9 | **Confirm "chart = MGC"; add guard/comment + bias source toggle** | Coherence | 🟡 Low | ✅ | **Medium** | Documented; `biasSource` toggle for gold vs chart |
| 10 | **Richer overnight context (range high/low + buffer + VWAP)** | Strategy | 🟡 Low | ✅ | **Medium** | High/low tracked & plotted; ATR dead-band; overnight VWAP + bias mode (mid / VWAP / both agree) |
| 11 | **Overtrading controls: max trades/day + post-loss cooldown + min spacing** | Risk | 🟡 Low | ✅ | **Medium** | All three implemented |
| 12 | **Tie daily reset to NY open, not `time("D")`** | Code | 🟡 Low | ✅ | **Low** | Reset on first NY-session bar |
| 13 | **On-chart stats table: trade count, profit factor, DD, lock-hit rate** | Validation | 🟠 Med | ✅ | **High (indirect)** | Table now shows trades, PF, win%, max DD, entries, lock-hit % |
| 14 | **Walk-forward / out-of-sample testing before believing any curve** | Validation | 🔴 High | ✅ | **Critical (indirect)** | Built-in IS/OOS split: split date, per-segment stats table, segment-restricted trading mode |
| 15 | **Correct lock fill: resting limit order at the lock price** | Risk | 🔴 High | ✅ | **High** (correctness) | Scale-out is a limit at `entry ± lockAtR·R` → always banks ≈1R, replacing the buggy peak-trigger + market-on-close |
| 16 | **Recency-weighted RVOL (EMA per minute-of-day) + warm-up gate** | Strategy | 🟠 Med | ✅ | **Medium** | Replaces the cumulative average; forgets stale volume regimes; first occurrence of each minute is non-tradable |
| 17 | **Add London to the overnight bias (Asia ∪ London range)** | Strategy | 🟡 Low | ✅ | **Medium** | Bias uses the full pre-NY overnight range; RVOL baseline already spans Asia/London/NY |
| 18 | **Migrate to Pine Script v6** | Code | 🟡 Low | ✅ | **Low** (maintenance) | `//@version=6` + na-safe boolean guards (bias, sign-change) |
| 19 | **Fix A: attach initial ATR stop on the entry bar** | Code bug | 🔴 High | ✅ | **High** (risk) | Stop was lagging entry-detection by ~1–2 bars; now placed in the entry block via the signal-bar close, active from the next bar |
| 20 | **Fix B: guard flip-exit against same-bar reversal** | Code bug | 🟠 Med | ✅ | **Medium** (correctness) | Flip-`close` no longer double-acts when a reversal entry already fired (`not shortSignal` / `not longSignal`) |
| 21 | **Couple parameters to one volatility unit R** | Robustness | 🔴 High | ✅ | **High** (anti-overfit) | 5 independent ATR multiples + ADX length → one master `atrMult` (R) + dimensionless ratios + shared `volLen` |
| 22 | **Preset walk-forward scenarios (A 50/50, B 75/25)** | Validation | 🟡 Low | ✅ | **Low** (convenience) | Scenario selector overrides the custom split date; presets assume a ~2-year load |
| 23 | **Reconcile sizing/stop ATR snapshot** | Code | 🟡 Low | ✅ | **Low** (precision) | Stop now freezes the same R used for sizing (`pendingStop`/`pendingTrail`) → dollar risk = intended |
| 24 | **Cooldown checks all newly-closed trades** | Code | 🟡 Low | ✅ | **Low** | Loops over every trade closed on the bar, not just the last |

Legend — Severity: 🔴 high / 🟠 medium / 🟡 low. Effort: Low (minutes) / Med (an iteration). Likely
improvement: relative expected lift in out-of-sample effectiveness, **subject to walk-forward
confirmation**.

---

## Grouped by theme

### A. Make the edge real and adaptive (1, 2, 5, 6, 10)
The current signal is a fixed-threshold absorption read off a crude delta proxy with a binary
overnight-midpoint bias. The highest-leverage work is making each component **adaptive** (ATR stops,
RVOL volume, true volume delta) and **regime-aware** (don't fade trends). Expect the largest and most
durable performance gains here — but also the most retesting.

### B. Make the backtest tell the truth (3, 4, 7, 13, 14, 15)
Several items don't change the idea — they stop the backtest from lying. Correct costs, slippage, the
trail-semantics bug, and the LTF guard close the gap between simulated and live results. The stats
table and walk-forward are how you *measure* every other change instead of guessing.

### C. Tighten risk behavior (8, 11, 12)
Refinements to the money-management layer: size off realized risk, don't let the daily circuit breaker
liquidate the house-money runner, throttle overtrading, and align the day boundary with the NY
session.

---

## Suggested sequencing

1. **Truth first (4, 3, 7):** correct costs/slippage, fix the trail swap, guard the LTF — cheap, and
   everything you measure afterward depends on them.
2. **Adaptivity (1, 2):** ATR stops and RVOL volume — the two changes most likely to move
   out-of-sample results.
3. **Instrumentation (13):** add the stats table so the next changes are measured, not guessed.
4. **Edge quality (5, 6):** real volume delta + a regime filter.
5. **Validate (14):** walk-forward the whole thing before trusting it.
6. **Polish (8, 9, 10, 11, 12, 15):** risk and coherence refinements.

---

## Caveats

- Impact ratings are **expectations, not measurements**. A change rated "High" can still test flat or
  negative on your instrument and timeframe — that's exactly what walk-forward is for.
- Items can interact: ATR stops (1) change the meaning of dollar-risk sizing, and RVOL (2) changes how
  often signals fire, which changes how often the lock (15) triggers. Re-measure after each, not just
  at the end.
- None of this addresses whether absorption is a *persistent* edge on your market — that is the open
  research question the validation items (13, 14) exist to answer.
