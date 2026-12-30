# Earned value status · Realtime Quiz

## Week 4 status: Red (schedule)

| Measure | Value | Threshold | Status |
|---|---:|---|---|
| BAC | 3,600 | | |
| PV / EV / AC | 1,125 / 885 / 985 | | |
| SV / CV | -240 / -100 | >= 0 | Red |
| SPI | 0.79 | green >= 0.95, amber 0.85 to 0.95 | Red |
| CPI | 0.90 | green >= 0.95, amber 0.85 to 0.95 | Amber |
| EAC 1: AC + (BAC - EV) | 3,700 | <= 3,850 | Green |
| EAC 2: BAC / CPI | 4,007 | <= 3,850 | Red |
| EAC 3: AC + (BAC - EV) / (CPI x SPI) | 4,826 | <= 3,850 | Red |
| ETC (EAC 2 - AC) | 3,022 | | |
| VAC (BAC - EAC 2) | -407 | >= 0 | Red |
| TCPI to BAC | 1.04 | <= CPI + 0.10 | Red |
| TCPI to EAC 2 | 0.90 | <= CPI + 0.10 | Green |

At week 4 the project has earned 885 USD of work against 1,125 planned and has spent 985. It is behind schedule and each dollar spent has earned about 0.90. Cost variance comes from Setup and CI (-20), Accounts and security (-20) and Quiz authoring (-60). Quiz authoring is only started, so the 50/50 rule credits half of its 480 budget. No progress is reported on work beyond these packages.

The forecast range is 3,700 to 4,826. We use EAC 2 (4,007) because it assumes the current cost efficiency continues, without also assuming that the early schedule gap persists. EAC 2 is above the 3,850 baseline. Recommendation: the PM reviews the Quiz authoring and Live session core estimates and agrees a catch-up plan by the end of week 5.

## Week 8 status: Red

| Measure | Value | Threshold | Status |
|---|---:|---|---|
| BAC | 3,600 | | |
| PV / EV / AC | 2,470 / 2,000 / 2,300 | | |
| SV / CV | -470 / -300 | >= 0 | Red |
| SPI | 0.81 | green >= 0.95, amber 0.85 to 0.95 | Red |
| CPI | 0.87 | green >= 0.95, amber 0.85 to 0.95 | Amber |
| EAC 1: AC + (BAC - EV) | 3,900 | <= 3,850 | Red |
| EAC 2: BAC / CPI | 4,140 | <= 3,850 | Red |
| EAC 3: AC + (BAC - EV) / (CPI x SPI) | 4,572 | <= 3,850 | Red |
| ETC (EAC 2 - AC) | 1,840 | | |
| VAC (BAC - EAC 2) | -540 | >= 0 | Red |
| TCPI to BAC | 1.23 | <= CPI + 0.10 | Red |
| TCPI to EAC 2 | 0.87 | <= CPI + 0.10 | Green |

At week 8 the project has earned 2,000 USD of work against 2,470 planned and has spent 2,300. The largest cost variance is in WBS 5 Live session core: 480 spent for 300 earned. Quiz authoring (-70) and Scoring (-40) add to it. A likely cause is risk R1 (Spring Boot 4 learning curve); the team should confirm this.

The forecast range is 3,900 to 4,572. We use EAC 2 (4,140) because cost efficiency has stayed below 0.90 since week 4. It exceeds the baseline by 290 and is within the 4,235 budget only by 95. Recommendation: the CCB (sponsor and PM) decides by the end of week 9 on removing the chat and guest-join features and on releasing contingency.

Note: applying the EV rules per element (sheet `ev-detail`) gives EV = 1,980 at week 8, not the 2,000 given in the lab's weekly totals. The difference is 20 USD. This report and `evm.csv` use the given 2,000; with 1,980, SPI is 0.80 and CPI 0.86. Week 4 reconciles at 885.

## Trend

```mermaid
xychart-beta
  title "SPI and CPI, weeks 1 to 8"
  x-axis ["w1","w2","w3","w4","w5","w6","w7","w8"]
  y-axis "index" 0.6 --> 1.2
  line [0.71, 0.76, 0.77, 0.79, 0.78, 0.79, 0.79, 0.81]
  line [1.0, 0.96, 0.92, 0.9, 0.89, 0.88, 0.87, 0.87]
```

First line: SPI. Second line: CPI. PNG: [spi-cpi.png](spi-cpi.png)
