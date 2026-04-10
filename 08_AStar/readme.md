# 08 - A* Pathfinding

Next we complete the pathfinding picture with A*, the algorithm that powers navigation in the vast majority of commercial games. A* is Dijkstra with one addition: a heuristic function that estimates the remaining distance to the goal. That single addition transforms an algorithm that searches in all directions equally into one that searches primarily toward the goal.

---

## The Problem Dijkstra Leaves Unsolved

### Dijkstra explores everything equally

Dijkstra is optimal. Given a graph with non-negative edge weights, it always finds the cheapest path. But it does this by exploring nodes in order of cost from the start, which means it expands outward in all directions simultaneously, including directly away from the goal.

On a large open map with the goal in one corner and the start in the opposite corner, Dijkstra explores every node closer to the start before settling any node close to the goal. If the map has 10,000 nodes and the optimal path passes through 200 of them, Dijkstra may still visit 9,000 nodes before it reaches the goal.

This is wasteful whenever we know something about the direction the goal lies in. A* uses that knowledge to skip nodes that are expensive to reach and also far from the goal.

---

## The Heuristic Function

### What a heuristic is

A heuristic is a function `h(node)` that estimates the cost from a given node to the goal. It does not compute the exact remaining cost — that would require knowing the answer before we start. It estimates, and the quality of the estimate determines how well A* performs.

The heuristic is called on every candidate node and combined with the actual cost so far to produce a priority for the heap. Nodes that are both cheap to reach and close to the goal are explored first.

### The f = g + h formula

A* orders its priority queue by:

```
f(node) = g(node) + h(node)

g(node) = actual cost from start to this node
           (same as costSoFar in Dijkstra)

h(node) = estimated cost from this node to goal
           (the heuristic)
```

`g` is exact: it is accumulated as the algorithm runs. `h` is approximate: it is computed from the node's position relative to the goal.

The code change from Dijkstra is a single line: push `g + h` instead of just `g` onto the priority queue.

```cpp
// Dijkstra
m_frontier.Push({ newCost, neighbour });

// A*
float h     = Heuristic(neighbour, maze.Goal());
float fCost = newCost + h;
m_frontier.Push({ fCost, neighbour });
```

Everything else, the `cameFrom` map, `costSoFar` tracking, path reconstruction, is identical to Dijkstra.

---

## Admissibility

### The critical constraint

For A* to guarantee the optimal path, the heuristic must be **admissible**: it must never overestimate the true remaining cost.

If `h(node)` overestimates, A* may settle for a suboptimal path. Here is why: an overestimating heuristic inflates the `f` value of some nodes, making them appear more expensive than they really are. A* deprioritises those nodes. If the optimal path passes through one of those deprioritised nodes, A* may find a different path first and stop, never realising a cheaper route existed.

An admissible heuristic is safe because it only underestimates or hits exactly. A* will never dismiss a node by making it appear more expensive than it is.

### Heuristics for grid movement

For a grid where movement is restricted to four directions (up, down, left, right):

**Manhattan distance**: `abs(dx) + abs(dy)`

The number of steps required to reach the goal if there were no walls. Since you cannot move diagonally, you must travel at least this many steps. Manhattan distance never overestimates on a 4-directional grid. It is admissible.

```cpp
float Manhattan(Cell a, Cell b)
{
    return static_cast<float>(std::abs(a.x - b.x) + std::abs(a.y - b.y));
}
```

**Euclidean distance**: `sqrt(dx*dx + dy*dy)`

The straight-line distance. Always less than or equal to the actual path cost on a grid. Admissible for any movement type, but slightly less tight than Manhattan for 4-directional grids.

**Chebyshev distance**: `max(abs(dx), abs(dy))`

The distance if diagonal movement were allowed. Useful for 8-directional grids. On a 4-directional grid it underestimates, so it is admissible but less informative than Manhattan.

**Zero heuristic**: `h = 0` always

Admissible (never overestimates). A* with zero heuristic is identical to Dijkstra, it expands in all directions equally. This is useful as a sanity check: an A* implementation with `h = 0` must produce the same result as Dijkstra.

### What happens with an inadmissible heuristic

If you multiply the Manhattan distance by 2, the heuristic overestimates. A* may find a path faster, it explores fewer nodes, but that path may not be the shortest. This trade-off is sometimes acceptable in games when performance matters more than optimality, and is called a **weighted heuristic** or **inadmissible A***.

---

## How A* Improves on Dijkstra

### The intuition

Dijkstra expands the node with the lowest `g` value (cheapest to reach). A* expands the node with the lowest `f = g + h` value (cheapest to reach plus closest to goal).

On an open map with a goal in one direction, Dijkstra wastes time expanding nodes behind the start. A* skips those nodes because their `f` value includes a large `h` (they are far from the goal), making them low priority.

On a maze with many walls, A* cannot always avoid dead ends. The heuristic says "go this direction" but walls may force the path elsewhere. In heavily constrained mazes, A* sometimes offers little advantage over Dijkstra. On open terrain, the advantage is substantial.

### When A* degrades to Dijkstra

If the heuristic is zero everywhere, `f = g` and A* behaves exactly as Dijkstra.

If the heuristic is perfect (equals the exact remaining cost), A* explores only nodes on the optimal path, no dead ends, no wasted exploration.

Real heuristics fall between these extremes. Manhattan distance is perfect on an open grid with no walls. It becomes less accurate as walls force longer detours.

### Complexity

A* has the same worst-case complexity as Dijkstra: O((V + E) log V). In practice it is faster because the heuristic reduces the number of nodes explored. The best-case improvement is dramatic, on open terrain A* may explore a fraction of what Dijkstra explores. The worst-case occurs when the heuristic provides no useful information (equivalent to Dijkstra).

---

## A* in Games

### Navigation meshes

The most important real-world application of A* in games is navigation mesh pathfinding. Rather than treating a level as a grid of tiles, a NavMesh represents walkable surfaces as a mesh of convex polygons. A* runs on this polygon graph, where nodes are polygons and edges connect adjacent polygons.

This drastically reduces the graph size. A room that would contain 10,000 grid tiles might produce only 200 NavMesh polygons. A* on 200 nodes is orders of magnitude faster than on 10,000.

In Unreal Engine, `UNavigationSystemV1::FindPathToActorSynchronously()` calls A* on the baked NavMesh. `AIController::MoveToActor()` packages the full pipeline: query navigation, receive path, steer the character along it. `NavModifierVolume` applies cost multipliers to regions of the NavMesh, exactly the terrain cost concept from Dijkstra, applied to A*.

### Hierarchical pathfinding

Large games (open world, RTS) often use two-level pathfinding. The high level finds a rough path across regions using A* on a coarse graph. The low level finds a precise path within each region using A* on a fine graph. This reduces the search space enormously.

### Dynamic replanning

When the environment changes, a door opens, an obstacle appears, a character blocks a corridor, the cached path becomes invalid. Games rerun A* periodically (every N frames, or when a path is blocked) to keep paths current. The frequency of replanning is a performance trade-off.

### Flow fields

An alternative to per-unit A* for large numbers of units. A* runs once from the goal backward, computing cost for every cell in the map. The result is a vector field where each cell stores the direction toward the cheapest path to the goal. Every unit reads its local direction from the field, O(1) per unit per frame, rather than O((V + E) log V) per unit.

This is how Planetary Annihilation, Supreme Commander 2, and Ashes of the Singularity handle armies of hundreds or thousands of units.
