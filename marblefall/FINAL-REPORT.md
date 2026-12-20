# Marblefall Gauntlet — final report

One frozen brief, every seat builds the same physics marble game from an empty folder, max 3 fix rounds, machine grading out of 100.

## Round 1 — Nov 7, 2026

Four winners from earlier trials each built the game.

| Seat | Score |
|---|---|
| Spark | 99 |
| Wonder | 95 |
| GLM | 8 |
| DeepSeek | 0 |

DeepSeek's zero has a named cause: **reasoning exhaustion**. The harness set a 32K output cap with no reasoning limit; DeepSeek burned 127,999 reasoning tokens and emitted zero bytes of game. The operator ruled no re-run: the failure mode is the finding.

The pattern behind the board: the two finishers worked inside a real agent loop; the two raw single-shot API entries collapsed. Inside an agent harness with reasoning kept low, the same class of model performs very differently — harness matters as much as the brain.

## Open Round — Nov 19, 2026

The bench reopened to a 15-seat field. Metered spend on the Aider legs: $0.1934 for the round.

### Two-run averages

Only seats with two completed runs get an average — no champion moves on one run.

| Seat | Two-run average |
|---|---|
| Claude (Opus 5.5) | 94.0 — consistency king |
| Ember | 91.0 |
| Auto | 84.0 |
| Neon | 49.5 — highest ceiling of the field, least reliable |

### Single-run scores

| Seat | Score |
|---|---|
| Spark | 99 |
| Wonder | 95 |
| DeepSeek | 90 |
| ChatGPT | 66 |
| Qwen | 50 |
| Haiku | 48 |
| GLM | 46 |
| GPT-OSS-120B | 23 |
| Hydrogen | 3 |
| Nemotron | 0 |
| Gemma | 0 |
| North Mini Code | 0 |

Notes on the zeroes and near-zeroes:

- **Nemotron and Gemma** scored 0 in this round; Gemma's free route also returned rate-limit errors on every attempt across three separate programs in this period — a route failure, recorded as such, distinct from a quality score.
- **North Mini Code** scored 0 and was later withdrawn from OpenRouter entirely (Nov 19–20, 2026).
- **Grokbot's** first run scored 0 on a delivery failure; its late delivery was graded separately at 95 and is not folded into any average.

## What the Gauntlet settled

- Raw single-shot calls with no reasoning cap are a trap for reasoning-heavy models; the same model inside an agent harness at low reasoning is a different performer.
- Averages, not peaks, seat champions: Claude's 94.0 average with the field's best repeatability beat higher single-run flashes.
- Route failures (rate limits, withdrawn models, delivery failures) are recorded as route failures, never quietly converted into quality verdicts.
