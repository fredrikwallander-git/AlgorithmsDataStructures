# 06 - BFS and DFS

Next we will look at the first two search algorithms. Both algorithms traverse the same graph (our maze) but produce dramatically different exploration patterns. Understanding why is the core lesson.

---

## Complexity notation for graphs: V and E
Before discussing complexity, two variables need defining. 

Graph complexity is expressed in terms of the graph's size, which has two dimensions rather than one.<br>
* V stands for vertices: the total number of nodes in the graph. 

In a 41x41 maze, V = 1,681 (41 multiplied by 41 cells).
* E stands for edges: the total number of connections between nodes. 
 
In a maze, each open passage between two adjacent cells is one edge. A cell can connect to at most 4 neighbours, so E is at most 4V. For the 41x41 maze, E is at most 6,724.

This is why graph algorithms express complexity as O(V + E) rather than just O(n). A single number n cannot capture both how many nodes exist and how densely they are connected.

A graph with 1,000 nodes and 2 edges is a very different problem from one with 1,000 nodes and 500,000 edges.

In a sparse graph like a maze, where most nodes connect to only a few others, E is close to V, so O(V + E) is effectively O(V).

In a dense graph, where most nodes connect to most others, E can be as large as V², making O(V + E) effectively O(V²).
Complexity

* Time: O(V + E). Every node is enqueued at most once, costing V dequeue operations. Every edge is examined at most twice (once from each endpoint in an undirected graph), costing E checks. Total: O(V + E).
* Space: O(V). The queue, visited set, and cameFrom map each hold at most V entries simultaneously.

---

## Breadth-First Search

### The algorithm

BFS explores nodes in order of their **distance from the start node**, measured in number of edges. It uses a **queue** (FIFO: first in, first out). The frontier expands outward uniformly in all directions, like ripples spreading from a stone dropped in water.

```
Enqueue start node
Mark start as visited
Record that start came from itself (sentinel)

While the queue is not empty:
    Dequeue the front node as current
    If current is the goal: reconstruct path and stop
    For each unvisited neighbour of current:
        Mark neighbour as visited
        Record that neighbour was reached from current
        Enqueue neighbour
```

The `cameFrom` map is the key data structure. It stores for every visited node which node discovered it. Once the goal is found, we walk backward through `cameFrom` from goal to start and reverse the result.

```
cameFrom after finding goal G:

G was reached from F
F was reached from E
E was reached from B
B was reached from A (start)
A came from itself (sentinel)

Walking backward: G -> F -> E -> B -> A
Reversed:         A -> B -> E -> F -> G   <- the solution path
```

### Why BFS guarantees the shortest path

BFS processes nodes strictly in order of distance from the start. When a node is first dequeued, every node closer to the start has already been processed. No shorter path to that node can arrive later, because it would have passed through a node at shorter distance which was already settled.

Therefore, when BFS first reaches the goal, it has found the path with the fewest edges. On an unweighted graph, where every edge costs the same, fewest edges equals cheapest path. BFS is optimal.

This guarantee breaks when edges have different costs. A path through fewer edges might still cost more if those edges are expensive. That is the problem Dijkstra solves, which we cover in 07.

### Complexity

- **Time**: O(V + E). Every node is enqueued at most once, costing V dequeue operations. Every edge is examined at most twice (once from each endpoint in an undirected graph), costing E checks. Total: O(V + E).
- **Space**: O(V). The queue, visited set, and `cameFrom` map each hold at most V entries simultaneously.

### Where BFS is used in games

**Reachability analysis**: before a level ships, a tool runs BFS from the player start to verify that every collectible, exit, and required area is reachable. If BFS cannot reach something from the start, it is isolated, and we have found a level design bug.

**Fog of war reveal**: when revealing map tiles around the player's vision radius, a BFS from the player outward to the vision distance marks exactly which tiles to reveal each frame.

**Turn-based movement**: in games like Fire Emblem or XCOM, calculating which tiles a unit can reach in exactly N moves uses BFS to depth N. Every cell at depth N is highlighted as reachable.

**Pac-Man ghost AI**: Blinky the red ghost uses a BFS-derived approach to find the shortest path to the player's current tile. The iconic ghost behaviour is produced by a simple shortest-path search on a 28x31 grid.

---

## Depth-First Search

### The algorithm

DFS explores as far as possible along each branch before backtracking. It uses a **stack** (LIFO; last in, first out). The frontier commits to one direction and follows it to the end before trying alternatives.

```
Push start node

While the stack is not empty:
    Pop the top node as current
    If current was already visited: skip and continue
    Mark current as visited
    Record that current came from previous
    If current is the goal: reconstruct path and stop
    For each unvisited neighbour of current:
        Push neighbour
```

The visited check happens **on pop**, not on push. DFS may push the same node multiple times before processing it, from different paths in the graph. Checking on pop, not on push, handles this correctly without inspecting the stack contents.

### DFS does not guarantee the shortest path

BFS processes nodes level by level, so the first time it reaches the goal it has taken the fewest possible steps. DFS commits to one direction and follows it to the end. The first path it finds may be much longer than the shortest, or accidentally shorter, depending entirely on which direction it explores first and the structure of the graph.

In the maze visualizer this is visible. DFS sometimes reaches the cheese very quickly by luck, it dove into the correct corridor early. Other times it exhaustively explores the entire wrong half of the maze before backtracking to the right path. The result is unpredictable in a way BFS is not.

### The only difference between BFS and DFS

```cpp
// BFS: FIFO queue - processes nodes in insertion order
std::queue<Cell> frontier;
frontier.push(start);
Cell current = frontier.front();  // take from front
frontier.pop();

// DFS: LIFO stack - processes the most recently added node first
std::stack<Cell> frontier;
frontier.push(start);
Cell current = frontier.top();    // take from top
frontier.pop();
```

The rest of the algorithm is identical. The container determines whether the algorithm explores level by level or branch by branch. This is worth emphasising: BFS and DFS are the same algorithm with different data structures. Changing the queue to a stack is the complete transformation.

### Complexity

- **Time**: O(V + E). Every node is processed at most once, every edge examined at most twice. Identical to BFS.
- **Space**: O(V) worst case. On a graph that is a single long chain, DFS pushes every node onto the stack before popping any.

The asymptotic complexity is identical to BFS. The practical difference is not how many nodes are visited in total but which nodes are visited and in what order.

### Where DFS is used in games

**Maze generation**: the recursive backtracker algorithm that generates our maze is DFS applied to carving rather than searching. It commits to one direction, carves as far as it can go, and only backtracks when stuck. This produces the long winding corridors.

**Puzzle solving with backtracking**: Sudoku solvers, constraint satisfaction problems, and logic puzzles use DFS with backtracking. Try a value, recurse deeper, if it fails backtrack and try the next option.

**Dependency resolution**: loading game assets in correct order uses DFS over the dependency graph (topological sort). A texture that depends on a compressed format library must load after it. DFS visits dependencies before the things that depend on them.

**Game tree search**: minimax in chess uses DFS to explore the game tree to a fixed depth. It goes deep into one line of play before considering alternatives, building up a value for each position by backtracking through the tree.

---

## BFS vs DFS — Summary

| Property                 | BFS | DFS |
|--------------------------|---|---|
| Data structure           | Queue (FIFO) | Stack (LIFO) |
| Exploration order        | Level by level, nearest first | Deep along one branch first |
| Guarantees shortest path | Yes (unweighted) | No |
| Memory, frontier size    | Can be large (entire level ring) | Typically smaller |
| Typical game use         | Pathfinding, reachability, fog of war | Maze generation, puzzle solving, dependency resolution |

Neither algorithm is universally better. BFS is the right choice when you need the shortest path on an unweighted graph. DFS is the right choice when you need to explore all possibilities, generate structures, or when any path will do and you want simplicity.