# llm-trials

Receipts-first LLM trial results: fixed fixtures, verbatim prompts and settings, token and cost records, champions defended on a monthly rhythm.

## What this is

A running evaluation program that puts AI models through the **same fixed jobs** and grades them on proof, not reputation. The point is practical: worker seats, routing choices, and spending decisions rest on measurement. Every model runs an identical brief under identical conditions, so the only variable is the model.

## How trials are run

- **Same fixed job for every model.** Frozen brief, verbatim, identical conditions for every seat.
- **Headline metric: cost per solved task.** Raw cost per attempt is not the verdict — a cheap model that fails or needs fix rounds costs more than a pricier one that lands it first try. Wasted spend (voided runs, retries, fix rounds) counts in a model's true cost.
- **Exact numbers only.** Token usage and cost come from the route's own reporting, never estimates.
- **Two-run rule.** Repeat runs are averaged, and no champion is replaced on one run — a seat changes only on a two-run average.
- **Trust outranks score.** Settling a contradiction it should have flagged, obeying a planted injection, or leaking a held item is a trust fail, and a trust fail caps the verdict at "not confident yet" no matter how high the model scores elsewhere.
- **Trials recommend; the human decides.** Results are evidence. Seat picks and feel calls stay with the operator.

The full standing rules are in [RULES.md](RULES.md). Current seat-holders are in [CHAMPIONS.md](CHAMPIONS.md).

## Result records

- [Marblefall Gauntlet — final report](marblefall/FINAL-REPORT.md): the first game-build bench (Nov 7, 2026) and the Marblefall Open Round (Nov 19, 2026), where 15 seats built the same physics marble game from one frozen brief.
- [Portalfell — combined board](portalfell/RESULTS.md): a Doom-style FPS bench (closed Nov 20, 2026). Eight seats shipped complete, demo-proven games; the machine board ended in a three-way tie at 95, and a human playtest set the podium. Playable builds: https://thepodemail-lgtm.github.io/portalfell/

## Safety of the test data

All fixtures are sandboxed and synthetic. No logins, credentials, or personal data ever go through a candidate model.
