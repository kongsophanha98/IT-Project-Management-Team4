# Gantt, baseline v1.0

```mermaid
gantt
  title Realtime Quiz
  dateFormat YYYY-MM-DD
  excludes weekends
  section 1 Plan
  A01 Write and sign the project charter :crit, a01, 2026-09-28, 4d
  A02 Build the WBS and the schedule baseline :crit, a02, 2026-10-02, 5d
  M1 M1 Plan approved :milestone, m1, 2026-10-09, 0d
  section 2 Build
  A03 Set up repository CI and Docker Compose :crit, a03, 2026-10-09, 3d
  A04 Design the schema and Flyway migrations :crit, a04, 2026-10-14, 6d
  A05 Implement register login and JWT :a05, 2026-10-22, 12d
  A06 Implement the Quiz REST API :a06, 2026-10-22, 7d
  A07 Build the quiz editor pages :a07, 2026-10-27, 9d
  A08 Design the session state machine :crit, a08, 2026-10-22, 3d
  A09 Implement SessionRegistry and join by code :crit, a09, 2026-10-27, 5d
  A10 Implement question open/close and timer :crit, a10, 2026-11-03, 7d
  A11 Build the WebSocket client library :a11, 2026-11-09, 8d
  A12 Implement scoring and leaderboard :crit, a12, 2026-11-12, 6d
  A13 Build the host console page :a13, 2026-11-19, 9d
  A14 Build the student play page :a14, 2026-11-19, 7d
  A15 Implement results view and CSV export :crit, a15, 2026-11-18, 5d
  A16 Write the VPS deployment scripts :a16, 2026-10-14, 4d
  M2 M2 MVP session runs end to end :milestone, m2, 2026-12-02, 0d
  section 3 Verify and pilot
  A17 Write the pilot user guide :a17, 2026-12-11, 3d
  A18 Write integration tests for API scoring and export :crit, a18, 2026-11-25, 6d
  A19 Load test with 100 simulated students and fix defects :crit, a19, 2026-12-03, 9d
  A20 Harden login join and input validation :a20, 2026-11-25, 5d
  A21 Deploy the app on the VPS :crit, a21, 2026-12-16, 3d
  A22 Run the pilot with 50 students :crit, a22, 2026-12-28, 3d
  M3 M3 Ready for pilot :milestone, m3, 2026-12-21, 0d
  M4 M4 Pilot done :milestone, m4, 2026-12-31, 0d
  Reserve 5 d :res, 2026-12-21, 5d
```
