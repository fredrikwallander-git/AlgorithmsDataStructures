# 09 - Algorithm Comparison, Complexity Review and Open Lab

Now we have reached the final part of the course. We cover a full comparative analysis of all algorithms studied, connecting sorting and pathfinding through the data structures they share.

---

## The Full Algorithm Landscape

### Sorting algorithms compared

Every sorting algorithm we implemented makes a fundamental trade-off between comparisons, swaps, memory, and adaptivity.

| Algorithm | Best | Average | Worst | Space | Stable | Adaptive |
|---|---|---|---|---|---|---|
| Bubble sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No | No |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | No |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No | No |

The jump from O(n²) to O(n log n) is the most significant boundary in sorting theory. It is not a small constant improvement, it is a qualitatively different growth rate. At n=10,000, O(n²) is 100 million operations. O(n log n) is 130,000. That is the difference between sorting 10,000 entities in a game frame and stalling for hundreds of frames.

### Graph search algorithms compared

| Algorithm | Weighted | Optimal | Uses heuristic | Time | Space |
|---|---|---|---|---|---|
| BFS | No | Yes (unweighted) | No | O(V + E) | O(V) |
| DFS | No | No | No | O(V + E) | O(V) |
| Dijkstra | Yes | Yes | No | O((V+E) log V) | O(V) |
| A* | Yes | Yes (admissible h) | Yes | O((V+E) log V) | O(V) |

The distinction between BFS and Dijkstra is edge weights. The distinction between Dijkstra and A* is the heuristic. These are incremental improvements, each solving a problem the previous algorithm cannot.

### Choosing the right algorithm

The right algorithm depends entirely on the constraints of the problem. There is no universally best choice.

**Use BFS when:**
- The graph is unweighted
- You need the shortest path
- The graph is small or the goal is close to the start
- Simplicity matters more than performance

**Use DFS when:**
- You need any path, not necessarily the shortest
- You are generating structures (mazes, dungeons)
- You need to traverse all reachable nodes
- The problem has a recursive structure (puzzle solving, game trees)

**Use Dijkstra when:**
- Edge weights differ
- You need the cheapest path
- You have no spatial information about where the goal is
- The graph is dense or the heuristic would be unreliable

**Use A* when:**
- Edge weights differ
- You need the cheapest path
- You can compute a reasonable admissible heuristic
- The graph is large and performance matters

**Use insertion sort when:**
- The list is small (n < 100 or so)
- The data arrives nearly sorted frame to frame
- Stability matters

**Use heap sort when:**
- You need guaranteed O(n log n) with O(1) extra space
- You cannot accept quick sort's worst case
- Stability does not matter

**Use merge sort when:**
- You need a stable O(n log n) sort
- O(n) extra space is acceptable

**Use quick sort when:**
- Average performance is more important than worst-case guarantees
- You want good cache behaviour on random data
- Stability does not matter

---

## Algorithms in Game Genres

The table below maps common game genres to the algorithms from this course that appear most directly in their implementation. These are not hypothetical, these are the actual systems you would build or extend if you worked on one of these game types.

| Genre | Sorting use | Graph search use | Notes |
|---|---|---|---|
| **Top-down RPG** | Insertion sort for entity draw order (nearly sorted each frame by Y position) | A* on a tile grid for NPC movement | Draw order changes slowly frame to frame — insertion sort's O(n) best case on nearly-sorted data makes it ideal |
| **Tower defence** | Heap sort or quick sort for priority queue of incoming waves | BFS from all enemy spawners simultaneously to find shortest paths to the base | Multi-source BFS from all spawn points gives every enemy the globally shortest path with one pass |
| **Stealth game** | Insertion sort for guard priority (alert level changes gradually) | A* for guard patrol and chase; BFS for line-of-sight flood fill to determine visible cells | A* handles the weighted terrain (guards avoid lit areas or prefer cover); BFS maps visibility cones |
| **RTS / strategy** | Quick sort for unit selection sorting; merge sort for stable team ordering | Dijkstra for unit movement over varied terrain costs; BFS for fog-of-war reveal | Dijkstra respects terrain weights (roads vs mud vs water); BFS reveals exactly N tiles around each unit |
| **Dungeon crawler** | Insertion sort for inventory sorting (small lists, partially ordered) | DFS for procedural dungeon generation; A* for enemy pathfinding | DFS carves long winding corridors naturally; A* navigates around other dungeon actors |
| **Puzzle game** | Not typically used | BFS for solution-space search (find fewest moves); DFS with backtracking for constraint solving | BFS guarantees the minimum-move solution; DFS with pruning powers Sudoku and sliding-puzzle solvers |
| **Racing game** | Quick sort for leaderboard and lap timing; heap sort for physics broadphase | Dijkstra for AI racing line through a weighted track graph | Track sections have different ideal speeds — weighted edges let AI prefer faster sections |
| **Survival / open world** | Merge sort for inventory (stable sort preserves item acquisition order) | A* on a NavMesh for creature AI; Dijkstra for travel time between camps | Open-world NavMeshes are too large for BFS — A* with Manhattan or Euclidean heuristic cuts search space dramatically |
| **Platformer** | Insertion sort for sprite layering (small, nearly-sorted z-order list) | BFS for reachability checks in level validation; A* for enemy pursuit | Reachability BFS verifies every collectible and exit is reachable from spawn before the level ships |
| **Card / board game** | Merge sort for hand sorting (stable, preserves groupings the player arranged) | BFS / DFS for game tree search (minimax, alpha-beta pruning) | Game tree search is DFS to a fixed depth with BFS-like horizon evaluation |

### Reading the table

A few patterns stand out.

Insertion sort appears in many real-time contexts because game data is almost always nearly sorted on the next frame, entities move small distances, scores change by small amounts, draw order shifts gradually. This is insertion sort's best case: O(n) on nearly-sorted input.

A* dominates enemy pathfinding across almost every action genre because games have spatial information (the goal has a known position) and terrain costs (different tiles cost different amounts to traverse). Both of those conditions are exactly what A* is designed for.

BFS appears where the shortest path in hops matters more than weighted cost, fog of war, reachability, visibility. These problems do not have terrain costs, so BFS gives the right answer without the overhead of a priority queue.

DFS is most prominent in generation (dungeons, mazes) and in game tree search, where the problem has a recursive branching structure and you want to explore one path deeply before trying alternatives.

---

## The Data Structure Thread

The deepest insight to take from this course is not any individual algorithm. It is the thread that connects them all through their underlying data structures.

### The heap appears twice

In 03 we looked at the `PriorityQueue<T>` as a binary heap implemented in heap sort, extracting elements in O(log n) order from a max-heap.

In 07 and 08 we used the exact same class, with a different comparator, to power Dijkstra and A*, always extracting the cheapest unprocessed node from a min-heap.

The heap is not a sorting structure. It is a structure for O(log n) insertion and O(log n) retrieval of the minimum or maximum. That single property makes it useful in two completely different domains.

### The step-based model appears twice

In the sorting visualizer, every algorithm is implemented by moving loop variables from the call stack to member variables, allowing the algorithm to pause after each comparison and resume on the next frame.

In the maze visualizer, every search algorithm is implemented the same way. `Step()` advances the search by one node dequeue and returns control to the game loop.

The pattern is identical. The domain is different. Recognising a pattern across domains is what separates a programmer who has memorised algorithms from one who understands them.

### The cameFrom map appears three times

BFS, Dijkstra, and A* all use the same `cameFrom` map to reconstruct the path from goal back to start. The reconstruction code is copy-paste identical across all three implementations. Only the frontier container and the priority calculation differ.

---

## Complexity Across the Full Course

### What Big-O actually tells you

Big-O describes how runtime grows with input size. It does not tell you which algorithm is faster for a specific input size on specific hardware. Constants and lower-order terms matter in practice, even though they vanish from the notation.

A practical way to think about it: Big-O tells you what happens when you double the input. O(n) means the work doubles. O(n²) means it quadruples. O(n log n) means it slightly more than doubles. O(log n) means it barely changes.

### The boundaries that matter most

**O(n) vs O(n log n)**: a small but real cost. Doubling the input gives you slightly more than double the work. At n=1,000,000, O(n log n) is about 20 million operations. O(n) is one million. The factor is 20, meaningful, but not game-breaking.

**O(n log n) vs O(n²)**: a large cost. At n=1,000, O(n²) is one million operations. O(n log n) is ten thousand. A factor of 100. This is the sorting boundary.

**O(V + E) vs O((V+E) log V)**: for graph search, the log V factor from the heap operations. On a maze with 1,000 cells, this adds a factor of about 10. A worthwhile trade for weighted optimality.

### When complexity is not the whole story

Merge sort is O(n log n) in all cases. Quick sort is O(n²) in the worst case. Yet in practice, well-implemented quick sort is often faster than merge sort on real data. The reason: quick sort operates in-place with excellent cache behaviour. Merge sort writes to an auxiliary buffer, incurring cache misses.

A* is theoretically slower than BFS because of the log factor from the heap. On large open maps it is dramatically faster in practice because it explores far fewer nodes.

Theory tells you the shape of the curve. Profiling tells you where you actually are on the curve.

---

## Real-World Connections Summary

The algorithms from this course are not academic exercises. They are the literal implementations running inside commercial games and systems used by billions of people.

**Sorting** powers render queues (transparent objects sorted by depth), physics broadphase (entities sorted by spatial position), audio mixers (sounds sorted by priority), and every leaderboard ever displayed.

**BFS** powers fog of war reveal, reachability checks, level validation tools, and the ghost AI in Pac-Man.

**DFS** powers maze generation, dungeon layout algorithms, dependency resolution for asset loading, and game tree search in chess and checkers.

**Dijkstra** powers GPS navigation, internet routing (OSPF protocol), turn-based strategy unit movement, and every travel cost system that needs provably optimal routes.

**A*** powers navigation meshes in Unreal Engine and Unity, real-time enemy pathfinding in virtually every commercial action game released since 2000, and robot navigation in autonomous vehicles.

The priority queue powering Dijkstra and A* is the same data structure that makes heap sort O(n log n). Understanding one deeply makes the others intuitive.