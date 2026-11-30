# Energy Market Optimization in Python

Market-clearing, offering-strategy and decomposition models for modern power systems,
built in Python (Pyomo) with HiGHS and FICO Xpress. Based on the concepts of
DTU 46755 *Renewables in Electricity Markets* and *Advanced Optimization and Game Theory
for Energy Systems*.

```mermaid
flowchart LR
  A[Day 1<br/>Copper-plate clearing<br/>+ storage] --> B[Day 2<br/>Nodal vs zonal<br/>+ equilibrium]
  B --> C[Day 3<br/>Balancing & reserves]
  C --> D[Day 4<br/>Stochastic wind offering]
  D --> E[Day 5<br/>CVaR & P90 chance constraints]
  E --> F[Day 6<br/>UC, solver lab,<br/>stochastic clearing, Benders]
  F --> G[Day 7<br/>Robust & bilevel]
```

| Module | Optimization concept | Status |
|---|---|---|
| Day 1 | LP, duals as prices, KKT | ⏳ |
| Day 2 | DC-OPF, LMPs, zonal ATC, equilibrium | ⏳ |
| Day 3 | Balancing (one-/two-price), sequential vs joint reserves | ⏳ |
| Day 4 | Two-stage stochastic programming, cross-validation | ⏳ |
| Day 5 | CVaR, chance constraints (ALSO-X), out-of-sample | ⏳ |
| Day 6 | MILP unit commitment, solver tuning, Benders | ⏳ |
| Day 7 | Robust optimization, bilevel / MPEC | ⏳ |
