# Precedence Network Diagram (Activity-on-Node)

This diagram models all 22 activities (`A01`–`A22`) from [activity-list.csv](activity-list.csv) with the rounded PERT durations (`duration_days`) from [estimates.csv](estimates.csv) and the computed CPM values in [cpm-table.csv](cpm-table.csv).

- **Project start (Day 0):** Mon 28 Sep 2026
- **Project finish (with 5 d reserve):** Day **68** (Wed 30 Dec 2026, Week 14)
- **Total work duration (without 5 d reserve):** **63** working days
- **Critical path (red border):** `A01 → A02 → A03 → A04 → A08 → A09 → A10 → A12 → A15 → A18 → A19 → A21 → A22`
- **External dependency:** `VPS` (provisioned by the IT department before `A21`)
- **Edge labels:** Unlabeled arrows are standard `FS+0`. Non-FS links, leads, and lags are explicitly labeled on the arrows.

```mermaid
flowchart LR
  S((Start))
  Z((End))
  VPS[/"VPS<br/>(external IT)"/]

  A01["A01 Charter<br/>4 d"]
  A02["A02 WBS and plan<br/>5 d"]
  A03["A03 Repo and CI<br/>3 d"]
  A04["A04 Schema and Flyway<br/>6 d"]
  A05["A05 Auth and JWT<br/>11 d"]
  A06["A06 Quiz REST API<br/>7 d"]
  A07["A07 Quiz editor UI<br/>9 d"]
  A08["A08 State machine<br/>3 d"]
  A09["A09 SessionRegistry<br/>5 d"]
  A10["A10 Open/close timer<br/>7 d"]
  A11["A11 WS client lib<br/>8 d"]
  A12["A12 Scoring/board<br/>6 d"]
  A13["A13 Host console<br/>9 d"]
  A14["A14 Student play<br/>7 d"]
  A15["A15 Results & CSV<br/>5 d"]
  A16["A16 Deploy scripts<br/>4 d"]
  A17["A17 Pilot guide<br/>3 d"]
  A18["A18 Integration tests<br/>6 d"]
  A19["A19 Load test & fixes<br/>9 d"]
  A20["A20 Hardening<br/>5 d"]
  A21["A21 Deploy on VPS<br/>3 d"]
  A22["A22 Pilot (50 students)<br/>3 d"]

  S --> A01
  A01 --> A02
  A02 --> A03
  A03 --> A04
  A03 --> A16

  A04 --> A05
  A04 --> A06
  A04 --> A08

  A06 -- "SS+3" --> A07
  A06 --> A18
  A06 --> A20

  A08 --> A09
  A09 --> A10
  A10 -- "SS+4" --> A11
  A10 --> A12

  A12 -- "FS-2" --> A15
  A15 --> A18

  A05 --> A13
  A07 --> A13
  A11 --> A13

  A05 --> A14
  A11 --> A14

  A05 --> A20

  A13 --> A19
  A14 --> A19
  A18 --> A19

  A19 -- "FF+0" --> A17

  A16 --> A21
  A19 --> A21
  A20 --> A21
  VPS --> A21

  A17 -- "FS+5 (reserve)" --> A22
  A21 -- "FS+5 (reserve)" --> A22
  A22 --> Z

  %% Styling
  classDef crit fill:#ffe5e5,stroke:#c62828,stroke-width:2.5px,color:#7f0000;
  classDef norm fill:#f4f7fb,stroke:#3b6ea5,stroke-width:1.5px,color:#1a2b49;
  classDef ext fill:#fff8e1,stroke:#b28704,stroke-width:1.5px,stroke-dasharray: 5 3,color:#5d4037;
  classDef term fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20;

  class A01,A02,A03,A04,A08,A09,A10,A12,A15,A18,A19,A21,A22 crit;
  class A05,A06,A07,A11,A13,A14,A16,A17,A20 norm;
  class VPS ext;
  class S,Z term;
```

## Legend & Relationship Notes

| Symbol / Label | Meaning |
|---|---|
| Red-bordered node | Critical path activity (`TF = 0`) |
| Blue-bordered node | Non-critical activity (`TF > 0`) |
| Dashed amber node | External dependency (`VPS`, IT department) |
| Green circle | `Start` (Day 0) and `End` (Day 68) |
| `A06 -- SS+3 --> A07` | Quiz editor starts 3 days after Quiz REST API starts (JSON contract agreed) |
| `A10 -- SS+4 --> A11` | WebSocket client starts 4 days after timer task starts (STOMP contract agreed) |
| `A12 -- FS-2 --> A15` | Results & CSV export starts 2 days before scoring finishes (lead) |
| `A19 -- FF+0 --> A17` | Pilot user guide finishes no earlier than load testing finishes |
| `FS+5 (reserve)` on `A22` | Visible 5-day schedule reserve before the pilot (Days 60–65) |
