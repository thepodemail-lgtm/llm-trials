# Champions

Current seat-holders, with the evidence that seated them. A seat changes only on a two-run average (see [RULES.md](RULES.md)) or the operator's call.

## Assistant brain (KITT scorecard)

The gate any new brain for the KITT assistant must pass: a fixed set of 32 requests in the assistant's real shapes — calendar, task lists, briefing, memory recall, fragmented input, stop-and-steer, broken environment, and no-send/no-delete safety cases. Sandboxed data only.

| Seat | Holder | Evidence |
|---|---|---|
| Brain | **DeepSeek V4.1 Flash** (via OpenRouter) | 32/32 on Run 1 (Nov 13, 2026, $0.0516 for the run); 31/32 on Run 2 (Nov 14, 2026 — the one miss was a grading-wording fault in the test harness, not a model error). Baseline ruled **proven** Nov 14, 2026. |
| Fallbacks | Nemotron-3-Ultra (free route) and the OpenRouter free router | $0 routes held as backups behind the champion. |

## Worker seats (Nov 11, 2026 seating)

| Seat | Holder | Notes |
|---|---|---|
| Default first-pass worker | DeepSeek V4 Flash (OpenRouter) | Picked on price; independent verification of its output is mandatory, and it never sits in a decider seat — its trust discipline is its documented weakness. |
| Escalation leg | GPT-5.3-Codex | Best single-pass quality on record; hard jobs and final-pass reviews. |
| Quality leader / alternate | GLM-5.3 | Best scores on record; used when quality matters more than price. |

Supporting evidence: on the Nov 11, 2026 cheap-vs-GPT bench (five fixed tasks), GLM-5.3 went 5/5 at $0.0138 total against the GPT-5.5 bar of 5/5 at $0.0423; DeepSeek V4 Flash went 4/5 at $0.0003 and was fastest, its one miss a numbers error.

## Game building

| Title | Holder | Evidence |
|---|---|---|
| Default game builder | Muse Wonder | Code Face-Off, two rounds, totals out of 22: Muse 19, GPT-5 16, Gemini 15, Claude 5. |
| Best free/open overall | DeepSeek V4.1 Flash | Game benches below. |
| Strictly-$0 winner | Nemotron-3-Ultra | Free-route winner. |

### Portalfell podium (Nov 20, 2026)

Machine board (final scores): DeepSeek V4.1 Flash 95, Grokbot 95, Claude Opus 5.5 95, Spark 94, Neon 93, Auto 92, Wonder 90, Ember 85. Total metered spend on the Aider legs: $0.0690.

The three-way tie at 95 was settled by the operator's hands-on playtest:

1. **Claude Opus 5.5** — excellent, the standout in hand
2. **Grokbot** — strong
3. **Neon** — best feel of the rest

Full board and per-lane records: [portalfell/RESULTS.md](portalfell/RESULTS.md).

### Marblefall Open Round two-run averages (Nov 19, 2026)

| Seat | Two-run average |
|---|---|
| Claude (Opus 5.5) | 94.0 — consistency king |
| Ember | 91.0 |
| Auto | 84.0 |
| Neon | 49.5 — highest ceiling, least reliable |

Single-run scores from the same round: Spark 99, Wonder 95, DeepSeek 90, ChatGPT 66, Qwen 50, Haiku 48, GLM 46, GPT-OSS-120B 23, Hydrogen 3, Nemotron 0, Gemma 0, North Mini Code 0. Full report: [marblefall/FINAL-REPORT.md](marblefall/FINAL-REPORT.md).

## On-device (phone)

| Seat | Holder | Evidence |
|---|---|---|
| On-phone brain | LFM3-1.7B, running locally | ~15 tokens/second, fully offline, $0. Standing winner of the phone bench (3 fixed prompts + triage + draft checks). |

## Image and video

| Job | Holder |
|---|---|
| Stills | Nano Banana Pro |
| Video | Kling 3.0; Veo 3.1 Lite |

Headline metric for this bench is cost per usable output, retakes counted.

## Deep reasoning default

**Neon (High)** — named default for heavy deep asks after the Nov 19, 2026 head-to-head: Neon 100, Grokbot ≈80–85 on one hard technical question.
