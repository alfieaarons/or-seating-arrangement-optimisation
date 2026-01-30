# OR Seating Arrangement Optimisation (MILP)

Optimised seating assignments for employees across tables under capacity and team cohesion constraints.

## Problem
- Assign 29 employees to 5–6 tables with capacity limits.
- Minimise the number of teams split across multiple tables.
- Enforce additional policies (e.g., no single-person table presence for a team).
- Explore scenarios: changed table capacities, weighted “do-not-split” teams, and a neighbour-team bonus.

## Method
Mixed-Integer Linear Programming (MILP) with binary variables:
- x[i,t]: employee i sits at table t
- y[g,t]: team g has at least one member at table t
- s[g]: team g is split across >1 table
Optional extension:
- z[(g,h),t]: neighbouring teams g and h both appear at table t (bonus)

Solved using FICO Xpress Python API.

## Files
- `seating-arrangement-optimisation.ipynb` – full formulation + scenarios + plots
- (optional) `seating-arrangement-optimisation.html` – static rendered notebook

## Notes
Xpress requires a local installation/licence. If you cannot run the notebook, open the HTML export to view results.
