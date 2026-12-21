# Memo: moving the pilot to the open day

**To:** Head of the IT department · **From:** Project manager · **Date:** 12 Oct 2026

**Recommendation:** option 2. Compress the schedule, run a one-day pilot with 20 students at the open day (by Fri 18 Dec, day 60) and keep the full 50-student pilot in week 14. It costs about 420 USD and has about a **77 % chance** of being ready by day 60. **Please decide by Fri 16 Oct.**

**Request:** finish the pilot by day 60 instead of day 68, with the same software scope (8 working days earlier, keeping the 5-day reserve).

| Option | Extra cost | Probability | Main risks |
|--------|-----------:|------------:|------------|
| 1. Full 50-student pilot by day 60 (compressed) | 420 USD | about 46 % by day 60 | Likely to miss the open day; rework; extra evening load |
| 2. Compressed, 20 students on 1 day at day 60, full pilot week 14 | 420 USD | about 77 % by day 60 | Demo may show defects; a second session to organise |
| 3. Keep the week-14 pilot | 0 USD | about 95 % by day 68 | No pilot at the open day |

## Compression steps (option 1)

| Step | Technique | Item | Days saved | Extra h | Work + reserve | Critical path after |
|-----:|-----------|------|-----------:|--------:|---------------:|---------------------|
| 0 | Baseline | - | - | - | 63 + 5 = 68 | P1 (63; P2 61, P3 56) |
| 1 | Fast-track | A10-A11 FS to SS+3 | 4 | 0 | 59 + 5 = 64 | P1 (59; P2 57, P3 56) |
| 2 | Crash | A13 by 2 d | 2 | 20 | 57 + 5 = 62 | P1 and P2 (57; P3 56) |
| 3 | Crash | A11 by 1 d | 1 | 10 | 56 + 5 = 61 | P1, P2, P3 (56) |
| 4 | Crash | A09 by 1 d | 1 | 12 | 55 + 5 = 60 | P1, P2, P3 (55) |

- P1: A01-A02-A03-A04-A08-A09-A10(start)-A11-A13-A19-A21-A22
- P2: the same as P1 with A14 instead of A13
- P3: A01-A02-A03-A04-A08-A09-A10-A12-A16-A19-A21-A22

**Total:** 8 days saved, 42 extra hours, 420 USD at 10 USD per hour. A01 and A02 are already finished on 12 Oct, so they are not crashed.

## How reliable are these figures?

- **PERT** on the longest compressed path: E = 56.8 d, sigma = 2.5 d, Z = (60 - 56.8) / 2.5 = 1.28, about 90 %.
- **10 simulation runs** ([monte-carlo.csv](monte-carlo.csv)): 4 of 10 finish by day 60.
- **100,000 runs** of the same model, as a cross-check: 46 %. The option probabilities above come from runs of this size.

PERT is too optimistic here: it looks at one path, while three paths must all finish. The triangular distribution also gives long-tail activities a higher mean than PERT does. Ten runs alone are too few to rely on.

Costs and slopes are in [compression.csv](compression.csv). The figures assume that the people who help with crashing are free at that time.
