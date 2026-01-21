# Iterative Deepening Search (IDS)

Iterative Deepening Search (IDS), sometimes called Iterative Deepening Depth-First Search (IDDFS), combines the space efficiency of depth-first search with the completeness (and step-optimality for uniform costs) of breadth-first search. IDS repeatedly runs a depth-limited search with increasing limits until a goal is found.

## When to use
- You need the shortest solution in terms of number of steps (uniform step costs).
- Branching factor `b` is moderate and solution depth `d` is unknown.
- Memory is constrained and BFS's memory use (O(b^d)) is prohibitive.

## Basic idea
1. For `limit = 0` to `∞`:
   a. Run DLS with the current `limit`.
   b. If DLS returns success, stop and return the solution.
   c. If DLS returns failure (no cutoffs), there is no solution in the search space.
   d. Otherwise (cutoff), increment `limit` and repeat.

Because each deepening iteration explores all nodes up to that limit, IDS re-expands nodes across iterations; however, most nodes are near the leaves, so the total overhead is small.

## Pseudocode
```python
def iterative_deepening_search(root):
    for depth in range(0, MAX_DEPTH+1):  # or while True
        status, result = depth_limited_search(root, depth)
        if status == "success":
            return result
        elif status == "failure":
            return None  # no solution exists
        # if status == "cutoff": try next depth
    return None
```

## Complexity
- Time: O(b^d) — same asymptotic time as BFS (where d is solution depth). The repeated work increases the constant factor but does not change the exponential order. The overhead factor is bounded (for b > 1 it is roughly b/(b-1)).
- Space: O(b * d) — linear in the depth (much smaller than BFS).
- Completeness: IDS is complete for finite branching factor `b` and finite solution depth `d`.
- Optimality: IDS is optimal with respect to number of steps (like BFS) when all step costs are equal (uniform-cost per step).

## Why IDS is efficient in practice
The number of nodes at depth i is about b^i. IDS revisits nodes at shallower depths multiple times, but those counts are dominated by nodes at deepest level d. For large b the repeated work is a small constant factor relative to the total work at depth d.

## Handling graphs and repeated states
- If the search space is a graph with many repeated states, naive IDS may re-expand the same subgraphs many times. You can mitigate this by:
  - Using path-based cycle checking (avoid revisiting ancestors) to prevent infinite cycles.
  - Using a transposition table or explored set for each DLS run (memory/time tradeoff).
- IDS as commonly taught is most effective for tree-like state spaces or when memory must remain low.

## Variants and extensions
- IDA* (Iterative Deepening A*) uses the same iterative deepening principle with an f-cost cutoff (g + h) instead of depth; suitable for large search spaces with admissible heuristics.
- Weighted or step-cost aware versions require care: IDS only guarantees step-optimality when costs are uniform. For non-uniform costs use UCS or A*.

## Implementation tips
- Incrementing the limit by 1 is standard and gives the desirable completeness/optimality properties.
- If you have a lower bound on solution depth, start from that to save work.
- Implement DLS to return the three outcomes (success/cutoff/failure) — IDS relies on the cutoff signal to decide whether to deepen.

## Example
Suppose branching factor b = 3, solution at depth d = 4:
- IDS runs DLS with limits 0,1,2,3,4.
- Work on each iteration grows exponentially with the limit, but the last iteration dominates.
- Total nodes generated is O(3^4 + 3^3 + 3^2 + 3 + 1) ≈ O(3^4).

## References
- Russell, Norvig — "Artificial Intelligence: A Modern Approach"
- Materials on IDDFS and IDA* (search algorithm literature)