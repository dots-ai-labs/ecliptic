# ECLIPTIC

ECLIPTIC is a trading terminal, not a single-token bot.

Every token is a universe. Open one and the terminal reads that market and produces signals for it. First the majors: ETH, BTC, SOL. Then any token.

No single model decides. A council of five AI seats reads the market, each from a different angle: momentum, liquidity, risk, activity, and a contrarian that argues the other side. Every seat votes and writes its reason, on the record.

If the five do not all agree, nothing happens. No trade. That is the rule.

And the council does not have the last word. A human sits as the sixth filter, with the final decision: approve, veto, or send it back. Real capital only moves on a signed decision.

Right now ECLIPTIC is in its build phase. The council is training on $DOTs, in public, session by session, while the terminal is assembled around it. This is a training phase: the desk reads live markets and records every decision, and no real capital is in play.

Three sessions held so far. Day 1: four seats voted to stay out, one voted to buy. Day 2: three stayed out, two voted to buy. Day 3: the terminal filter ran live for the first time, opened its first filtered universe (OFFORBIT, Robinhood Chain), and the council sat on it: three stayed out, two voted to buy. No agreement on any day, so no trade on any day. All three sessions are logged in full, disagreements included.

Built in public in three days. Nothing here is financial advice.

## How the council works

- Five seats, each assigned its own signals: momentum, liquidity, risk, activity, and a contrarian seat whose job is to argue against the room.
- Every seat votes in writing, with its reason and its confidence, on the same live market data.
- One hard rule governs the desk: **no trade unless every seat agrees.** A single dissent keeps the desk flat, and the dissent is published, not buried.
- Every approved setup passes a risk layer before any size is set: Monte Carlo simulation first, capped Kelly sizing second. No consensus means the sizing engine is not invoked and the size is zero.
- A unanimous proposal goes to the human filter before anything executes. The human approves, vetoes, or sends it back. Real capital moves only on a signed decision.
- Every session is logged the same day in [`logs/`](logs/): the data, the votes, the decision, the result.

The full rulebook is in [DESK-RULES.md](DESK-RULES.md). It changes only between sessions, and every change is logged as a rule change.

## Training phase

ECLIPTIC is in a **declared training phase**. The desk reads live markets and records every decision: positions, fills and PnL in the record are training entries, kept to the same standard in every log and every post. No real capital is in play, and no result in this repository is a result with real funds.

Nothing here is financial advice. Nothing here is a promise of performance. The record includes losses and disagreements with the same weight as wins, because a record that only shows wins is marketing, not evidence.

## The build

- **Day 1: the council sits.** First real session on live market data, every vote on record.
- **Day 2: risk layer and the Universe.** Monte Carlo, Kelly sizing, training execution, council visible live.
- **Day 3: the filter runs live.** The terminal's own filter evaluates Robinhood Chain tokens against published criteria, each pass and rejection recorded with its reason. The first filtered universe opens, and the council holds its first session on a universe the filter delivered.
- After the build: the terminal opens universe by universe. Majors first (ETH, BTC, SOL), then any token. Signals per universe, council vote per signal, human filter on every decision.

## The record so far

| Day | Date | Decision | Trades | PnL |
|-----|------|----------|--------|-----------|
| 1 | 2026-12-25 | No consensus. Desk stays flat. | 0 | $0.00 |
| 2 | 2026-12-26 | No consensus. Desk stays flat. | 0 | $0.00 |
| 3 | 2026-12-27 | Filter live: first filtered universe (OFFORBIT). No consensus. Desk stays flat. | 0 | $0.00 |

Session logs: [`logs/2026-12-25-day-1.md`](logs/2026-12-25-day-1.md) · [`logs/2026-12-26-day-2.md`](logs/2026-12-26-day-2.md) · [`logs/2026-12-27-day-3.md`](logs/2026-12-27-day-3.md) · [`logs/filter-2026-12-27.json`](logs/filter-2026-12-27.json)
