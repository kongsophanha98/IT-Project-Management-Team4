# Cost Baseline, Reserves & S-Curve · Realtime Quiz

Companion files: [estimate.csv](estimate.csv) · [estimate.xlsx](estimate.xlsx) *(sheets: `cost-baseline`, `reserves`)* · [cost-baseline.csv](cost-baseline.csv) · [s-curve.png](s-curve.png)

## 1. Contingency Reserve (EMV Analysis)

Five known risks are quantified with Expected Monetary Value (`EMV = P × Impact`) on the `reserves` sheet of [estimate.xlsx](estimate.xlsx) using live formulas.

| ID | Risk | Probability | Impact (USD) | Basis | EMV (USD) |
|---|---|---:|---:|---|---:|
| R1 | Spring Boot 4 and Security 7 are newer than most tutorials: time lost to outdated examples | 50% | 200 | `40 student h × 5` | **100** |
| R2 | WebSocket blocked by the campus proxy; SockJS fallback needs extra work and documentation | 30% | 100 | `20 student h × 5` | **30** |
| R3 | Load test with 100 simulated students fails; rework of the session registry | 40% | 150 | `30 student h × 5` | **60** |
| R4 | VPS must be resized to 8 GB for the pilot | 40% | 50 | `2 months × 25` | **20** |
| R5 | A student leaves the team; the lecturer covers critical work | 20% | 200 | `10 lecturer h × 20` | **40** |
| | **Contingency reserve (`=SUM(E2:E6)`)** | | | | **250** |

## 2. Budget Summary & Reserve Ownership

| Layer | Formula | Amount (USD) | Owner | Release Mechanism |
|---|---|---:|---|---|
| **Cost estimate** | Task 2 bottom-up total (`=rollup!D13`) | **3,600** | Team / PM | Baseline work packages (no hidden padding inside estimates) |
| **Contingency reserve** | Sum of 5 risk EMVs (`=SUM(E2:E6)`) | **250** | **PM** | Released through the change log for known risks (`R1–R5`) |
| **Cost baseline** | `Cost estimate + Contingency` (`=E8+E7`) | **3,850** | **PM** *(controlled by CCB)* | Measured baseline for Earned Value (PV/EV/AC) in Task 4 |
| **Management reserve (10%)** | `ROUND(Cost baseline × 0.10, 0)` (`=ROUND(E9*0.1,0)`) | **385** | **Sponsor** (Head of IT) | Released only on formal sponsor approval for *unknown-unknowns* |
| **Project budget** | `Cost baseline + Management reserve` (`=E9+E10`) | **4,235** | **Sponsor** | Maximum authorised funding for the 14-week project |

> **No double counting:** All activity estimates on `estimate.csv` contain zero risk padding; `R1–R5` are funded exclusively through the `250 USD` contingency reserve above.

## 3. Funding Tranches & Cash-Flow Verification

### Why the Initial Illustrative Split Was Adjusted
An initial split of `1,500 USD` at kick-off (W0), `+1,500 USD` after the MVP demo (end of W7), and `+1,235 USD` after the load test would leave a **funding shortfall** before the MVP demo:
- Cumulative PV hits **`1,850 USD` in W6** and **`2,180 USD` in W7** (`> 1,500 USD`).

### Chosen Milestone-Tied Funding Tranches

Raising Tranche 1 to cover the entire build through the MVP demo keeps every week funded with zero mid-sprint cash gaps:

| Tranche | Release Trigger (Milestone) | Timing | Amount (USD) | Cumulative Released (USD) |
|---|---|---|---:|---:|
| **T1** | Charter & baseline approved (`M1` / Kick-off) | End of W0 (start of W1) | 2,200 | **2,200** |
| **T2** | MVP session demo (`M2` / WBS 5–6 complete) | End of W7 (before W8) | 1,100 | **3,300** |
| **T3** | Load test & hardening passed (`M3` / WBS 9 complete) | End of W12 (before W13) | 935 | **4,235** |
| **Total** | | | **4,235** | **4,235** |

### Weekly Cumulative PV vs. Released Funding

Every `Check` cell in [cost-baseline.csv](cost-baseline.csv) equals `0`, and `Weekly PV` sums to `3,600 USD`.

| Week | Weekly PV (USD) | Cumulative PV (USD) | Released Funding (USD) | Headroom (USD) | Status |
|---:|---:|---:|---|---:|---|
| W1 | 210 | 210 | 2,200 (T1 (kick-off)) | +1,990 | OK |
| W2 | 290 | 500 | 2,200 (T1 (kick-off)) | +1,700 | OK |
| W3 | 335 | 835 | 2,200 (T1 (kick-off)) | +1,365 | OK |
| W4 | 290 | 1,125 | 2,200 (T1 (kick-off)) | +1,075 | OK |
| W5 | 375 | 1,500 | 2,200 (T1 (kick-off)) | +700 | OK |
| W6 | 350 | 1,850 | 2,200 (T1 (kick-off)) | +350 | OK |
| W7 | 330 | 2,180 | 2,200 (T1 (kick-off)) | +20 | OK |
| W8 | 290 | 2,470 | 3,300 (T2 (MVP demo)) | +830 | OK |
| W9 | 175 | 2,645 | 3,300 (T2 (MVP demo)) | +655 | OK |
| W10 | 150 | 2,795 | 3,300 (T2 (MVP demo)) | +505 | OK |
| W11 | 210 | 3,005 | 3,300 (T2 (MVP demo)) | +295 | OK |
| W12 | 210 | 3,215 | 3,300 (T2 (MVP demo)) | +85 | OK |
| W13 | 215 | 3,430 | 4,235 (T3 (load test)) | +805 | OK |
| W14 | 170 | 3,600 | 4,235 (T3 (load test)) | +635 | OK |

*(All cash outflows — VPS `25 USD` in W1/W5/W9/W13, domain `15 USD` in W1, paid tools `45 USD` in W3 — are included in `Weekly PV` in their exact billing weeks.)*

## 4. Cost Baseline S-Curve

Bars show the **Cumulative PV** (`210 → 3,600 USD`), and the flat reference line shows the **Cost baseline** (`3,850 USD`) so the `250 USD` contingency gap remains visible above the curve.

```mermaid
xychart-beta
  title "Cost baseline S-curve (Cumulative PV vs. 3,850 USD Baseline)"
  x-axis ["W1", "W2", "W3", "W4", "W5", "W6", "W7", "W8", "W9", "W10", "W11", "W12", "W13", "W14"]
  y-axis "USD" 0 --> 4200
  bar [210, 500, 835, 1125, 1500, 1850, 2180, 2470, 2645, 2795, 3005, 3215, 3430, 3600]
  line [3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850]
```

Exported PNG chart: [s-curve.png](s-curve.png)
