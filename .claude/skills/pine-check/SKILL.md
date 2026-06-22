---
name: pine-check
description: Pre-paste self-review of the Pine strategy — check v6 na-safety, R-coupling, lock/exit wiring, and risk invariants, then remind to verify compile + trade count in TradingView. Use before handing the .pine to the user to paste into TradingView.
---

# pine-check

A structured self-review of `scripts/volume_footprint_absorption_strategy.pine`. This environment
**cannot compile Pine**, so this is a manual dry-run, not a guarantee. Produce a checklist with
`file:line` references and a clear PASS/FAIL per item, then state what the user must verify in
TradingView.

## Checklist

**Language / safety**
- [ ] `//@version=6` present.
- [ ] Booleans used in `if`/ternary are na-safe (`not na(...)` guards on bias, `sigChanged`, etc.).
- [ ] `request.security_lower_tf` is guarded by the `ltfOk` check (footprint TF < chart TF).
- [ ] No leftover references to removed params (old ATR multiples, `eTrailD`/`eTrailAct`, etc.).

**Risk invariants**
- [ ] `R = atrMult × ATR` is the single volatility unit; stop/trail/absorb-range/buffer are ratios of `R`
      (no reintroduced independent ATR multiples).
- [ ] Sizing and the frozen stop use the **same R snapshot** (`pendingStop`/`pendingTrail` → `eStopDist`).
- [ ] Initial protective stop is placed **in the entry block** (no lag) and refined on `sigChanged`.

**Lock / exits**
- [ ] Lock scale-out is a **resting limit** (`LockL`/`LockS`) at `entry ± lockAtR·R`, issued once
      (not re-issued after `locked`).
- [ ] Full-size protective stop (`RunL`/`RunS`) covers the position pre-lock; upgrades to breakeven +
      trail post-lock.
- [ ] Flip-exit is guarded with `not shortSignal` / `not longSignal` (no double-act on reversals).

**Sessions / governors**
- [ ] Daily-loss halt **blocks new entries only** (realized P&L since NY open); does not liquidate the runner.
- [ ] Pre-close flatten window + hard EOD `close_all()` → no overnight positions.
- [ ] Overtrading caps (max/day, spacing, cooldown over **all** newly-closed trades) intact.

**Context**
- [ ] Bias uses overnight (Asia ∪ London) mid/VWAP per `biasMode`; reference symbol requested with
      `lookahead_off`.

## Always report to the user
- "I can't compile Pine here — paste it into the TradingView Pine editor to confirm it builds."
- "On the chart, check the **trade count** (stats table). The multi-filter AND-chain may trade too
  rarely to be statistically meaningful — the current top risk."
- Eyeball the `RunL`/`LockL` behaviour (single clean scale-out + always-protected remainder) and a
  reversal bar (single clean flip).
