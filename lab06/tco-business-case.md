# Business case · build Realtime Quiz or subscribe to a SaaS quiz tool

## 1. Total cost of ownership, 3 years
| Option A: build and self-host | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Development (Task 2 estimate) | 3,600 | 0 | 0 | 3,600 |
| Hosting and domain | 200 | 315 | 315 | 830 |
| Maintenance (40 h, 80 h, 80 h) | 200 | 400 | 400 | 1,000 |
| **Total A** | **4,000** | **715** | **715** | **5,430** |

| Option B: SaaS, 10 seats | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Subscription 10 x 17 x 12 | 2,040 | 2,040 | 2,040 | 6,120 |
| Onboarding 20 h x 20 | 400 | 0 | 0 | 400 |
| **Total B** | **2,440** | **2,040** | **2,040** | **6,520** |

## 2. Cumulative cost
| End of | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| A | 4,000 | 4,715 | 5,430 |
| B | 2,440 | 4,480 | 6,520 |

```mermaid
xychart-beta
  title "Cumulative 3-year TCO (USD)"
  x-axis ["Year 1", "Year 2", "Year 3"]
  y-axis "USD" 0 --> 7000
  bar [4000, 4715, 5430]
  line [2440, 4480, 6520]
```

Bars are A, the line is B. The lines cross in year 3. PNG: [tco.png](tco.png)

## 3. ROI, payback, NPV
- ROI = (6,520 - 5,430) / 5,430 = **20.1 %**
- Payback: at the end of year 2, A is 235 behind. In year 3 it gains (2,040 - 715) / 12 = 110.4 per month. 235 / 110.4 = 2.1, so **about 26 months**.
- NPV at 10 % of (B - A): -1,560 / 1.10 + 1,325 / 1.21 + 1,325 / 1.331 = -1,418 + 1,095 + 995 = **+672**

## 4. Sensitivity
| Case | B 3-year | ROI | Payback | NPV |
|---|---:|---:|---|---:|
| 12 USD, 10 seats | 4,720 | -13 % | not within 3 years | -820 |
| 25 USD, 10 seats | 9,400 | 73 % | about 15 months | +3,060 |
| 17 USD, 5 seats | 3,460 | -36 % | not within 3 years | -1,864 |

The subscription cost (seats x price) decides the case.

## 5. Non-financial benefits and drawbacks
| Topic | A: build | B: SaaS |
|---|---|---|
| Data ownership | Department keeps the data | Vendor stores the data |
| Export formats | CSV and PDF, can be extended | Limited to what the vendor offers |
| Seat limits | No per-seat fee; server capacity is the limit | Limited by seats bought |
| Maintainer after graduation | Must be found and trained | Vendor maintains |
| Learning outcome | Students gain full-stack experience | Little |

## 6. Recommendation to the Head of the IT department
We recommend building Realtime Quiz, on two conditions: the department expects to need about 10 seats at 17 USD or more, and it names a maintainer before the students graduate. Building costs 1,090 USD less over three years and keeps the data in the department, but it only pays back after about 26 months. If either condition cannot be met, subscribe instead.
