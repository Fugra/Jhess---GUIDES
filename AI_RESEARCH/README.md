# JHESS AI Research Files

Notes and data from the JHESS bot engine work. Rules build: `20261226-075553`.

The JHESS bot runs locally in the browser. It uses no external AI API. The engine is written for JHESS specifically: two realms, linked spirits, halos, stationary captures, solid spirits, portals, horns, the royal curse and the 12-move deadline are part of its move generator and evaluation.

## Files

| File | What it records |
| --- | --- |
| [AI_ENGINE.md](AI_ENGINE.md) | Engine description: search, evaluation, planning, difficulty tiers, changes and known limits. |
| [JHESS_AI_INSTRUCTOR.md](JHESS_AI_INSTRUCTOR.md) | Model-agnostic instructor package for teaching an AI system to understand and coach JHESS. |
| [AI_V2_KNOWLEDGE.json](AI_V2_KNOWLEDGE.json) | Versioned training, validation and evolution facts. |
| [AI_EVALUATION_WEIGHTS.json](AI_EVALUATION_WEIGHTS.json) | Handcrafted evaluation weights and difficulty parameters. |
| [AI_MODEL.json](AI_MODEL.json) | Neural evaluator weights and feature names. |
| [checkpoints/champion_v2.json](checkpoints/champion_v2.json) | Saved champion checkpoint. |
| [AI_TRAINING.json](AI_TRAINING.json) | Executed headless self-play validation subset. |
| [AI_BENCHMARKS.json](AI_BENCHMARKS.json) | Small controlled baseline vs upgraded tournament. |
| [AI_V2_ACCEPTANCE.json](AI_V2_ACCEPTANCE.json) | Feasible local acceptance checks and explicit limits. |
| [AI_MCTS_BENCHMARK.json](AI_MCTS_BENCHMARK.json) | Offline PUCT MCTS benchmark on two positions. |
| [AI_TEST_RESULTS.txt](AI_TEST_RESULTS.txt) | Regression test results (23/23). |
| [AI_V2_TEST_RESULTS.txt](AI_V2_TEST_RESULTS.txt) | V2 production checks (13/13). |
| [AI_Discovered_Strategies.txt](AI_Discovered_Strategies.txt) | Discovery export. No strategy met the minimum threshold, so none is claimed. |

## Honest limits

- The large training targets (1,000 / 10,000 / 100,000 / 1,000,000 / 10,000,000 matches) were **not** run. Only the small validation subsets recorded in the JSON files exist.
- Neural training used fast legal policy self-play, not strong-engine games. Validation MSE improved on a small holdout of fast-policy labels. That is not an Elo proof.
- Exact endgame tablebases were not built.
- The tiny tournaments in these files are local smoke samples. Draws and capped games are not counted as wins for either side.
- No Elo gain is claimed.
- Difficulty 1–6 use the rule-aware handcrafted evaluator (with the stronger search from the overhaul). Difficulty 7 adds a compact neural value blend. The production blend is capped (`BOT_NEURAL_PRODUCTION_BLEND = 0.35`) so the neural term cannot hide immediate Ghost Realm spirit attacks.
