# JHESS AI Engine

This file describes the AI engine shipped in `jhess-app.js` and the changes made in the 2026-12-28 overhaul.

## Source of rules

- `Rules.txt` (build `20261226-075553`) is the authoritative rules source.
- `S_Strat.txt` (strategy version `SSTRAT-2026-12-28-2`) is the strategy reference.
- `Strategy.txt`, `strategy.txt` and `strats.txt` redirect to `S_Strat.txt`.
- The engine is written for JHESS specifically. It does not treat the game as standard chess.

## What was already in the shipped engine

The live client already contains a large rule-aware engine:

- Legal move generator for the Real Realm and Ghost Realm.
- Plain-state `botApply` with halos, stationary captures, solid spirits, resurrection, horns, the royal curse, Queen countdown, imprisonment, portal victory and repetition precedence.
- `botEval` with piece-stage values, portal distance, portal pair value, crown safety, countdown pressure and optional mobility scoring.
- Strategic progress tracker and anti-stagnation stages.
- Strategic sacrifice planner with bounded proof search.
- Portal planner with route, corridor and verification logic.
- Multi-victory strategy planner with route and objective scoring.
- Root tactical floor: every root move is checked for immediate wins, immediate losses and imprisonment.
- Time-budgeted iterative alpha-beta search with transposition table, capture quiescence leaf, game-state key and async yielding.

## Changes in this overhaul

### 1. New difficulty tier

`6: FUGRA — TRANSCEND` was added in `BOT_DIFFICULTY`:

- Default: depth 6, 3000 ms budget.
- Low-power devices: depth 4, 900 ms budget.
- Planning and sacrifice tables also have tier-6 values.

The Versus Bot and Auto Play menus now include the FUGRA — TRANSCEND button in `index.html`.

### 2. Stronger search

`botSearch` and the root loop in `botChooseAction` now use:

- Iterative deepening from depth 3 up to depth 6 (up to 7 after late plan stages, capped at 8).
- Alpha-beta minimax with fail-soft bounds.
- Principal Variation Search (null-window probe with re-search on failure).
- Late move reductions for quiet moves at depth 4 or more, after the first 5 searched moves, with full-depth re-search when a reduced move beats the bound.
- Killer move heuristic (two killers per ply).
- History heuristic for quiet moves that cause cutoffs.
- Aspiration window at depth 4 or more; fail-high is re-searched with an open upper bound.
- Move ordering: captures first, then killers, then history scores.
- Compact sorted path signature for the transposition table key.
- Selective root width at depth 4 or more: top 5 ranked candidates plus a portal candidate when available.
- Per-root time slicing raised for Expert/Master/FUGRA — TRANSCEND while still yielding between roots.
- Search diagnostics stored in `botStrategy.search`: completed depth, nodes, transposition hits, quiescence nodes, PVS re-searches, LMR reductions, aspiration retries, elapsed ms, NPS and top candidates.

### 3. Developer analysis hook

`window.__jhessAIDebug()` returns the last real engine state:

- Strategic plan and current objectives.
- Search depth, completed depth, nodes, TT hits, PVS/LMR/aspiration counters, elapsed time, NPS.
- Top candidate moves with adjusted, raw and bias scores.
- Progress tracker and sacrifice report.

`window.__jhessAIDebugShow()` shows that JSON in a small overlay. It is developer-only and is not shown in normal play.

### 4. Verification and documentation files

- `AI_EVALUATION_WEIGHTS.json`: active weights and difficulty parameters.
- `AI_TRAINING.json`: executed headless self-play validation subset.
- `AI_BENCHMARKS.json`: controlled baseline vs upgraded tournament.
- `AI_TEST_RESULTS.txt`: regression test results.
- `_ai_harness.js`, `_ai_tests.js`, `_ai_run.js`: the headless extraction and test runners.

## Subsystem map

| Requirement | Status | Where / note |
|---|---|---|
| Legal move generator | Implemented | `botRealMoves`, `botSpiritMoves`, `botGenerateActions`, `botUniqueActions` |
| Dual-realm evaluator | Implemented | `botEval`, `botPlanMetrics`, linked move generation |
| Tactical threat detector | Partial | Root tactical floor + opponent reply scan + sacrifice proofs; no separate pattern library |
| Strategic planning engine | Implemented | `botPlan*`, `botStrategy*`, anti-stagnation |
| Portal control analyzer | Implemented | `botPortal*` plans, portal pair and corridor scoring |
| Spirit protection analyzer | Implemented | Halo / spiritless scoring, spirit capture priority, horn rules |
| Resurrection planner | Implemented | Solid spirit generation, portal proximity and `botSacResurrectionOptions` |
| Opponent modeling | Partial | Opponent best-response screening and plan history; no learned player-profile model |
| Victory path evaluator | Implemented | Royal elimination, portal pair, countdown, imprisonment and repetition handling |
| Opening knowledge system | Partial | Strategy/planning heuristics and randomized Easy play; no compiled opening book |
| Endgame solver | Partial | Bounded sacrifice and portal proof search; not a general tablebase |
| Search optimization engine | Implemented | Iterative deepening, alpha-beta, PVS, TT, aspiration, killers, history, LMR, quiescence leaf, time budgets |
| Self-play training system | Partial | Headless self-play harness exists; only a small validation run was executed |

## Verified results in this run

- Regression tests: **23 / 23 passed** (`AI_TEST_RESULTS.txt`).
- Headless self-play validation: **8 games**, difficulty Easy, random openings, 80-ply cap: **0 illegal moves**, 8 reached the ply cap.
- Controlled baseline vs upgraded tournament: **6 games**, difficulty Normal, equal 150 ms budget, colors alternated, 60-ply cap: **0 illegal moves**, all 6 reached the ply cap. Win rate is not measurable from this small capped sample.
- Opening position at difficulty Expert (700 ms budget): baseline search reached depth 4 but aborted (`complete=false`, 304 nodes); upgraded search completed depth 4 (`complete=true`, 810 nodes) and chose the same move.
- Immediate portal victory position: baseline and upgraded both found the winning move.

## Known limitations and honest notes

- This run did **not** execute the requested 1,000 / 10,000 / 100,000 self-play training stages. Only the validation subset recorded in `AI_TRAINING.json` was run.
- The tournament in `AI_BENCHMARKS.json` is a small local sample. It is not a 90% win-rate proof.
- The engine still runs on the main browser thread and yields between search chunks. It does not yet use a Web Worker.
- Transposition hashing uses string signatures, not incremental Zobrist hashing.
- Principal variation move lines are not stored; debug output provides top root candidates and real search counters instead.
- No external AI API is used. The engine runs locally without network AI services.
- Existing visuals, audio, controls, multiplayer, ranked logic and official rules were not changed by this engine patch.

## V2 — TRANSCENDENT INTELLIGENCE ENGINE (2026-12-28)

Rules build: `20261226-075553`. V2 is a separate offline training/benchmark system plus a guarded production hook. The previous V1 champion remains intact.

### Production changes
- Added difficulty `7: FUGRA — TRANSCENDENT` (`depth: 7`, `timeMs: 4500`; `LOW_POWER`: depth 5 / 1200 ms), with planner, sacrifice, portal-budget and strategy-limit entries and wider root selection.
- Production blend guard (`BOT_NEURAL_PRODUCTION_BLEND = 0.35`): the validated neural weight of 1 is scaled down in production. Browser Auto Play checks showed that the full neural weight made difficulty 7 skip legal Ghost Realm spirit captures (2 of 25 turns, against 13 of 43 at difficulty 6 and 16 of 48 at difficulty 5). With the 0.35 guard it took 6 of 23. The handcrafted rule-aware score stays dominant.
- Added the new Versus Bot and Auto Play buttons in `index.html`; cache-bust is `jhess-app.js?v=20261228-ai2`.
- Embedded a compact `42 -> 16 ReLU -> 8 ReLU -> 1 tanh` neural evaluator (`BOT_NEURAL_MODEL`, 42 JHESS features) with `BOT_NEURAL_WEIGHT = 1`, `BOT_NEURAL_SCALE = 14`.
- The neural blend is gated to `difficulty >= 7`. Difficulties 1–6 keep the exact V1 handcrafted evaluation as the fallback champion.
- Immediate legal wins, forced portal wins, total-imprisonment checks, proof verification and all existing tactical safety checks still run before neural-evaluated quiet play.

### Offline files
- `_ai_neural.js` — feature extractor, network, Adam trainer; 42 features cover material by life stage, halos, spirits, royal/portal distances, portal counts, protection/countdown, pairs, side to move, center and advancement.
- `_ai_train_v2.js` — 8-personality evolutionary self-play, mutation, legal fast self-play dataset generation, train/validation split by whole games, measured neural vs actual handcrafted validation comparison, champion/checkpoint export, discovered opening report.
- `AI_MODEL.json`, `AI_CHECKPOINTS/champion_v2.json` — trained neural parameters and training metadata.
- `AI_V2_KNOWLEDGE.json` — versioned training/evaluation/evolution/benchmark knowledge tied to rules build `20261226-075553`.
- `AI_Discovered_Strategies.txt` — validated discovery export; no opening met the minimum threshold (sample >= 20 and win rate >= 62%) in the 80-match bootstrap, so no strategy is claimed yet.
- `_ai_mcts.js`, `AI_MCTS_BENCHMARK.json` — offline PUCT MCTS using the shipped legal move/apply engine and neural prior/value; found the immediate portal win and produced a legal opening in the local benchmark. It was not promoted to production because two positions do not prove it is stronger.
- `_ai_v2_bench.js`, `AI_V2_ACCEPTANCE.json` — feasible local acceptance checks and explicit limitations.
- `_ai_v2_tests.js`, `AI_V2_TEST_RESULTS.txt` — V2 production checks (13/13 passed).
- `AI_TEST_RESULTS.txt` — existing regression tests (23/23 passed).

### Verified training / benchmark facts (honest scope)
- 8 personalities competed in 34 legal fast-policy matches; top four were Spirit Hunter, Positional Controller, Tactical Destroyer, Defensive Architect (2, 2, 1, 1 wins from 7 games each). Two mutated children were evaluated and did not beat the parents in that tiny sample.
- Dataset: 80 fast policy matches, 24 completed, 56 capped, 3,000 recorded positions. Holdout: 5 whole games (660 validation positions), train 2,340.
- Validation: handcrafted MSE `0.59591` / sign accuracy `0.7864`; neural MSE `0.454362` / sign accuracy `0.8455`. Selected blend weight `1` (neural alone) on that validation sample. This is a small sample, not a full-strength Elo proof.
- Local 4-game equal-budget mini-match (both modes depth 3 / 120 ms, 36-ply cap): 0 illegal moves, 0 game-state corruptions, all 4 capped. No Elo improvement is claimed.
- Movement targets 1,000 / 10,000 / 100,000 / 1,000,000 / 10,000,000 matches were **not** run; only the feasible bootstrap above was executed.
- Exact endgame tablebases were not built: the full JHESS state space (two realms, linked spirits, resurrection, clocks and repetition history) was not computationally manageable in this local run. No endgame position is claimed as mathematically solved.
- Production uses alpha-beta/PVS with deterministic tactical verification and proof helpers; PUCT MCTS and proof-number-style portal/sacrifice verification exist in benchmark/production paths where already present. No unverified architecture was forced into ranked play.

## V2 neural model refresh (2026-12-28)

- Embedded evaluator enlarged from `42 -> 16 -> 8 -> 1` (913 weights) to `42 -> 32 -> 16 -> 1` (1,921 weights). Same 42 JHESS features, same ReLU/tanh layout, same difficulty-7-only gate and handcrafted fallback.
- Offline run `node _ai_train_v2.js 1000 1`: 1,000 fast legal self-play games, 349 completed, 43,028 positions from completed games. Holdout: 70 whole games (8,701 validation positions, 34,327 train positions).
- Validation on that holdout: handcrafted MSE `0.559568` / sign accuracy `0.7931`; neural MSE `0.480315` / sign accuracy `0.8260`. Selected blend weight `1` (neural alone). Promoted only because validation improved over the handcrafted baseline.
- Model weights embedded with `_embed_neural_model.py`; `jhess-bot-worker.js` rebuilt with `_build_bot_worker.py`.
- Cache-bust bumped to `jhess-app.js?v=20261228-ai2d`; worker URL is `jhess-bot-worker.js?v=20261228-ai2d`.
- Tests after the change: `_ai_tests.js` 23/23, `_ai_v2_tests.js` 13/13, `_ai_worker_test.js` 16/16. No Elo gain is claimed.

