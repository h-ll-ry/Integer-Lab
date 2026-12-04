# The Integer Lab
An interactive demonstration of branch-and-bound for the assigned two-variable integer program. Open `index.html` in any modern browser; no installation or dependencies.

## Algorithm
The LP solver enumerates intersections of pairs of constraint boundaries, filters feasible vertices, and selects the vertex with maximum objective. The original feasible region is bounded, and child regions inherit its constraints. The search uses a LIFO stack (depth first, lower branch first). Fractional variables are split at floor and ceiling. Infeasible nodes and nodes whose integer upper bound cannot beat the incumbent are pruned. Integer LP optima update the incumbent when better. Since objective coefficients are integers, flooring the LP bound is valid. A node counts as explored when its LP is solved. The global upper bound uses parent LP bounds for pending children, and the incumbent if available. Manual mode lets users choose a fractional variable; Run to completion switches remaining decisions to automatic branching.

Expected root LP: (44/9, 20/9), objective 572/9. Optimal integer point: (1,5), objective 63. The tree is generated entirely by the algorithm, not prewritten. Different branching choices may change node counts.

## GitHub Pages
Create a public repository, upload `index.html` and `README.md` to the root, commit to `main`, then in Settings > Pages choose Deploy from a branch, main / (root), Save. Submit the published Pages URL, not the repository URL. Verify it opens in a private browser window.
