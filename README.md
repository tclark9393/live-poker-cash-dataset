# Empirical Live Cash Poker Dataset (6 US States, 4,355 Verified Hands)

Open, anonymized aggregate statistics from **4,355 strictly reconciled televised live No-Limit Hold'em cash game hands** (31,694 visible player-hand observations across 149 public livestream sessions in Texas, Ohio, Kentucky, California, Florida, and New Jersey).

Published by [Live Poker Shark](https://livepokershark.com/) to document how real live `$1/$2`, `$1/$3`, `$2/$5`, and `$5/$5+` casino ring games actually play compared to 6-max online solver assumptions.

- **Full Interactive Report:** [livepokershark.com/data/live-poker-stats-2026](https://livepokershark.com/data/live-poker-stats-2026)
- **Accounting & Reconciliation Methodology:** [livepokershark.com/methodology](https://livepokershark.com/methodology)
- **Free Live Casino Cash Trainer (No Signup Required):** [livepokershark.com/play/?go=1](https://livepokershark.com/play/?go=1)

## Key Empirical Findings

- **Live tables go multiway far more often than online 6-max:** On unstraddled 9-max tables, roughly 65% of flops see 3+ players (about 3.1 players per flop).
- **Wide preflop calling and frequent limping:** Full-table VPIP runs far higher than solver baselines while preflop raising stays narrower, creating bloated multiway pots.
- **River raises are heavily weighted to value:** Verified live showdowns show river raises skew overwhelmingly toward two pair or better, with very few pure bluffs.
- **Straddles change table dynamics:** Live UTG and Mississippi straddles appear frequently across Texas and Florida cardrooms and drastically shrink effective stack-to-pot ratios.

## Coverage by State

| State | Verified Hands | VPIP | PFR | Multiway Flops (3+) |
| :--- | ---: | ---: | ---: | ---: |
| CA |  | n/a | n/a | n/a |
| FL |  | n/a | n/a | n/a |
| KY |  | n/a | n/a | n/a |
| NJ |  | n/a | n/a | n/a |
| OH |  | n/a | n/a | n/a |
| TX |  | n/a | n/a | n/a |

## Data Integrity (3-Gate Reconciliation)

Every hand counted in `data/population_summary_2026.json` passed strict deterministic verification before aggregation:

1. **52-Card Deck Uniqueness:** No duplicate cards across hole cards and board cards.
2. **Chip Conservation:** Pot sizes, stacks, blinds, straddles, and bets reconcile cleanly across streets.
3. **Action Completeness:** Every street has a valid legal action sequence from preflop to showdown or fold.

No individual player identities, screen names, or private records are included in this repository. All metrics are anonymized population aggregates.

## Files

- `data/population_summary_2026.json` - Full anonymized aggregate dataset split by state, stakes tier, table size, straddle regime, and street.

## License

MIT License. Free to cite, chart, and analyze with attribution to [Live Poker Shark](https://livepokershark.com/data/live-poker-stats-2026).
