# Proposal: Hyperparameter Tuning for the Absorption Strategy

**Status:** proposal / design — not yet implemented.
**Goal:** systematically tune the strategy's parameters to **maximize risk-adjusted profit while
limiting drawdown**, using a principled optimization algorithm and a walk-forward protocol that does
not simply curve-fit history.

Related: [`volume_footprint_absorption_strategy.pine`](../scripts/volume_footprint_absorption_strategy.pine),
[`README.md`](../README.md), [`STRATEGY_IMPROVEMENTS.md`](STRATEGY_IMPROVEMENTS.md).

---

## 1. The core problem

We have ~10 meaningful parameters (after the `R`-coupling work). Hand-tuning is slow, biased, and
prone to overfitting. We want an algorithm to search the space — but with two hard realities:

1. **"Maximize profit" alone is a trap.** The highest-profit parameter set in-sample is almost always
   over-fit and has ugly drawdown. The objective **must** trade profit off against drawdown and
   penalize statistically fragile results.
2. **TradingView cannot be optimized programmatically.** There is no official API to sweep inputs and
   read backtest results. The Strategy Tester's optimizer is manual/limited, and browser-automation of
   tradingview.com risks violating their Terms of Service. **Therefore the optimization must run on a
   Python re-implementation of the strategy**, with the winning parameters then **re-validated inside
   TradingView's Deep Backtester** (because fill models differ).

---

## 2. Recommended architecture

```
 historical MGC + gold ref data (CSV/parquet)
        │
        ▼
 Python re-implementation of the strategy  ──►  vectorised/event backtester
 (backtesting.py or vectorbt)                    (returns equity curve + trade list)
        │
        ▼
 Optuna study (Bayesian TPE, multi-objective)  ──►  walk-forward harness (anchored folds)
        │                                              │
        ▼                                              ▼
 Pareto-optimal parameter sets  ──►  stability / overfitting filters  ──►  shortlist
        │
        ▼
 Re-validate shortlist in TradingView Deep Backtest  ──►  paper trade  ──►  (maybe) live
```

**Why Python, not Pine:** speed (thousands of backtests), automation, access to mature optimizers
(Optuna), and proper walk-forward orchestration. **Pine remains the source of truth for live trading**
— Python is the tuning lab. A small acceptance test (same params, same period) should confirm the
Python and Pine equity curves agree within tolerance before trusting the port.

---

## 3. Objective function (the heart of the proposal)

We want **high profit AND low drawdown**. Two equivalent ways to express this:

### Option A — single risk-adjusted ratio (simple, recommended to start)
Optimize the **Calmar ratio** (annualized return ÷ max drawdown) or **Sortino** (return ÷ downside
deviation). Both *inherently* balance profit against pain:

```
Calmar  = CAGR / |MaxDrawdown|
Sortino = (mean_return − target) / downside_deviation
```

### Option B — multi-objective Pareto (more informative)
Optuna supports multi-objective studies. Optimize **two objectives simultaneously**:

```
maximize   net_profit        (or CAGR)
minimize   max_drawdown
```

This yields a **Pareto front** — the set of parameter combinations where you can't improve profit
without accepting more drawdown. You then pick a point matching your risk appetite, instead of
trusting one blended number. **This is the cleanest expression of "maximize profit, limit drawdown."**

### Hard constraints (applied as penalties / pruning, both options)
A parameter set is **rejected** (score = −∞ / pruned) unless it passes:

| Constraint | Rationale |
| --- | --- |
| `trades ≥ MIN_TRADES` (e.g. 100 per fold) | too few trades → result is luck, not edge |
| `max_drawdown ≤ DD_CEILING` (e.g. 15% of equity) | drawdown is a hard limit, not a soft cost |
| `profit_factor ≥ 1.1` | reject barely-break-even sets |
| `exposure within sane bounds` | reject degenerate "1 trade" or "always in" sets |

Optionally add a small **stability penalty** so the optimizer prefers parameter values in a *plateau*
(neighbours also perform well) over a sharp, fragile spike.

---

## 4. Parameter search space

Tune the **edge/risk** parameters; **fix** structural ones (sessions, symbol, costs). Suggested ranges:

| Parameter | Type | Suggested range / grid | Notes |
| --- | --- | --- | --- |
| `atrMult` (master R) | float | 1.0 – 3.0 (step 0.25) | the single most important knob |
| `absorbRangeR` | float | 0.2 – 0.8 | how "tight" the absorption bar must be |
| `trailR` | float | 0.5 – 2.0 | runner trail distance |
| `biasBufferR` | float | 0.0 – 0.5 | dead-band around the overnight level |
| `rvolMult` | float | 1.3 – 3.0 | volume-spike threshold |
| `rvolDays` | int | 10 – 40 | RVOL baseline length |
| `deltaThreshFrac` | float | 0.0 – 0.4 | minimum order-flow imbalance |
| `adxMax` | float | 15 – 35 | regime ceiling |
| `lockAtR` | float | 1.5 – 3.0 (step 0.5) | profit lock trigger |
| `volLen` | int | 10 – 30 | shared ATR/ADX length |
| **Fixed** | — | sessions, `biasMode`, costs, throttle caps | not optimized (or optimized last, separately) |

Keeping the count ~10 and the ranges tight (thanks to `R`-coupling) is itself an overfitting defence —
fewer dimensions, smaller search.

---

## 5. Algorithm choice

| Method | Verdict |
| --- | --- |
| **Grid search** | Simple, exhaustive, but explodes combinatorially (10 params → millions). Use only for a 2–3 param sanity sweep. |
| **Random search** | Surprisingly strong baseline; good for a first pass. |
| **Bayesian optimization (Optuna TPE)** ✅ | **Recommended.** Sample-efficient, handles mixed int/float, supports multi-objective + pruning. Best profit-per-backtest. |
| **Genetic / CMA-ES** | Good for rugged landscapes; heavier to tune. A reasonable alternative if TPE stalls. |

**Recommendation:** Optuna with the **TPE** sampler, multi-objective (Option B), with the **median
pruner** to kill hopeless trials early. Random search as a cheap warm-start.

---

## 6. Walk-forward optimization (non-negotiable)

Optimizing on all history then reporting that same history is the classic mistake. Use
**anchored (or rolling) walk-forward**: optimize on a training window, measure on the *next* unseen
window, roll forward, repeat. Report **out-of-sample stitched performance only**.

```
Fold 1:  train[2022-2023]            → test[2023-H1]
Fold 2:  train[2022-2023-H1]         → test[2023-H2]
Fold 3:  train[2022-2024]            → test[2024-H1]
 ...                                   (anchored: train start fixed; rolling: train window slides)
Result:  concatenate the TEST segments → the honest equity curve
```

This mirrors — and supersedes — the single IS/OOS split already built into the Pine script (scenarios
A/B). The Pine split is for **manual** confirmation of a chosen set; the Python harness does it
**automatically across many folds**.

**Walk-Forward Efficiency (WFE):** report `OOS_performance / IS_performance` per fold. WFE ≳ 0.5 is
encouraging; WFE near 0 (or negative) means the in-sample tuning didn't generalize → reject.

---

## 7. Overfitting safeguards (must-haves)

1. **Walk-forward only** for the headline number (Section 6).
2. **Minimum trades per fold** (Section 3) — enforced.
3. **Parameter plateau check** — prefer regions where neighbours also score well; flag/penalize lone
   spikes. Visualize with Optuna's contour/slice plots.
4. **Multiple-testing correction** — thousands of trials inflate the best Sharpe by chance. Report the
   **Deflated Sharpe Ratio** (Bailey & López de Prado) or at least be explicit about trials run.
5. **Cross-instrument check** — re-run the *winning* params on other futures (e.g. MES, MNQ, MCL).
   If the edge only exists on gold, treat it as fragile until proven otherwise.
6. **Cost stress test** — re-run best params with 2× commission/slippage; an edge that dies under
   modest cost increases isn't robust.

---

## 8. Code sketch (Optuna + backtesting.py)

> Illustrative — assumes the strategy is ported to a `Strategy` class and data is loaded.

```python
import optuna
from backtesting import Backtest
from strategy_port import AbsorptionStrategy   # Python port of the .pine logic
from walkforward import anchored_folds          # yields (train_df, test_df) pairs

DATA = load_mgc_with_gold_reference()           # OHLCV + overnight reference series
MIN_TRADES, DD_CEILING = 100, 0.15

def run_backtest(df, params):
    bt = Backtest(df, AbsorptionStrategy, cash=100_000,
                  commission=0.62, trade_on_close=True)   # match Pine costs
    stats = bt.run(**params)
    return stats   # net profit, max drawdown %, trades, profit factor, sortino, ...

def objective(trial):
    params = dict(
        atr_mult        = trial.suggest_float("atr_mult", 1.0, 3.0, step=0.25),
        absorb_range_r  = trial.suggest_float("absorb_range_r", 0.2, 0.8),
        trail_r         = trial.suggest_float("trail_r", 0.5, 2.0),
        bias_buffer_r   = trial.suggest_float("bias_buffer_r", 0.0, 0.5),
        rvol_mult       = trial.suggest_float("rvol_mult", 1.3, 3.0),
        rvol_days       = trial.suggest_int("rvol_days", 10, 40),
        delta_thresh    = trial.suggest_float("delta_thresh", 0.0, 0.4),
        adx_max         = trial.suggest_float("adx_max", 15, 35),
        lock_at_r       = trial.suggest_float("lock_at_r", 1.5, 3.0, step=0.5),
        vol_len         = trial.suggest_int("vol_len", 10, 30),
    )
    oos_profit, oos_maxdd, total_trades = 0.0, 0.0, 0
    for train_df, test_df in anchored_folds(DATA):
        # (optional) light inner-tune on train_df; here we just evaluate on test
        s = run_backtest(test_df, params)
        oos_profit  += s["Equity Final [$]"] - 100_000
        oos_maxdd    = max(oos_maxdd, s["Max. Drawdown [%]"])
        total_trades += s["# Trades"]

    # Hard constraints → prune
    if total_trades < MIN_TRADES or oos_maxdd > DD_CEILING * 100:
        raise optuna.TrialPruned()

    return oos_profit, oos_maxdd            # multi-objective: maximize, minimize

study = optuna.create_study(
    directions=["maximize", "minimize"],    # profit ↑, drawdown ↓  → Pareto front
    sampler=optuna.samplers.TPESampler(),
    pruner=optuna.pruners.MedianPruner(),
)
study.optimize(objective, n_trials=2000, n_jobs=-1)

# Inspect the Pareto front; pick by risk appetite
for t in study.best_trials:
    print(t.values, t.params)
```

For a faster vectorized alternative, **vectorbt** can sweep parameter grids across the full series in
one pass — useful for the random-search warm-start and for plotting profit/drawdown heatmaps.

---

## 9. End-to-end workflow

1. **Port & verify** the strategy to Python; confirm its equity curve matches Pine on a fixed period.
2. **Warm-start** with random search (a few hundred trials) to map the landscape.
3. **Optimize** with Optuna multi-objective under anchored walk-forward (Sections 6–7).
4. **Filter** the Pareto front by the safeguards (min trades, plateau, deflated Sharpe, cost stress).
5. **Shortlist** 2–3 parameter sets at different risk points.
6. **Re-validate in TradingView** Deep Backtester (fills differ from Python) — the winning set must
   still look good there.
7. **Paper-trade** the chosen set for weeks before any capital.
8. **Schedule periodic re-tuning** (e.g. quarterly) — edges decay; treat parameters as perishable.

---

## 10. Risks & limitations (be honest)

- **Optimization ≠ edge.** If the underlying absorption signal has no real edge, no tuner will create
  one — it will only find the luckiest noise. Tuning *amplifies* whatever is there, good or bad.
- **Port fidelity risk.** Any mismatch between the Python port and Pine (session handling, intrabar
  fills, the limit-order lock) invalidates the tuning. The acceptance test in Step 1 is mandatory.
- **Multiple testing.** Thousands of trials *will* produce an impressive in-sample result by chance;
  the deflated-Sharpe / WFE discipline is what separates signal from mirage.
- **Survivorship/roll effects** in continuous-contract data can bias results; use a properly
  back-adjusted series.
- **Compute & data cost.** 2000 trials × multi-fold × 2 years intraday is non-trivial; budget for it.

---

## 11. Suggested milestones

| # | Deliverable | Output |
| --- | --- | --- |
| M1 | Python port + Pine-parity acceptance test | curve match within tolerance |
| M2 | Walk-forward harness + objective/constraints | reproducible OOS metric |
| M3 | Optuna study (multi-objective) | Pareto front + plots |
| M4 | Safeguard filtering + cross-instrument/cost stress | robust shortlist |
| M5 | TradingView re-validation + paper-trade plan | go/no-go decision |

---

*Bottom line:* tune in Python with **Optuna multi-objective (profit ↑, drawdown ↓) under walk-forward**,
gate every result behind **minimum-trades + drawdown-ceiling + deflated-Sharpe** safeguards, then
**re-validate the winners in TradingView** before risking anything. The objective function and the
walk-forward discipline matter far more than the choice of optimizer.
