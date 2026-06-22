# CLAUDE.md — `PINE` repo (Absorption trading strategy)

Scoped guidance for Claude Code when working in the **`PINE` repo** at `C:\BMADevelopment\Git\PINE`.
This is a self-contained **TradingView Pine Script trading strategy** and its docs, in its **own git
repo** — unrelated to the neighbouring CoreFiling/XBRL repo. Do not apply that repo's
Python/uv/release conventions here.

This `CLAUDE.md` and `README.md` live at the **repo root** (so Claude Code auto-loads this file);
all other docs are in `docs/`.

Repo layout:
```
PINE/  CLAUDE.md  README.md  .gitattributes (eol=lf)  .gitignore (*.zip)
  scripts/volume_footprint_absorption_strategy.pine   ← the strategy
  docs/   STRATEGY_IMPROVEMENTS · BEGINNERS_GUIDE · PARAMETER_TUNING_PROPOSAL · SESSION_LOG
```
Git: three commits so far (initial, reorg + line endings, doc updates). **No remote; nothing pushed.**

> Full history of how this was built: [`SESSION_LOG.md`](docs/SESSION_LOG.md).
> Mechanics & math: [`README.md`](README.md). Beginner intro: [`BEGINNERS_GUIDE.md`](docs/BEGINNERS_GUIDE.md).

## What this is
A **Pine Script v6 `strategy`** that fades intraday **volume absorption** on **micro gold futures
(MGC)** in the NY session, using an Asia+London overnight reference (range + VWAP) for directional
bias, with ATR-adaptive risk, a resting-limit-order "free-trade" profit lock, overtrading governors,
and a built-in in-sample/out-of-sample (walk-forward) split with an on-chart stats table.

Main file: `scripts/volume_footprint_absorption_strategy.pine`. Docs live in `docs/`.

## Hard constraints / invariants (do not relearn or violate)
- **Pine v6** (`//@version=6`). Keep boolean expressions na-safe (guard with `not na(...)`).
- **Intended chart symbol = MGC.** `syminfo.pointvalue`/costs come from the charted symbol; charting
  full-size GC makes every contract 10× the intended dollar risk.
- **`R = atrMult × ATR`** is the single volatility unit. Stop = 1R; absorption range, trail distance,
  and bias buffer are dimensionless **ratios of R**. ATR & ADX share `volLen`. Preserve this coupling
  when adding features — do **not** reintroduce independent ATR multiples (it was deliberately removed
  to cut overfitting surface).
- **Volume delta is a proxy** (close-in-range pressure), not real bid/ask. Dojis ≈ 0. Upgrading to
  `ta.requestVolumeDelta()` is allowed but verify it compiles.
- **Free-trade lock = resting LIMIT order** at `entry ± lockAtR·R`, scaling `100/lockAtR`% to bank
  ≈1R, remainder → breakeven + ATR trail. Do not revert to peak-trigger + market-on-close (that was a
  bug — banks an arbitrary amount).
- **Daily-loss halt blocks new entries only** (realized P&L since NY open); it must **not** liquidate
  the protected runner. Day boundary = NY open, not `time("D")`.
- **No overnight positions**: pre-close flatten window + hard EOD `close_all()` safety net.
- **I cannot compile/run Pine in this environment.** Treat every edit as unverified until the user
  confirms it builds in the TradingView Pine editor. Always say so.

## Code conventions in the `.pine`
- Section banner comments (`// ===== NAME =====`) delimit logical blocks; keep them.
- `var` state machines for entry tracking: `entryPx`, `eStopDist`, `eTrail`, `locked`, plus
  `pendingStop`/`pendingTrail` (the R snapshot captured at the entry bar so the frozen stop matches the
  size used). Entry detection = `sigChanged` (na-guarded sign change).
- Exits use two ids per side: `RunL`/`RunS` (protective stop, upgraded to breakeven+trail post-lock)
  and `LockL`/`LockS` (partial take-profit limit). The initial `Run*` stop is placed **in the entry
  block** (using signal-bar `close`) so protection isn't delayed.
- Stats `table` is rebuilt on `barstate.islast` with In-sample vs Out-of-sample columns via the
  `f_cell()` helper.
- Inputs are grouped (`grpSess`, `grpVD`, `grpVol`, `grpRegime`, `grpRisk`, `grpThrottle`, `grpLock`,
  `grpWF`). Keep new inputs in the right group.

## Walk-forward
- `splitTime` (custom) or `wfScenario` presets: **A 50/50 → 2025-06-21**, **B 75/25 → 2025-12-21**
  (derived from session date 2026-06-21, assuming ~2-year history). `wfMode` restricts trading to a
  segment for holdout runs. Per-segment stats accumulate by the closing-bar segment.
- True **rolling multi-fold** walk-forward + automated tuning is a **Python** task — see
  `PARAMETER_TUNING_PROPOSAL.md` (Optuna multi-objective: profit ↑, drawdown ↓). Not yet built.

## Project skills (`.claude/skills/`)
- **`/sync-docs`** — after editing the `.pine`, update README to match + log `STRATEGY_IMPROVEMENTS`
  and `SESSION_LOG` rows.
- **`/pine-check`** — pre-paste self-review checklist (invariants, na-safety, lock/exit wiring) +
  the "verify compile / check trade count in TradingView" reminders.
- **`/commit-pine`** — scoped Conventional Commit, LF endings, **no push / no remote** unless asked.

Typical loop: edit `.pine` → `/pine-check` → `/sync-docs` → `/commit-pine`.

## How to resume this work
1. Read `SESSION_LOG.md` (chronology + decisions) and skim `STRATEGY_IMPROVEMENTS.md` (status of
   items 1–24).
2. If editing the strategy: keep the invariants above; update `README.md` inputs/concepts to match;
   log the change as a new row in `STRATEGY_IMPROVEMENTS.md`.
3. Remind the user to verify compilation in TradingView and to **check the trade count** — the
   multi-filter AND-chain may trade too rarely to be statistically meaningful (current top risk).

## Likely next requests (and where they go)
- **Tuning implementation** → build `strategy_port.py` + `tune.py` per `PARAMETER_TUNING_PROPOSAL.md`
  (Python; needs MGC + gold reference data the user supplies — I can't download market data).
- **Robustness tweaks** discussed but not done: `hlc3` VWAP, roll-aware reference series, intraday
  equity circuit breaker (gap risk), `ta.requestVolumeDelta()`.
- **CSV market data** for an external backtester → outline sources; cannot fetch data here.

## Git workflow here
- Files are committed locally; **no remote is configured and nothing has been pushed**. Don't add a
  remote or push unless asked.
- Commit only when asked. Keep line endings LF (`.gitattributes` enforces it); keep `*.zip` ignored.
- When editing the strategy, also update `README.md` to match and log a row in
  `STRATEGY_IMPROVEMENTS.md`.

## Don'ts
- Don't push or open PRs unless asked.
- Don't import the neighbouring CoreFiling repo's tooling, CI, or release flow into this repo.
- Don't claim the strategy is profitable/verified — it is self-consistent but unproven; profitability
  requires the user's TradingView backtest + walk-forward.
