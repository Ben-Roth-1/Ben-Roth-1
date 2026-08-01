# Fantasy Football Draft Assistant — Roadmap

Build order is deliberate: each phase ships something usable on its own, and the
phases are sorted by **expected edge per unit of effort**, not by how interesting
they are. Phase 5 is the most fun and the least valuable — do not start there.

**Guiding principle:** converting projections into draft decisions is where the
edge is. Beating public consensus projections is hard and mostly saturated. A
solid VORP + scarcity + availability engine on free consensus projections beats a
great projection model with naive best-player-available logic.

---

## Phase 0 — Foundations

- [ ] Pick language/stack (leaning Python: `nfl_data_py`, pandas, scikit-learn, DuckDB)
- [ ] Repo scaffolding: package layout, dependency management, formatter, linter
- [ ] Test harness + CI
- [ ] Define the **league config** schema — this is load-bearing for everything downstream
  - [ ] Roster slots (QB/RB/WR/TE/FLEX/superflex/K/DST, bench size, IR)
  - [ ] Scoring rules (PPR value, TE premium, passing TD value, bonuses)
  - [ ] League size, draft type (snake vs auction), your draft slot
- [ ] Decide storage: flat parquet vs DuckDB vs SQLite

## Phase 1 — Data ingestion

- [ ] **nflverse** ingest (`nfl_data_py` / `nflreadr`) — the backbone
  - [ ] Weekly player stats
  - [ ] Play-by-play (for opportunity metrics)
  - [ ] Snap counts
  - [ ] Rosters + depth charts
  - [ ] Next Gen Stats
- [ ] **ADP** ingest — required for availability modeling, must be format-specific
  - [ ] Fantasy Football Calculator
  - [ ] Sleeper API
  - [ ] Underdog (best-ball ADP skews differently — tag the source)
- [ ] Injury reports / practice participation
- [ ] Betting lines — team totals are a strong projection input
- [ ] Player ID crosswalk across sources (GSIS / PFR / Sleeper / ESPN IDs) — expect this to be annoying
- [ ] Caching layer so we're not re-hitting APIs on every run
- [ ] Snapshot/versioning of raw pulls so backtests are reproducible

## Phase 2 — Baseline draft engine (SHIP THIS FIRST)

The minimum viable useful product. Consensus projections in, ranked board out.

- [ ] Ingest consensus projections (FantasyPros / Sleeper) as the baseline
- [ ] **Scoring engine** — apply league config to convert raw stat lines to fantasy points
- [ ] **Replacement level** calculation per position, derived from league size + roster slots
  - [ ] Handle FLEX correctly (replacement level is a blend, not per-position)
  - [ ] Handle superflex (changes QB valuation dramatically)
- [ ] **VORP** rankings for the specific league config
- [ ] **Tiering** — cluster players into tiers, surface tier cliffs
  - [ ] Try simple gap-based tiers before reaching for clustering algorithms
- [ ] CLI or notebook that dumps a ranked draft board
- [ ] Sanity-check output against public rankings; investigate every large disagreement

## Phase 3 — Availability & the actual draft decision

Turns "who is best" into "who is best that I will lose if I wait" — the real question.

- [ ] Model P(player available at pick N) from ADP mean + variance
  - [ ] Fit ADP variance empirically from historical draft data, don't assume normal
- [ ] Expected-value-of-waiting calculation across your next 1–2 picks
- [ ] Opponent roster-need tracking (who between me and my next pick still needs an RB?)
- [ ] Condition availability on opponent need, not just raw ADP
- [ ] Draft board UI showing: VORP, tier, P(available next pick), positional run alerts
- [ ] Live draft state input (manual entry at minimum)

## Phase 4 — Monte Carlo draft simulation

Single highest-value component. Simulation + optimization, not ML.

- [ ] Opponent draft-behavior model (ADP-based sampling + roster need)
- [ ] Simulate remainder of draft N thousand times per decision
- [ ] Roster evaluation function — simulate a season from a completed roster
  - [ ] Weekly lineup optimization (start/sit) inside the season sim
  - [ ] Injury/games-missed model
  - [ ] Bye week handling
- [ ] Pick the choice maximizing expected roster value, not expected points
- [ ] Report decision confidence — flag when top choices are within noise
- [ ] Performance work: this needs to run in under ~30s per pick to be usable live

## Phase 5 — Custom projections (LAST)

Only start once Phases 1–4 are solid. Expected edge here is small and niche.

- [ ] Feature engineering, opportunity-first:
  - [ ] Target share, air yards share, route participation
  - [ ] Carry share, goal-line/red-zone opportunity share
  - [ ] Snap %
  - [ ] Team pace, implied team total, pass rate over expectation
  - [ ] O-line quality
  - [ ] Age curves by position
  - [ ] Depth chart position + target/carry competition changes
- [ ] Model: gradient boosting (XGBoost/LightGBM). Dataset is small — no deep learning
- [ ] **Predict distributions, not point estimates** — quantile regression or bootstrap
  - [ ] Needed for floor-vs-ceiling decisions (floor early, variance late)
- [ ] Focus effort on the niches where public projections are laziest:
  - [ ] Rookies
  - [ ] Post-injury returns
  - [ ] Players with changed situations (new team, new OC, departed target hog)
- [ ] Blend with consensus rather than replacing it; consensus is a strong prior

---

## Evaluation & backtesting (cross-cutting — do not defer)

- [ ] **Strict temporal splits.** Never train on data that postdates the prediction target
- [ ] Leakage audit — using full-season stats to "predict" that same season inflates results enormously
- [ ] **Evaluate by simulated league finish, not RMSE.** A model that nails WR60's
      projection but misses the RB tier cliff is worse than useless
- [ ] Backtest by *drafting* in past seasons against real historical draft data
- [ ] Baselines to beat, in order: ADP, consensus rankings, consensus + VORP
- [ ] Survivorship bias check — training only on players with meaningful stats hides the bust rate
- [ ] Re-validate per scoring format; a standard-scoring model is wrong for PPR and
      badly wrong for TE-premium

## Known traps

- Point projections cannot express floor vs ceiling — carry uncertainty end to end
- Efficiency metrics are mostly noise year over year; volume/opportunity predicts
- ~272 games and ~500 relevant players per season is a tiny dataset — overfitting is the default outcome
- Best-ball ADP ≠ redraft ADP ≠ your platform's ADP
- Free-agency and preseason news move valuations more than any model does — plan for a manual override

## Stretch / later

- [ ] Platform integrations: Sleeper API (easiest), ESPN, Yahoo
- [ ] Auction draft support (different optimization problem — budget allocation)
- [ ] Keeper/dynasty valuation (multi-year, needs age curves + contract context)
- [ ] In-season waiver wire and start/sit using the same projection stack
- [ ] Trade evaluator

---

## Open questions

- [ ] Which league(s) is this for? Exact size, scoring, roster settings?
- [ ] Snake or auction? Keeper/dynasty or pure redraft?
- [ ] Which platform hosts the draft (determines live-integration feasibility)?
- [ ] Target: live in-draft assistant, or pre-draft prep tool? Changes the latency budget
