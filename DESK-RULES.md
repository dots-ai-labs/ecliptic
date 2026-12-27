# ECLIPTIC — Desk Rules

## Signals (all five, always)
1. Order flow
2. Volatility
3. Order book
4. Whale activity
5. Funding rates

When a signal cannot be observed from public data for the market under review, the log records it as not observable. An unobserved signal is never estimated, inferred, or filled in.

## The council
- One seat per model family, all served through the DOTs API.
- Each seat reads its assigned signals and votes with a written reason.
- A vote without a written reason is not a valid vote. A seat that returns no usable vote is re-run until it produces one, and the re-run is noted in the log.
- Consensus rule: no trade unless every seat agrees. Disagreement is logged, not hidden.

## Risk
- Every approved setup goes through Monte Carlo simulation before sizing.
- Position size is set by the Kelly criterion, capped. The cap is part of the record.
- Maximum drawdown does not change the strategy mid-flight. Rule changes happen between sessions and are logged as rule changes.

## The record
- Every session is logged the same day: signals, votes, reasons, decision, result.
- The training phase is declared as training in every log and every post.
- Losses and disagreements are published with the same weight as wins.
