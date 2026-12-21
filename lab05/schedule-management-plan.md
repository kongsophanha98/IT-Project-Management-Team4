# Schedule Management Plan

## 1. Scheduling Method
The project uses a hybrid scheduling approach:
- **Critical Path Method (CPM):** Used to identify dependencies, calculate schedule dates, determine float, and track milestones.
- **Agile Sprints:** Two-week sprints are used to organize development activities, review progress, and manage the product backlog, following the lifecycle defined in Lab-03.

The CPM network provides the overall project schedule, while sprint planning manages the development work.

## 2. Scheduling Tool and Project File
ProjectLibre is used to create and maintain the project schedule.

- Main project file: `lab05/schedule.pod`
- Supporting files include the Gantt chart, resource histograms, baseline data, and scheduling documentation.
- The project file and supporting documents are maintained in Git for version history and team collaboration.

## 3. Working Units and Calendar
- Scheduling unit: Working days.
- Working calendar: Monday to Friday, 8 hours per day.
- Project start: Monday, 28 September 2026.
- Baseline version: v1.0.
- No public holidays are included in the original baseline.

Any later calendar changes, including holidays or examination periods, must be documented in `levelling-notes.md` and reflected in the updated schedule when approved.

## 4. Estimating Approach
Activity durations are estimated using the three-point estimating technique.

The four students agree on:
- Optimistic estimate (O)
- Most likely estimate (M)
- Pessimistic estimate (P)

Expected duration is calculated using:

**E = (O + 4M + P) / 6**

The estimates are used as inputs for the CPM schedule and project duration analysis.

## 5. Reserve Policy
A visible reserve of **5 working days** is maintained before the pilot.

- Reserve owner: Project Manager (PM).
- The reserve is approximately 1.65 times the critical-path standard deviation (3.03 days).
- Reserve is kept separate from individual activity estimates.
- Reserve consumption is reviewed during weekly schedule checks.

The reserve protects the pilot date against reasonable schedule uncertainty. It must not be treated as additional development time without review.

## 6. Schedule Monitoring and Control Thresholds
The PM monitors:
- Actual progress against baseline dates.
- Critical-path activity delays.
- Available float on non-critical activities.
- Remaining schedule reserve.
- Sprint completion and backlog progress.

A delay of more than **2 working days on the critical path** must be escalated to the sponsor within one week.

When a delay occurs, the team assesses its cause, impact on dependent activities, effect on the pilot date, and possible corrective actions.

## 7. Reporting Cadence
The team conducts a weekly schedule review every Friday.

Each status report records:
- Reporting date and reporting period.
- Completed and ongoing activities.
- Baseline versus actual or forecast finish dates.
- Schedule variance and its cause.
- Critical-path and near-critical-path status.
- Reserve used and remaining.
- Corrective actions, responsible persons, and target dates.

Sprint progress and remaining story points are also reviewed to identify scope or capacity risks.

## 8. Change and Baseline Control
The approved schedule baseline is version v1.0.

Any proposed change to activity duration, dependencies, scope, milestones, or the pilot date must be assessed before implementation.

Changes that affect the approved baseline require:
1. A documented change request.
2. An assessment of schedule, scope, and resource impacts.
3. Review through Lab-04's integrated change-control process.
4. Sponsor approval before re-baselining.

Actual progress must be recorded separately from baseline values. The original baseline must not be overwritten.

Approved baseline changes receive a new version number, and previous versions remain available in Git history.

## 9. Roles and Responsibilities
| Role | Responsibility |
|---|---|
| Project Manager (PM) | Maintains the schedule, monitors variance, manages reserve, and reports issues. |
| Development team | Updates activity progress, reports delays, and completes assigned sprint work. |
| Sponsor | Reviews escalated schedule issues and approves baseline changes. |

