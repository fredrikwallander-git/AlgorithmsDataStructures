# 03 - Binary Trees, Heap Sort and the Priority Queue

Next we will leave the O(n²) algorithms behind and meet our first O(n log n) sort. To understand how heap sort works we first need to understand the data structure it operates on: the binary heap.

---

## Binary Trees

### What is a binary tree?

A tree is a data structure made up of nodes connected by edges, where every node has at most one parent and there are no cycles. A **binary tree** is a tree where every node has at most two children, called the left child and the right child.

```
        10
       /  \
      7    15
     / \     \
    3   8    20
```

Binary trees are used throughout game development. Scene graphs, behaviour trees for AI, collision detection hierarchies, and the heap we are about to study all rely on tree structures.

### Tree vocabulary

Understanding tree terminology is necessary before we can talk about heaps formally.

- **Root**: the single node at the top of the tree with no parent. In the example above, 10.
- **Leaf**: a node with no children. In the example above: 3, 8, and 20.
- **Height**: the number of edges on the longest path from the root to any leaf. The example has height 2.
- **Level**: the distance from the root. The root is at level 0, its children at level 1, and so on.
- **Complete binary tree**: every level is fully filled except possibly the last, which fills strictly from left to right.

The complete binary tree property is what gives the heap its efficiency guarantee. A complete binary tree with n nodes always has height ⌊log₂(n)⌋. For n=1,000 the height is 9. For n=1,000,000 the height is 19. Operations that travel from root to leaf are therefore O(log n).

### Storing a binary tree in an array

A complete binary tree has a remarkable property: it can be stored in a flat array with no pointers at all. The parent-child relationships are encoded entirely through index arithmetic.

For a node at index `i` in a zero-indexed array:

```
Left child:   2 * i + 1
Right child:  2 * i + 2
Parent:       (i - 1) / 2   (integer division)
```

```cpp
// Given any index i, you can navigate the tree with arithmetic alone
int leftChild  = 2 * i + 1;
int rightChild = 2 * i + 2;
int parent     = (i - 1) / 2;
```

Verify this with a concrete example:

```
Array:   [10,  7, 15,  3,  8, 20]
Index:     0   1   2   3   4   5

Left child of index 1:   2*1+1 = 3  -> arr[3] = 3   correct
Right child of index 1:  2*1+2 = 4  -> arr[4] = 8   correct
Parent of index 4:       (4-1)/2 = 1 -> arr[1] = 7  correct
```

This encoding means traversing the tree is pure arithmetic with no pointer chasing. The array sits contiguously in memory and the entire heap structure is just index math on top of a `std::vector`.

Visual example of the tree:

```
                Index:
     10         (0)
   /    \
  7     15      (1, 2)
 / \    / \
3   8  20  x    (3, 4, 5)
```

Looking at the flat array, you could think that the parent of index 4 would be 2, but looking closer at the visual example we see that it is in fact index 1 that is the parent for index 3 and 4.

---

## The Heap

### The max-heap property

A **heap** is a complete binary tree that satisfies one additional invariant called the heap property. For a **max-heap**:

> Every node's value must be greater than or equal to the values of both its children.

```
Valid max-heap:              Invalid max-heap:
        90                          90
       /  \                        /  \
      75   80                     75   80
     / \  / \                    / \  / \
   55  60 70 65                55  60 70 82
                                           ^
                            82 > 80: parent-child violation
```

The heap property only constrains parent-child relationships. It says nothing about siblings or about nodes at the same level. A heap is not a sorted structure - siblings can be in any order relative to each other.

The critical consequence of the max-heap property: **the maximum element is always at index 0**. It must be, because it is larger than both its children, which are larger than their children, and so on down to the leaves.

A **min-heap** uses the opposite invariant: every parent is less than or equal to both children, so the minimum is always at index 0.

### Sift-down (heapify)

The fundamental operation for maintaining the heap property is called **sift-down**. It takes an index where the heap property may be violated and restores it by pushing the element downward until it is in the right place.

```cpp
void siftDown(std::vector<int>& arr, int n, int i)
{
    while (true)
    {
        int largest = i;
        int left    = 2 * i + 1;
        int right   = 2 * i + 2;

        if (left  < n && arr[left]  > arr[largest]) largest = left;
        if (right < n && arr[right] > arr[largest]) largest = right;

        if (largest == i) break;   // already in the right place

        std::swap(arr[i], arr[largest]);
        i = largest;               // follow the swap downward
    }
}
```

Starting at index `i`, find the largest of the node and its two children. If the node is already the largest, stop. Otherwise swap the node with its largest child and repeat at the child's position. Because the tree has height O(log n), this loop runs at most O(log n) times. Total cost: **O(log n)** per sift-down call.

### Building a heap from an arbitrary array

Given an unsorted array, we can turn it into a valid max-heap in O(n) time by calling sift-down on every non-leaf node, working from right to left. Leaf nodes have no children, so sifting down a leaf does nothing. The last non-leaf node is always at index `n/2 - 1`.

```cpp
void buildHeap(std::vector<int>& arr)
{
    int n = arr.size();
    for (int i = n / 2 - 1; i >= 0; i--)
        siftDown(arr, n, i);
}
```

This runs in O(n) despite calling an O(log n) function n/2 times. Most nodes are near the bottom of the tree and their sift-down traversals are very short. The result is a linear build time. You do not need to memorise the proof, but remember the result: **heap construction is O(n)**, not O(n log n).

---

## Heap Sort

### The two phases

Heap sort operates in two distinct phases. 

**Phase 1 - Build the heap:**

Call `buildHeap()` on the array. After this, the array satisfies the max-heap property and the largest element is at index 0. The array is not sorted, but it is partially organised.

```
Before:  [3, 1, 4, 1, 5, 9, 2, 6]
After:   [9, 6, 4, 1, 5, 3, 2, 1]
          ^
          maximum confirmed at index 0
```

**Phase 2 - Extract the maximum repeatedly:**

The largest element is at index 0. Swap it with the last element in the unsorted region. That element is now in its final sorted position. Reduce the heap size by one, sift-down index 0 to restore the heap property, and repeat.

```
Heap: [9, 6, 4, 1, 5, 3, 2, 1]

Swap root with last unsorted element:
      [1, 6, 4, 1, 5, 3, 2, | 9]
                               ^ confirmed sorted

Sift-down index 0 over heap size 7:
      [6, 5, 4, 1, 1, 3, 2, | 9]

Swap root with last unsorted element:
      [2, 5, 4, 1, 1, 3, | 6, 9]
                            ^ confirmed sorted

Sift-down index 0 over heap size 6...
Continue until heap size is 1.
```

### Complexity

Phase 1 is O(n). Phase 2 performs n-1 extractions, each costing O(log n):

```
Phase 1:  O(n)
Phase 2:  (n-1) * O(log n)  =  O(n log n)
Total:    O(n log n)
```

This holds for best, average, and worst case. Heap sort has no degenerate inputs. A reversed array, a sorted array, an array of all equal values - all take O(n log n).

| Property | Value |
|---|---|
| Best case | O(n log n) |
| Average case | O(n log n) |
| Worst case | O(n log n) |
| Additional space | O(1) |
| Stable | No |

Heap sort uses O(1) additional space - it sorts entirely within the input array. It is not stable because the extraction phase can move equal elements past each other.

---

## The Priority Queue

### What is a priority queue?

A priority queue is a data structure that supports three operations:

- **Push**: add an element
- **Top**: inspect the highest-priority element without removing it
- **Pop**: remove and return the highest-priority element

Unlike a regular queue which is first-in-first-out, a priority queue always returns the element with the highest priority regardless of insertion order. A heap is the natural implementation. Push adds to the end and sifts up. Pop removes the root, moves the last element to the root, and sifts down. Both operations are O(log n).

```cpp
// Max-heap priority queue behaviour:
push(5) -> heap: [5]
push(2) -> heap: [5, 2]
push(8) -> heap: [8, 2, 5]       8 sifted up: swapped with 5 at index 0
push(1) -> heap: [8, 2, 5, 1]    1 has no parent larger, stays at index 3

pop()   -> remove root (8)
           move last element (1) to root: [1, 2, 5]
           sift-down: 1 vs children 2 and 5, swap with 5 (largest): [5, 2, 1]
           returns 8

pop()   -> remove root (5)
           move last element (1) to root: [1, 2]
           sift-down: 1 vs child 2, swap: [2, 1]
           returns 5
```

### Why this matters for pathfinding

A priority queue is the key data structure in both Dijkstra's algorithm and A*. Both algorithms explore a map by always expanding the most promising candidate next. To always retrieve the cheapest candidate efficiently, we store candidates in a priority queue ordered by cost.

Without a priority queue, finding the minimum-cost candidate requires scanning all candidates: O(n) per step. With a min-heap priority queue, retrieval is O(log n) per step. On a maze with thousands of nodes this is the difference between milliseconds and seconds.
