# Critical Path & PERT Probability Analysis

Companion files: [activity-list.csv](activity-list.csv) · [estimates.csv](estimates.csv) · [estimates.xlsx](estimates.xlsx) · [cpm-table.csv](cpm-table.csv) · [network.md](network.md)

## Summary

- **Project duration (with 5 d visible reserve on `A22`):** **68 working days** (Day 0 = Mon 28 Sep 2026 → Day 68 = Wed 30 Dec 2026, Week 14)
- **Work-only duration (without 5 d reserve):** **63 working days** (`≤ 65 d`, so no schedule compression is required before Task 4)
- **Pilot window (`A22`, 3 d):** Days **65–68** (Mon 28 Dec – Wed 30 Dec 2026, cleanly inside Week 14)
- **Critical path (`TF = 0`):**
  `A01 → A02 → A03 → A04 → A08 → A09 → A10 → A12 → A15 → A18 → A19 → A21 → A22`
- **Critical path edge note:** `A12 → A15` has a **2-day lead (`FS-2`)**, so the work-only duration sums to `65 − 2 = 63 d` (and `68 d` with the `FS+5` reserve on `A22`).

## Critical Path Breakdown

| ID | Activity | `duration_days` | `E` (unrounded PERT mean) | `sigma` | `var` |
|---|---|---:|---:|---:|---:|
| A01 | Write and sign the project charter | 4 d | 4.00 d | 0.33 d | 0.11 |
| A02 | Build the WBS and the schedule baseline | 5 d | 5.33 d | 0.67 d | 0.44 |
| A03 | Set up repository CI and Docker Compose | 3 d | 3.17 d | 0.50 d | 0.25 |
| A04 | Design the schema and Flyway migrations | 6 d | 6.33 d | 1.00 d | 1.00 |
| A08 | Design the session state machine | 3 d | 3.17 d | 0.50 d | 0.25 |
| A09 | Implement SessionRegistry and join by code | 5 d | 5.33 d | 0.67 d | 0.44 |
| A10 | Implement question open/close and timer | 7 d | 6.50 d | 1.17 d | 1.36 |
| A12 | Implement scoring and leaderboard | 6 d | 6.17 d | 0.83 d | 0.69 |
| A15 | Implement results view and CSV export | 5 d | 5.17 d | 0.83 d | 0.69 |
| A18 | Write integration tests for API scoring and export | 6 d | 6.33 d | 1.00 d | 1.00 |
| A19 | Load test with 100 simulated students and fix defects | 9 d | 8.50 d | 1.50 d | 2.25 |
| A21 | Deploy the app on the VPS | 3 d | 3.33 d | 0.67 d | 0.44 |
| A22 | Run the pilot with 50 students | 3 d | 3.17 d | 0.50 d | 0.25 |
| **Lead** | `A12 → A15` (`FS-2`) | −2 d | −2.00 d | 0.00 | 0.00 |
| **Reserve** | `A21 → A22` (`FS+5`) | +5 d | *(excluded from Z work mean)* | 0.00 | 0.00 |
| **Total (with reserve)** | | **68 d** | **64.50 d** *(work only)* | **3.03 d** | **9.19** |

*(Exact unrounded sums: `ΣE = 66.50 d`, `E_work = 66.50 − 2 = 64.50 d`, `Σvar = 9.1944`, `σ_path = √9.1944 = 3.0322 d`. Note: summing the 2-decimal displayed variances `0.11 + 0.44 + 0.25 + 1.00 + 0.25 + 0.44 + 1.36 + 0.69 + 0.69 + 1.00 + 2.25 + 0.44 + 0.25` gives `9.17`, which rounds to the same `σ_path = 3.03 d`.)*

## All Paths from Start (`A01`) to End (`A22`)

There are **17** simple paths from `A01` to `A22`. Lengths below are computed using the rounded `duration_days` from Task 2 and respecting all `SS`, `FF`, lag, and lead relationships.

| Path (Start … End) | Length (incl. 5 d reserve) | Work only (excl. 5 d reserve) | Note |
|---|---:|---:|---|
| `A01-A02-A03-A04-A08-A09-A10-A12-A15-A18-A19-A21-A22` | 68 d | 63 d | Critical |
| `A01-A02-A03-A04-A08-A09-A10-A11-A13-A19-A21-A22` | 67 d | 62 d | Near-critical (−1 d) |
| `A01-A02-A03-A04-A08-A09-A10-A11-A14-A19-A21-A22` | 65 d | 60 d | Near-critical (−3 d) |
| `A01-A02-A03-A04-A08-A09-A10-A12-A15-A18-A19-A17-A22` | 65 d | 60 d | Near-critical (−3 d) |
| `A01-A02-A03-A04-A08-A09-A10-A11-A13-A19-A17-A22` | 64 d | 59 d |  |
| `A01-A02-A03-A04-A08-A09-A10-A11-A14-A19-A17-A22` | 62 d | 57 d |  |
| `A01-A02-A03-A04-A06-A07-A13-A19-A21-A22` | 59 d | 54 d |  |
| `A01-A02-A03-A04-A05-A13-A19-A21-A22` | 58 d | 53 d |  |
| `A01-A02-A03-A04-A05-A14-A19-A21-A22` | 56 d | 51 d |  |
| `A01-A02-A03-A04-A06-A07-A13-A19-A17-A22` | 56 d | 51 d |  |
| `A01-A02-A03-A04-A05-A13-A19-A17-A22` | 55 d | 50 d |  |
| `A01-A02-A03-A04-A05-A14-A19-A17-A22` | 53 d | 48 d |  |
| `A01-A02-A03-A04-A06-A18-A19-A21-A22` | 51 d | 46 d |  |
| `A01-A02-A03-A04-A06-A18-A19-A17-A22` | 48 d | 43 d |  |
| `A01-A02-A03-A04-A05-A20-A21-A22` | 45 d | 40 d |  |
| `A01-A02-A03-A04-A06-A20-A21-A22` | 41 d | 36 d |  |
| `A01-A02-A03-A16-A21-A22` | 27 d | 22 d |  |

### Near-Critical Paths (within 3 days of the critical path)

1. **`A01-A02-A03-A04-A08-A09-A10-A11-A13-A19-A21-A22` — 67 d (62 d work, 1 d float)**
   Runs in parallel with `A12 → A15 → A18` and merges at `A19`. Only **1 day** behind the critical path — if `A11` (STOMP client, #3 variance) or `A13` (Host console) slips by even 2 days, this path becomes critical.
2. **`A01-A02-A03-A04-A08-A09-A10-A11-A14-A19-A21-A22` — 65 d (60 d work, 3 d float)**
   Student play UI path merging at `A19`.
3. **`A01-A02-A03-A04-A08-A09-A10-A12-A15-A18-A19-A17-A22` — 65 d (60 d work, 3 d float)**
   Pilot user guide path via `A19 -- FF+0 --> A17`, which joins `A22` with 3 days of float relative to `A21`.

## PERT Probability Calculations

The 5-day schedule reserve (`A22 FS+5`) is a **buffer**, not work, so the expected work-only path mean `E_path` excludes it.

### 1. Probability of Finishing All Work (Including Pilot) by Day 70

- Unrounded PERT mean (with `FS-2` lead, no reserve):
  `E_path = 4.00 + 5.33 + 3.17 + 6.33 + 3.17 + 5.33 + 6.50 + 6.17 + 5.17 + 6.33 + 8.50 + 3.33 + 3.17 − 2.00 = 64.50 d`
- Variance sum on the critical path (unrounded):
  `Σvar = 0.11 + 0.44 + 0.25 + 1.00 + 0.25 + 0.44 + 1.36 + 0.69 + 0.69 + 1.00 + 2.25 + 0.44 + 0.25` → unrounded **`9.1944` (`9.19`)** *(2-decimal rounded sum: `9.17`)*
- Standard deviation:
  `σ_path = √9.1944 = 3.03 d`
- Z-score for deadline Day 70 (Fri 1 Jan 2027, end of Week 14):
  `Z = (70 − 64.50) / 3.03 = 1.81`
- From the standard normal Z table (slide 12: `Z = 1.80 → 96%`, `Z = 1.82 → 97%`):
  **`P(all work incl. pilot ≤ day 70) ≈ 96.5%` (≈ 97%)**

### 2. Probability of Finishing Pre-Pilot Work by Day 65

Day 65 (Mon 28 Dec 2026) is the latest day the pilot (`A22`) can start to finish within Week 14 (assuming the pilot takes `3 d`, completing Day 68).

- Pre-pilot PERT mean (excluding `A22`, `E(A22) = 3.17 d`):
  `E_pre_pilot = 64.50 − 3.17 = 61.33 d`
- Using the critical-path `σ_path = 3.03 d` (slide 12 convention):
  `Z = (65 − 61.33) / 3.03 = 1.21`
  **`P(pre-pilot work ≤ day 65) ≈ 88.7%` (≈ 89%)**
- *(Cross-check excluding `A22`'s variance `0.25` from `σ`: `σ_pre = √8.9444 = 2.99 d`, `Z = (65 − 61.33) / 2.99 = 1.23 → 89.0%` — virtually identical.)*

### 3. Merge-Bias Risk Check (Near-Critical 67 d Path)

Because the `A11 → A13` branch (`67 d` with reserve, `62 d` work) is only 1 day shorter than the critical path, check its independent probability (adjusting for `A10 SS+4` replacing `A10`'s full duration):
- `E_work (near-critical) = 63.83 d`, `σ_near = 2.93 d`
- Day 70: `Z = (70 − 63.83) / 2.93 = 2.10 → 98.2%`
- Day 65 (pre-pilot): `Z = (65 − 60.67) / 2.93 = 1.48 → 93.0%`

**Takeaway:** Both the critical path and the near-critical `A11 → A13` path carry real risk around `A19` (load test, `var = 2.25`), `A11` (WebSocket client, `var = 1.78`), and `A10` (timer, `var = 1.36`). Because both paths converge at `A19`, the true joint probability of finishing on time is slightly lower than either path alone (classic *merge bias*). Close tracking of `A10`, `A11`, `A12`, `A13`, and `A15` is essential in Weeks 6–10.

## Milestone Alignment Check

| Milestone | Target Week | Day Limit | Latest Predecessor EF | Status |
|---|---:|---:|---:|---|
| `M1` Plan approved (`A02`) | Week 2 | Day 10 | Day 9 | On time (1 d margin) |
| `M2` MVP session runs end to end (`A10,A11,A13,A14`) | Week 10 | Day 50 | Day 47 | On time (3 d margin) |
| `M3` Ready for pilot (`A19,A20,A21`) | Week 13 | Day 65 | Day 60 | On time (5 d reserve before pilot) |
| `M4` Pilot done (`A22`) | Week 14 | Day 70 | Day 68 | On time (2 d margin) |

## Check: Does the Schedule Exceed 65 Working Days (Work Only)?

- **Work-only duration = 63 d (`≤ 65 d`)** — no compression is needed to start the pilot on Day 65.
- **Note for Task 4 (ProjectLibre):** In `lab05/activity-list.csv`, `A21` completes on Day 60 and `A22` follows after the `FS+5` reserve (Days 65–68). Cambodia's public holiday (e.g., King's Coronation Day on Thu 29 Oct, noted in Lab-03) and any team exam days added to ProjectLibre's calendar will push dates forward by 1–3 working days, which will be reconciled and documented in Task 4's `levelling-notes.md`.
- **No estimates were altered** to force a fit.
