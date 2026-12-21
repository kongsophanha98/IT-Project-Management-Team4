# Schedule Variance Report

**Status date:** Friday, 20 November 2026 (end of Week 8, Day 40)  
**Baseline:** v1.0  
**Scenario:** Simulated schedule status from Lab 05.

Negative variance means late; positive variance means early.

## 1. Activity Variance

| ID | Activity | Baseline finish | Actual / forecast finish | Variance (working days) | Status | Cause |
|---|---|---|---|---:|---|---|
| A05 | Auth API | 6 Nov 2026 | 4 Nov 2026 | +2 | Done | Finished 2 days early |
| A10 | Open/close and timer | 11 Nov 2026 | 17 Nov 2026 | -4 | Done | Finished 4 days late |
| A11 | WebSocket client | 18 Nov 2026 | 23 Nov 2026 | -3 | Active | S3 unavailable due to illness for 3 days |

## 2. Schedule Impact and Forecast

A10 is on the critical path. Its 4-working-day delay moves the downstream critical work from Day 60 to Day 64.

A11 is forecast to finish 3 working days late. However, its path has 1 day of float, so the effective path delay is 2 days. This delay overlaps with the A10 delay and does not add another 2 days to the overall critical-path delay.

The resulting overall forecast delay is **4 working days**, not 6.

A11–A13 remains a near-critical path and must be monitored because it merges with the main path at A19.

### Reserve position

| Item | Working days |
|---|---:|
| Original visible reserve | 5 |
| Reserve consumed | 4 |
| Reserve remaining | 1 |

The pre-reserve work is forecast to finish on Day 64 instead of Day 60. The pilot remains scheduled for Days 65–68 (28–30 December 2026), leaving one working day of reserve.

## 3. Updated PERT Probability

The updated forecast uses the remaining critical activities:

A12, A15, A18, A19, A21 and A22.

### Expected finish

Baseline expected path finish:

E = 64.50 days

Applying the 4-day critical-path delay:

E(updated) = 64.50 + 4 = **68.50 days**

### Remaining variance

Sum of remaining critical-path activity variances:

0.69 + 0.69 + 1.00 + 2.25 + 0.44 + 0.25 = **5.32**

Standard deviation:

σ = √5.32 = **2.31 days**

### Probability of completing by Day 70

Day 70 is Friday, 1 January 2027, the end of Week 14.

Z = (70 − 68.50) / 2.31 = 0.65

Using the standard normal distribution:

**P(finish by Day 70) ≈ 74%.**

### Probability of completing pre-pilot work by Day 65

Expected pre-pilot finish:

E = 68.50 − 3.17 = **65.33 days**

Z = (65 − 65.33) / 2.31 = −0.14

**P(pre-pilot work finished by Day 65) ≈ 44%.**

This is the main schedule risk. Although the pilot can still finish within Week 14, completing all preparation before the planned pilot start is less certain.

## 4. Management Proposal

**Decision date: Monday, 23 November 2026**

1. Consume up to 4 working days of the visible reserve while retaining the final day.
2. Keep baseline v1.0 unchanged. Record actual dates and forecasts separately.
3. Prioritize A12, A15 and A18 because they are on the critical path.
4. Monitor A11 and A13 closely because their path has limited float and merges at A19.
5. Move at least 3 story points from the revised release scope to the "Could" category. Use 5 points if actual velocity is closer to 20 points per sprint.
6. Escalate the 4-day critical-path delay to the sponsor because it exceeds the 2-day control threshold.
7. Do not re-baseline automatically. Submit a change request and obtain sponsor approval if the remaining reserve is consumed or the approved scope changes.

## 5. Conclusion

The project can still potentially complete within Week 14, but schedule confidence has decreased.

The updated PERT probability is approximately 74% for completing by Day 70, while the probability of finishing pre-pilot work by Day 65 is approximately 44%.

The team should protect the critical path, monitor the near-critical WebSocket branch, control scope, and report reserve consumption every Friday.