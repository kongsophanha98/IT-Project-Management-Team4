# Cost management plan · Realtime Quiz

## 1. Cost categories and rates

| Resource | Kind | Rate | Unit | Basis | Source |
|---|---|---:|---|---|---|
| Student developer (4 students) | Labour | 5 | USD per hour | notional internal rate | course convention 2026-09 |
| Lecturer (PM) | Labour | 20 | USD per hour | notional internal rate | course convention 2026-09 |
| Linode Shared 4 GB VPS | Cash | 25 | USD per month | billed monthly | linode.com pricing 2026-09-26 |
| Domain gicitc.com | Cash | 15 | USD per year | renewal each October | registrar invoice 2025-10 |
| Paid tools (icon set + load test credit) | Cash | 45 | USD one-off | sponsor approved | quote 2026-09-20 |
| TLS certificate (Let's Encrypt) | Cash | 0 | USD per year | free certificate | Lab-06 starter, course convention 2026-09 |
| Server backups (declined) | Cash | 0 | USD per month | option not purchased | Lab-06 starter, course convention 2026-09 |

### Cost type matrix

| | Fixed | Variable |
|---|---|---|
| **Direct** | Domain (15 USD/year)<br>Paid tools (45 USD one-off)<br>TLS certificate (0 USD) | Student hours (576 h × 5 = 2,880 USD)<br>Lecturer supervision (28 h × 20 = 560 USD)<br>VPS (4 months × 25 = 100 USD) |
| **Indirect** | Lab room (not charged)<br>GitHub organisation (not charged)<br>Lecturer's base salary (not charged) | Campus Wi-Fi (not charged)<br>Electricity (not charged)<br>Shared CI minutes (not charged) |

Direct costs can be traced to this project. Indirect costs are shared with other work. Fixed costs do not change with the amount of work, while variable costs change with hours, months or usage.

### Sunk cost and opportunity cost

- **Sunk cost at the MVP checkpoint (week 7):** about 1,980 USD, made up of about 1,870 USD of labour and 110 USD of cash items (2 VPS bills 50, domain 15, paid tools 45), based on the Lab-06 progress data. It cannot be recovered, so the go/no-go decision must compare only the remaining costs and future benefits.
- **Opportunity cost of 576 student hours:** 2,880 USD at the notional rate. The same hours could deliver another piece of work, such as a mobile client, so the sponsor should confirm that Realtime Quiz is the better use of them.

## 2. Units and accuracy

- **Currency:** USD, in whole dollars. Halves are rounded up.
- **Hours:** at most one decimal place.
- **Time:** project weeks numbered 1 to 14.

### Accuracy classes

| Class | Range | Typical use |
|---|---|---|
| Rough order of magnitude (ROM) | −50 % to +100 % | Project selection and charter |
| Budgetary | −15 % to +30 % | Planning funds before all details are known |
| Definitive | −5 % to +10 % | Cost baseline built from detailed activities |

### Accuracy of each deliverable

| Deliverable | Class | Reason |
|---|---|---|
| Task 2 bottom-up estimate | Definitive | Activities, PERT hours and rates are available |
| Task 3 cost baseline | Definitive | Built from the Task 2 estimate; reserves are shown separately |
| Task 4 cost forecasts (EAC) | Budgetary | Forecasts depend on how future performance develops |
| Task 5 three-year TCO and ROI | Budgetary | Maintenance, seat prices and future use are assumptions |

The Lab-01 charter figure of about 3,000 USD was a ROM estimate.

### Assumptions

- Labour rates are notional: they value the time but no wages are paid.
- Effort is 576 student hours and 28 lecturer hours (Lab-05 reference values).
- The VPS is billed four times during the 14-week project.

### Exclusions

- **Laptops:** students use their own equipment and none is bought for this project.
- **Lab room, campus Wi-Fi, electricity and shared CI:** indirect costs already provided by the institution and not allocated to this project.
- **GitHub organisation:** shared by the institution, with no separate charge to this project.
- **Lecturer's base salary:** not allocated; only the supervision hours are costed, at the notional rate.