---
name: sync-docs
description: Sync the PINE repo docs after a strategy change — update README to match the .pine inputs/concepts, append a STRATEGY_IMPROVEMENTS row, and add a SESSION_LOG entry. Use whenever scripts/volume_footprint_absorption_strategy.pine was edited.
---

# sync-docs

Keep the docs in lockstep with the strategy after any edit to
`scripts/volume_footprint_absorption_strategy.pine`. Run this before committing a strategy change.

## Steps

1. **Diff inputs.** List every `input.*(...)` in the `.pine` and compare to the **Inputs reference**
   table in `README.md`. Add/rename/remove rows so they match exactly (group, label, default,
   meaning). Watch for renamed/removed params (e.g. the `R`-coupling removed independent ATR multiples).

2. **Update concepts/visuals.** If logic changed (new signal, new exit, new plot/table cell), update
   the matching **Concepts and math** subsection and the **Visuals** list in `README.md`. Keep the
   math expressions consistent with the code.

3. **Log the improvement.** Append a numbered row to `docs/STRATEGY_IMPROVEMENTS.md` (continue the
   sequence; set status ✅ if implemented) describing what changed and why it matters.

4. **Log the session step.** Add a row to the chronology table in `docs/SESSION_LOG.md` (request →
   outcome), and update the "Top open risks / next steps" if the change opened or closed one.

5. **Check links.** Root `README.md`/`CLAUDE.md` link into `docs/…` and `scripts/…`; files in `docs/`
   link to the script via `../scripts/…` and to the root README via `../README.md`. Don't break these.

6. **Stop before committing** unless the user asked to commit — hand off to `/commit-pine`.

## Invariants to preserve while syncing
- Strategy is **Pine v6**, charted on **MGC**.
- `R = atrMult × ATR` is the single volatility unit; other distances are ratios of `R`.
- Lock is a **resting limit order**; daily-loss **blocks entries only**; **no overnight** positions.
- Never claim the strategy is profitable/verified — it is unproven pending the user's backtest.
