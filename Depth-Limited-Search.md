# Depth-Limited Search (DLS)

Depth-Limited Search (DLS) is a variation of depth-first search that imposes an explicit limit on how deep the search may go. It behaves like DFS but stops expanding nodes beyond a specified depth limit `L`. DLS is useful when you suspect a solution exists at a shallow depth or when you want to avoid infinite descent in search spaces with infinite paths.

## When to use
- The maximum reasonable solution depth is known or can be estimated.
- You need to avoid infinite branches (e.g., in infinite state spaces) while keeping memory usage low.
- As a subroutine in Iterative Deepening Search (IDS).

## Basic idea
Perform a depth-first exploration but do not expand nodes whose depth would exceed the depth limit `L`. If a node at depth `L` is not the goal, treat it as a cutoff rather than a full failure (so the caller can distinguish between "no solution in this branch" vs "search stopped due to limit").

## Return semantics
A typical DLS implementation distinguishes three outcomes:
- Success: a goal node was found (return the solution).
- Cutoff: the search reached the depth limit along some paths (could still be a solution deeper).
- Failure: no solution found and no paths were cut off.

This distinction is useful when DLS is used by IDS.

## Pseudocode
```python
def depth_limited_search(node, limit):
    if is_goal(node):
        return ("success", node)
    elif limit == 0:
        return ("cutoff", None)
    else:
        cutoff_occurred = False
        for child in expand(node):
            status, result = depth_limited_search(child, limit - 1)
            if status == "success":
                return ("success", result)
            elif status == "cutoff":
                cutoff_occurred = True
        if cutoff_occurred:
            return ("cutoff", None)
        else:
            return ("failure", None)
```

## Complexity
- Time: O(b^L) where b is the branching factor and L is the depth limit (worst case).
- Space: O(b * L) (or O(L) if you count only path storage and b is not stored per level), because DLS stores only the current path plus any overhead for generating children — typically linear in limit.
- Completeness: DLS is complete only if the depth limit `L` is at least as large as the shallowest solution depth.
- Optimality: DLS is not generally optimal; it does not guarantee the shortest path in terms of steps, unless combined with systematic exploration (for example in IDS) or special ordering of children.

## Implementation notes and pitfalls
- Cycles: In graphs with cycles you must prevent revisiting nodes on the current path (check ancestors), otherwise DLS can loop forever even with a depth limit (or waste expansions). Avoiding cycles by a full explored set defeats the low-memory advantage of DFS, so a common compromise is to check only ancestors (i.e., the path).
- Choosing `L`: If L is too small you get cutoffs and miss solutions; if too large you may waste time exploring deep useless branches.
- Use of cutoff result: If you get only "failure" (no cutoffs) then no solution exists within the subtree; a "cutoff" result indicates you may want to increase the limit and try again.

## Example
Consider a tree with branching factor 3 and a solution at depth 4. Running DLS with `L = 2` will return "cutoff", not "failure" — indicating the solution could still exist below the limit.

## References
- Russell, Norvig — "Artificial Intelligence: A Modern Approach" (search algorithms chapter)