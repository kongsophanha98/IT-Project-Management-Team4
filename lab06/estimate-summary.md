# Bottom-Up Estimate Summary · Realtime Quiz

Companion files: [rates.csv](rates.csv) · [estimate.csv](estimate.csv) · [estimate.xlsx](estimate.xlsx) *(sheets: `rates`, `estimate`, `rollup`, `cost-baseline`, `reserves`)*

## 1. Roll-up by WBS Element

Computed on the `rollup` sheet of [estimate.xlsx](estimate.xlsx) with `SUMIF` formulas against the `estimate` sheet (`=SUMIF(estimate!$B$2:$B$36, A2, estimate!$E$2:$E$36)` for hours and `estimate!$I$2:$I$36` for cost).

| WBS | Element | Hours | Cost (USD) | Share |
|---:|---|---:|---:|---:|
| 1 | Project management | 56 | 700 | 19.4% |
| 2 | Setup and CI | 24 | 120 | 3.3% |
| 3 | Accounts and security | 48 | 240 | 6.7% |
| 4 | Quiz authoring | 96 | 480 | 13.3% |
| 5 | Live session core | 120 | 600 | 16.7% |
| 6 | Scoring and leaderboard | 56 | 280 | 7.8% |
| 7 | Analytics and export | 48 | 240 | 6.7% |
| 8 | Notifications, media and polish | 40 | 200 | 5.6% |
| 9 | Testing and hardening | 64 | 320 | 8.9% |
| 10 | Documentation and pilot | 52 | 260 | 7.2% |
| 11 | Non-labour | 0 | 160 | 4.4% |
| | **Total** | **604** | **3,600** | **100.0%** |

- **Student labour:** `576 h × 5 USD/h = 2,880 USD` (`80.0%`)
- **Lecturer supervision (`P01`):** `28 h × 20 USD/h = 560 USD` (`15.6%`)
- **Total labour:** **`604 h = 3,440 USD`** (`95.6%`)
- **Non-labour cash items (`N01–N03`):** **`160 USD`** (`4.4%`)
- **Grand total (cost estimate):** **`3,600 USD`**

## 2. Parametric Cross-Check

Using the original MVP backlog size from [lab05/sprint-plan.md](../lab05/sprint-plan.md) (**120 story points**), the course parametric rate (**6 h per point**), and the notional student rate (**5 USD/h**):

- **Point estimate:** `120 points × 6 h/point × 5 USD/h = 3,600 USD` (labour)
- **Expected parametric range (5.4 to 6.8 h/point):** `3,240 USD to 4,080 USD`
- **Bottom-up labour total:** **`3,440 USD`** (`576` student h + `28` lecturer h)

**Comparison:** The bottom-up labour total (`3,440 USD`) sits squarely inside the `3,240–4,080 USD` parametric band — just `160 USD` (`−4.4%`) below the `3,600 USD` midpoint. That confirms the bottom-up estimate is consistent with historical productivity. The small gap is explained by the project management overhead (`P01`/`P02`) being explicitly budgeted rather than folded into story-point effort, while cash items (`160 USD`) are tracked separately under WBS 11.

## 3. Reconciliation with Lab-04 and Lab-05

- **Lab-04 WBS missing:** The `lab04/` folder is not present in this repository, so this estimate adopts the Lab-06 reference WBS (elements `1–10` plus `11 Non-labour`) as permitted by the Lab-06 Setup instructions.
- **Difference from Lab-05 full-day model (`lab05/estimates.csv`):** Lab-05 estimated 22 activities at full `8 h/day` working days (`1,288 h` total, e.g. `A02` = `4 × 40 h = 160 h`, `A19` = `2 × 72 h = 144 h`, `A22` = `4 × 24 h = 96 h`) for a 22-activity network. By contrast, [lab03/scrum-setup.md](../lab03/scrum-setup.md) models a part-time student team, and **Lab-06 Part 1** ([cost-management-plan.md](cost-management-plan.md)) already anchors the budget on the Lab-06 reference effort (`576` student hours + `28` lecturer hours = `604 h`, `3,600 USD`). To keep Lab-06 Parts 1–5 and the Challenge internally consistent — especially the Task 4 earned-value progress data (which uses exact WBS budgets summing to `3,600 USD`) and the Task 5 TCO comparison — this estimate uses the **30-activity Lab-06 reference schedule (`A01–A30`)** plus `P01`, `P02`, and `N01–N03`, totaling **`604 h` and `3,600 USD`**.
- **Cash items placement:** All direct cash items (`N01` Linode VPS, `N02` domain, `N03` paid tools) are grouped under **WBS 11 (`Non-labour`)** rather than scattered inside development packages so cash outflows stay visibly separated from notional labour.

## 4. Basis of Estimate

- **Sources:**
  - Resource rates and cash prices: [rates.csv](rates.csv) (student `5 USD/h` and lecturer `20 USD/h`, course convention 2026-09; Linode Shared 4 GB VPS `25 USD/month`, linode.com pricing 2026-09-26; domain `gicitc.com` `15 USD/yr`, registrar invoice 2025-10; paid tools `45 USD` one-off, quote 2026-09-20; TLS `0 USD`, backups declined `0 USD`).
  - Activity effort and weekly sequence: Lab-06 reference PERT schedule (`576` student hours, `28` lecturer supervision hours, `28` stand-up hours, weeks 1–14) reconciling with Part 1 and Task 4 progress data.
- **Rate lookup method:** On the `estimate` sheet of [estimate.xlsx](estimate.xlsx), `Rate` is pulled live from the `rates` sheet via `INDEX/MATCH`; `Labour = Hours × Rate`, `Total = Labour + NonLabour`, and `TOTAL` sums all rows via formulas.
- **Assumptions:**
  - Labour rates are notional (no wages paid).
  - Student hours reflect part-time weekly commitment across 14 weeks; the VPS is billed 4 times (weeks 1, 5, 9, 13).
  - Reserves are **not** hidden inside any activity estimate — contingency (`250 USD`) and management reserve (`385 USD`) live strictly on the `reserves` sheet (see [baseline.md](baseline.md)).
- **Exclusions:** Student laptops, lab room, campus Wi-Fi, electricity, shared CI minutes, GitHub organisation, and lecturer base salary (documented in [cost-management-plan.md](cost-management-plan.md)).
- **Accuracy class:** **Definitive (`−5% / +10%`)** — giving a confidence range of **`3,420 USD to 3,960 USD`** around the `3,600 USD` estimate (before reserves).
