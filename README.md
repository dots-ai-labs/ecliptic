# ECLIPTIC

An autonomous trading desk, built and run in public by DOTs Research.

Most AI projects talk about what their stack can do. We're going to prove it the only way that counts: by using it.

One project. Built entirely with our models and our API. Documented in public, day by day, from day one. No selective demos, no polished highlight reels after the fact. The work itself becomes the evidence.

We've already shipped the catalog, the gate, the fee loop, and the gateway. Now those pieces stop being infrastructure and start being tools. Same token. Different standard.

The goal is simple and unforgiving: show the world, in the open, what this tech is actually capable of when we hold ourselves to the same constraints we give everyone else.

## What ECLIPTIC is

ECLIPTIC is a council, not a single model with a chart.

- Five seats, one per model family, each assigned its own signals: order flow, volatility, liquidity, participation, and a contrarian seat whose job is to argue against the room.
- Every seat votes in writing, with its reason and its confidence, on the same live market data.
- One hard rule governs the desk: **no trade unless every seat agrees.** A single dissent keeps the desk flat, and the dissent is published, not buried.
- From Day 2, every approved setup passes a risk layer before any size is set: Monte Carlo simulation first, capped Kelly sizing second.
- Every session is logged the same day in [`logs/`](logs/): the data, the votes, the decision, the result.

The full rulebook is in [DESK-RULES.md](DESK-RULES.md). It changes only between sessions, and every change is logged as a rule change.

## Paper phase

ECLIPTIC is in a **declared paper phase**. The desk trades on paper: positions, fills and PnL in the record are simulated and are labelled as paper in every log and every post. No real capital is in play, and no result in this repository is a result with real funds.

Nothing here is financial advice. Nothing here is a promise of performance. The record includes losses and disagreements with the same weight as wins, because a record that only shows wins is marketing, not evidence.

## The build

- **Day 1: the council sits.** First real session on live market data, every vote on record.
- **Day 2: risk layer and the Universe.** Monte Carlo, Kelly sizing, paper execution, council visible live.
- **Day 3: the full loop runs on its own.** Public record page: sessions, consensus, trades, results.

## The record so far

| Day | Date | Decision | Trades | Paper PnL |
|-----|------|----------|--------|-----------|
| 1 | 2026-12-25 | No consensus. Desk stays flat. | 0 | $0.00 |

Session logs: [`logs/2026-12-25-day-1.md`](logs/2026-12-25-day-1.md)
