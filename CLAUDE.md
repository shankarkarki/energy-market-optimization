# CLAUDE.md — Energy Market Optimization in Python

## Project goal
Portfolio project: implement the concepts of Prof. Jalal Kazempour's DTU courses
("Renewables in Electricity Markets" 46755 and "Advanced Optimization and Game Theory
for Energy Systems") as clean, tested Python optimization models, with results documented
on GitHub Pages. Audience: hiring managers for power-market / battery-optimization roles.

The full day-by-day plan is in `PLAN.md`. Assignment texts are in `assignments/*.txt`
(local only — never commit them, see .gitignore).

## Owner context
- Owner is a power-systems engineer, strong in LP/MILP market modelling.
- Goal is LEARNING as much as building: for every model, explain the math and the
  economic interpretation in the docs, not just the code.

## Tech stack
- Python 3.12, dependencies in `pyproject.toml`, virtual env in `.venv`.
- Modelling: **Pyomo**.
- Solvers (selected by a `solver` argument / config, never hard-coded):
  - **HiGHS** (default; no size limit) via `highspy`, Pyomo solver name `appsi_highs`.
  - **FICO Xpress** via the `xpress` pip package, Pyomo solver name `xpress_direct`.
    The bundled Community licence is limited to 5,000 rows+columns, so use it only for
    small models (Days 1–3) and the solver-settings lab (Day 6).
- Duals: declare `model.dual = pyo.Suffix(direction=pyo.Suffix.IMPORT)` on every LP.
  For MILPs, fix binaries and re-solve as LP to get prices.
- Data: pandas; outputs as CSV in `results/dayN/`.
- Plots: matplotlib, saved as PNG into `docs/assets/dayN/`.
- Tests: pytest. Every model has a tiny hand-checkable case (2 generators + 2 demands,
  or 3 buses) whose answer is verified analytically before scaling up.
- Docs: MkDocs Material in `docs/`, deployed to GitHub Pages by `.github/workflows/docs.yml`.

## Repo layout
```
src/emo/                 package ("energy market optimization")
  core/                  data loading, solver helper, result export, plotting utils
  day1/ ... day7/        one module per day (model builders + run scripts)
tests/                   pytest, hand-checkable cases
data/                    input data (IEEE 24-bus, wind, prices, scenarios) + README on sources
results/                 CSV outputs
notebooks/               optional exploration only — final logic lives in src/
docs/                    MkDocs site (one page per day + formulation + results)
assignments/             assignment PDFs/text — LOCAL ONLY, gitignored
```
Run a day with e.g. `python -m emo.day1.run`.

## Conventions
- Notation follows the assignments: lowercase = variables, Greek/uppercase = parameters.
- Prices are always obtained as DUALS of balance constraints (check sign convention).
- Every docs page has: (1) problem statement, (2) mathematical formulation in LaTeX,
  (3) key results table + chart, (4) "What this shows" interpretation, (5) answers to the
  assignment's questions.
- Models are data-driven (no hard-coded numbers in model code); type hints + docstrings.
- Log solver status, objective, solve time, and gap for every solve.

## Workflow per day
1. Read the relevant section of PLAN.md and the assignment text.
2. Write the formulation in `docs/dayN/formulation.md` FIRST.
3. Implement + hand-check test (pytest).
4. Run full case, save CSV, plot.
5. Write `docs/dayN/index.md` with results and interpretation; update status table in docs/index.md.
6. Commit with a clear message.
