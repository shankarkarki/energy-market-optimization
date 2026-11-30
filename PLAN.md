# PLAN.md — 7-Day Plan

Days 1–5 follow Prof. Kazempour's 46755 assignments exactly (full text in
`assignments/assignment1.txt` and `assignment2.txt`). Days 6–7 cover advanced-course topics.

## Common data (Assignment 1)
- Network: IEEE 24-bus RTS (12 conventional units, 17 demands, 34 lines) + 6 wind farms
  (e.g. at buses 3, 5, 7, 16, 21, 23).
- Wind: zero cost, offers forecast quantity (renewables.ninja or wind-scenarios site), normalised.
- Demand: price-elastic bids, bid prices high vs generator costs (Nord Pool inspiration);
  higher bids/quantities in peak hours.
- Lines: uniform reactance 0.002 p.u. → susceptance 500 p.u.

---

## Day 1 — Assignment 1, Steps 1–2
**Step 1: copper plate, single hour.** Max social welfare LP. Report: uniform market-clearing
price, social welfare, profit of each producer (conventional + wind), utility of each demand
= consumption × (bid price − MCP). Verify MCP via KKT conditions (write them out; check
complementary slackness numerically).

**Step 2: copper plate, 24 hours + storage.** Index t = 1..24. Storage variables p_ch_t,
p_dis_t, e_t with:
- 0 ≤ p_ch_t ≤ P_ch ; 0 ≤ p_dis_t ≤ P_dis ; 0 ≤ e_t ≤ E
- e_t = e_{t-1} + p_ch_t·η_ch − p_dis_t/η_dis
- η_ch < η_dis < 1 (avoids simultaneous charge/discharge without binaries)
- Storage size ~ conventional unit; zero bid/offer price.
Report: hourly MCPs, total SW over 24 h, total profit per producer, storage profit.
Analyse: prices with vs without storage; is each hourly price still equal to the marginal
producer's offer? (Expect: no — intertemporal coupling via storage energy constraint dual.)

## Day 2 — Assignment 1, Steps 3–4
**Step 3: network (from Step 1, no storage, 1 h).** DC power flow, line limits.
- Nodal prices (duals of nodal balance). Are they identical? Only if uncongested.
- Sensitivity: reduce capacity of one/more lines; explain nodal prices that differ from
  local offers (line shadow prices × PTDF-like effects).
- Zonal: 2–3 zones, uniform price per zone, ATC = sum of line capacities between zones.
  Vary ATC. Compare zonal vs nodal prices, generator profits, social welfare. Check
  intra-zonal line feasibility; quantify magnitude of needed re-dispatch (discussion only).

**Step 4: optimization vs equilibrium (NO code).** Derive storage's profit-maximisation
problem (price-taker, given hourly prices) and its KKT conditions. Show equivalence with
the market-clearing KKTs. Put derivation in docs (LaTeX).

## Day 3 — Assignment 1, Steps 5–6
**Step 5: balancing market (from Step 1).** One conventional unit outage; some wind farms
−15% vs forecast, others +10%. Subset of conventional units are flexible. Up-regulation
offer = DA price + 10% of production cost; down-regulation = DA price − 15% of production
cost (only if DA schedule allows). Load curtailment cost 500 €/MWh. Inflexible demand.
Clear balancing market → balancing price. Compute total profit (DA + balancing) for all
conventional units and wind farms under (1) one-price and (2) two-price imbalance settlement.
Discuss implications for balancing providers vs imbalance causers.

**Step 6: reserve market (from Step 1).** Up reserve = 15% of demand, down = 10%; same
flexible units. Clear reserve then DA SEQUENTIALLY (European). Report reserve and energy
prices; how reserves change DA prices.
**Optional (+10%):** US-style JOINT energy+reserve co-optimisation; compare schedules & prices.

## Day 4 — Assignment 2, Tasks 1.1–1.3
Price-taking wind farm, 500 MW, offer price 0, 24 h, DA + balancing only.
Uncertainty: wind production, DA price (DK2), system condition (deficit/excess, Bernoulli per hour).
- ≥1,600 scenarios (e.g. 20 wind × 20 price × 4 condition), no correlation.
- 200 in-sample, 1,400 out-of-sample.
- Balancing price = DA × 1.25 (deficit) or DA × 0.85 (excess).
- One-price: all imbalance settled at balancing price.
- Two-price: imbalance that helps the system settled at DA price, harmful imbalance at
  balancing price (decided inside the optimisation via positive/negative imbalance split).

**1.1** One-price stochastic offering: hourly DA offers, expected profit, CDF of profit
over in-sample scenarios. All-or-nothing? Why?
**1.2** Two-price: same; compare offers and profit distribution with 1.1.
**1.3** Ex-post: 8-fold cross-validation (200 in / 1,400 out each fold). Average in-sample vs
out-of-sample expected profit for both schemes. Discuss changing in-sample count (total 1,600).

## Day 5 — Assignment 2, Tasks 1.4, 2.1–2.3
**1.4** Risk-averse (CVaR, α = 0.90) for both schemes; sweep β from 0; plot expected profit
vs CVaR; explain offers & volatility vs β; profit distribution change; sensitivity to
in-sample set/size. No out-of-sample needed.

**FCR-D UP (DK2), single hour, minute resolution.** Flexible load 0–600 kW, no minimum bid.
Generate 300 profiles: each minute in [220, 600] kW, |Δ| ≤ 35 kW per minute. 100 in-sample
(equal probability), 200 out-of-sample.
**2.1** Optimal reserve bid (kW) under Energinet P90 requirement using ALSO-X (MILP) and
CVaR approximation (LP).
**2.2** Out-of-sample verification on 200 profiles (no optimisation): shortfall per minute =
max(0, bid − consumption); check P90 satisfaction for both methods.
**2.3** Energinet view: vary requirement 80%–100%; plot optimal bid (ALSO-X in-sample) vs
expected shortfall (out-of-sample); discuss trade-off.

## Day 6 — Advanced course I
- Unit commitment MILP on 24-bus, 1 week (min up/down, start-up cost, ramping).
- Pricing: fix binaries → LP duals; check cost recovery; compute uplift.
- **Solver lab** (Xpress via `xpress_direct` where size allows, else HiGHS; Xpress controls set through Pyomo solver options): 1-bin vs 3-bin formulation;
  DEFAULTALG dual/barrier, CROSSOVER; CUTSTRATEGY; HEUREMPHASIS; MIPRELSTOP; threads;
  Xpress tuner. Table: setting → solve time, gap, nodes.
- Two-stage stochastic market clearing (DA + RT, wind scenarios) vs sequential deterministic:
  expected cost, revenue adequacy, cost recovery.
- Benders decomposition of the stochastic clearing: master + scenario subproblems, plot
  upper/lower bound convergence; compare runtime vs extensive form as scenarios grow.

## Day 7 — Advanced course II + polish
- Robust version of Task 2.1 (box / budget uncertainty set) vs chance-constrained bids.
- Price-maker wind farm (bilevel → MPEC via KKT + big-M → MILP) vs price-taker.
- Finalise docs site: landing page concept map, per-day pages, solver benchmark, blog post.
