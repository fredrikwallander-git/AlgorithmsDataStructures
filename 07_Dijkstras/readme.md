# 07 - Dijkstra's Algorithm

Next we will extend graph search to handle edge costs. BFS finds the path with the fewest edges. Dijkstra's algorithm finds the path with the lowest total cost. The difference is a single data structure: the priority queue built from 03.

---

## The Problem with BFS on Weighted Graphs

### When fewest edges is not cheapest path

BFS counts hops. Every edge is treated as costing exactly 1. This is the right model for a maze where every passage takes the same time to traverse. It is the wrong model when edges have different costs.

Consider a road network with two routes from Town A to Town C:

```
Town A ---(1 hour)--- Town B ---(1 hour)--- Town C
   |                                              |
   +---- (2 hours) ---- Town D ---- (6 hours) ---+
```

Route 1 (top): A -> B -> C, 2 hops, total cost 2 hours.
Route 2 (bottom): A -> D -> C, 2 hops, total cost 8 hours.

Both routes have the same number of hops, but the costs differ. BFS has no way to distinguish them -- it treats both as equal and may return either one. In this case if BFS happens to return Route 1 it gives the right answer, but only by luck depending on neighbour ordering.

Now add a motorway that cuts through an expensive region:

```
Town A ---(5 hours)--- Town B ---(5 hours)--- Town C
   |                                              |
   +-(1 hour)- Town D -(1 hour)- Town E -(1 hour)-+
```

Route 1 (top): A -> B -> C, 2 hops, total cost 10 hours.
Route 2 (bottom): A -> D -> E -> C, 3 hops, total cost 3 hours.

BFS picks Route 1 because it has fewer hops (2 vs 3). The answer is wrong, Route 2 costs less than a third of Route 1. BFS has no mechanism to prefer a cheaper longer route over an expensive shorter one.

This failure mode has direct consequences in games. Terrain costs are the most common example. Moving one tile on a road might cost 1. Moving one tile through forest costs 3. Moving through swamp costs 6. BFS will route a unit along the path with the fewest tiles even if those tiles are all swamp. Dijkstra routes around the swamp because it accounts for the cost of each tile, not just the count.

### What Dijkstra changes

Dijkstra replaces the queue with a **min-heap priority queue**. Instead of processing nodes in the order they were discovered, it always processes the node with the lowest known total cost from the start. This single change is the entire difference between BFS and Dijkstra.

---

## Dijkstra's Algorithm

### How it works

```
costSoFar[start] = 0
cameFrom[start]  = start
Push (cost=0, node=start) onto the min-heap

While the heap is not empty:
    Pop (cost, current) with the minimum cost
    If current == goal: reconstruct path and stop
    For each neighbour of current:
        newCost = costSoFar[current] + edgeWeight(current, neighbour)
        If neighbour not yet seen, OR newCost < costSoFar[neighbour]:
            costSoFar[neighbour] = newCost
            cameFrom[neighbour]  = current
            Push (newCost, neighbour) onto the heap
```

The key insight is the condition `newCost < costSoFar[neighbour]`. Dijkstra may discover the same node multiple times via different paths. It only updates `cameFrom` and `costSoFar` when it finds a cheaper route. The heap may contain multiple entries for the same node, but only the cheapest entry will produce further exploration — by the time a more expensive entry is popped, the node will already have been settled via a cheaper path and can be skipped.

### A worked example

```
Graph:
  A --1-- B --1-- D
  |               |
  +---3---C---2---+

Start: A   Goal: D
```

Step by step:

```
Heap: [(0, A)]   costSoFar: {A:0}

Pop (0, A). Neighbours: B(cost 1), C(cost 3)
  Push (1, B), push (3, C)
  costSoFar: {A:0, B:1, C:3}   Heap: [(1,B), (3,C)]

Pop (1, B). Neighbours: A(already cheaper), D(cost 1+1=2)
  Push (2, D)
  costSoFar: {A:0, B:1, C:3, D:2}   Heap: [(2,D), (3,C)]

Pop (2, D). D == goal. Done.
Path: D <- B <- A   reversed: A -> B -> D   cost: 2
```

The C -> D path would have cost 3 + 2 = 5. Dijkstra found the cheaper route through B without ever needing to explore C.

### Why Dijkstra is correct

When a node is popped from the min-heap, its `costSoFar` is the cheapest possible cost to reach it. Here is why:

Any cheaper path would have to pass through a node with a lower cost. That node would already have been popped (since the heap always gives us the minimum). When that node was popped, it would have discovered the current node via the cheaper path, which would have been pushed to the heap with a lower cost. Therefore the entry we just popped, being the minimum remaining, is already the cheapest.

This reasoning breaks if any edge has a negative cost, because a negative edge could make a previously expensive path become cheaper after the node has already been settled. Dijkstra requires all edge weights to be non-negative.

### Dijkstra on an unweighted graph

If all edges have cost 1, Dijkstra and BFS produce identical results and visit nodes in the same order. The priority queue becomes a regular queue because all priorities are equal. This is a useful sanity check: a Dijkstra implementation on an unweighted maze should produce the same path as BFS.

### Complexity

With a binary heap priority queue:

- **Time**: O((V + E) log V). Each node is pushed to the heap at most once per incoming edge, giving O(E) pushes. Each push and pop is O(log V). The log V factor comes from heap operations.
- **Space**: O(V). The heap, `costSoFar`, and `cameFrom` maps each hold at most V entries.

Compare to BFS: O(V + E) time and O(V) space. Dijkstra is slower by a factor of log V due to the heap overhead. For unweighted graphs BFS is strictly preferable. For weighted graphs Dijkstra is necessary.

---

## Terrain Costs in Games

The most common application of Dijkstra in games is terrain-aware pathfinding. Every tile type has a movement cost and the pathfinder finds the route with the lowest total cost.

Typical cost assignments:

| Terrain | Cost per tile |
|---|---|
| Road | 1 |
| Grass | 2 |
| Forest | 3 |
| Swamp | 6 |
| Water | impassable (infinite) |

A unit crossing from one side of the map to the other will take roads and avoid swamp even if the swamp route is geometrically shorter, because Dijkstra minimises total cost rather than distance.

This is how almost every turn-based strategy game, Civilization, XCOM, Fire Emblem, Total War, handles unit movement. The "move points" a unit spends to cross different terrain types are exactly the edge weights in Dijkstra's graph.

Real-time games use the same idea but with continuous costs on a navigation mesh rather than a tile grid. The NavMesh in Unreal and Unity supports area cost multipliers: you can mark swamp regions as more expensive and the engine's pathfinder will route around them automatically.

---

## The Priority Queue Connection

Dijkstra requires a min-heap priority queue. This is the same `PriorityQueue<T>` from 03 that power heap sort.

In 03 the heap was used as a max-heap to sort data. Here it is used as a min-heap to always retrieve the cheapest unprocessed node. The data structure is identical, only the comparator changes.

```cpp
// Day 3: max-heap for heap sort
PriorityQueue<int> maxPQ([](const int& a, const int& b){ return a > b; });

// Day 7: min-heap for Dijkstra
PriorityQueue<Node> minPQ([](const Node& a, const Node& b){ return a.cost < b.cost; });
```

This is the core insight of the course repeated: understanding one data structure deeply enables multiple algorithms. The heap is not a sorting structure. It is a structure for efficiently retrieving the minimum (or maximum) element, and that property is useful wherever you need to always process the most important thing next.

---

## Real-World Examples

**GPS navigation**: Google Maps, Apple Maps, and every GPS device uses Dijkstra or a variant to find the fastest route. Edge weights are travel times based on distance, speed limits, and live traffic data. When traffic changes, weights update and the algorithm reruns.

**Internet routing**: the OSPF (Open Shortest Path First) protocol used by routers across the internet is a distributed implementation of Dijkstra. Each router runs Dijkstra over its known network topology to build a routing table of cheapest paths to all destinations.

**Civilization series**: unit movement costs are exact Dijkstra weights. A Settler crossing a river spends extra movement points because the river crossing is a higher-cost edge in the movement graph.

**Network analysis**: in a social network, finding the person who can reach the most other people with the fewest introductions is a Dijkstra problem where edge weights represent introduction difficulty.

**Railway scheduling**: finding the cheapest sequence of trains between two cities, where cost combines ticket price, travel time, and number of changes, is a weighted shortest path problem solved with Dijkstra.