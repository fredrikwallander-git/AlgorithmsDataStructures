# 01 - Algorithm Complexity, Arrays and Bubble Sort

Learning about algorithms, their complexity, arrays and bubble sorting as the first algorithm you will get to know.

At then end of this course you will be provided the individual assignment where you are tasked with creating a sorting visualizer and a maze simulator visualizing a traversal of enter to center goal.

---

## What is an Algorithm?

An algorithm is a finite sequence of well-defined instructions for solving a problem. 

In programming, every function you write is an algorithm. What separates a good algorithm from a bad one is rarely whether it produces the correct result, but rather how efficiently it does so as the problem grows larger.

In game development this distinction is not academic:

A game runs in a fixed-time loop. On a 60fps target you have roughly 16 milliseconds per frame to process input, update physics, run AI, and render the scene. 

An algorithm that handles 100 enemies without issue may consume that entire budget at 10,000. The question is never just "does this work?" but "does this scale, and does it scale acceptably for the sizes I will encounter?"

---

## Big-O Notation

### What does Big-O stand for?

Big-O notation comes from mathematics, specifically from the work of German mathematician Paul Bachmann and later Edmund Landau in the late 1800s. The **O** stands for **Ordnung**, the German word for "order" as in "order of magnitude". When we say an algorithm is O(n²) we are describing the order of growth of its runtime, not an exact measurement.

In English you will sometimes see it described as "order notation" or "asymptotic notation". Both refer to the same thing: a formal way of expressing how quickly a function grows as its input grows toward infinity.

### What Big-O actually measures

Big-O does not measure how fast your code runs in absolute time. It measures **how the runtime grows as the input size n grows**. This distinction matters because absolute speed depends on hardware, compiler optimisations, memory layout, and dozens of other factors outside the algorithm itself. The growth rate is a property of the algorithm alone.

Consider two algorithms: <br> 
* Algorithm A performs `100n` operations. 
* Algorithm B performs `n²` operations. 

At n=10, B is faster: 100 vs 100.<br> At n=200, A is faster: 20,000 vs 40,000.<br> At n=1000, A is much faster: 100,000 vs 1,000,000.

Past a certain threshold, the shape of the curve dominates everything else. That threshold is what Big-O describes.

### The O(f(n)) syntax

The expression `O(f(n))` means: as n grows, the runtime of this algorithm grows no faster than f(n), up to a constant factor. We write it as a function of n because n represents the size of the input, whether that is the number of elements in an array, the number of nodes in a graph, or the number of enemies in a scene.

When calculating Big-O:

- Drop constant multipliers. An algorithm doing `5n` operations is O(n), not O(5n).
- Keep only the dominant term. An algorithm doing `n² + 3n + 50` operations is O(n²), because at large n the quadratic term dwarfs everything else.

```cpp
// This loop is O(n) - it runs once per element
for (int i = 0; i < n; i++)
    process(arr[i]);

// This is O(n²) - for every element, we scan every element again
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        compare(arr[i], arr[j]);
```

### What is a logarithm?

Before looking at O(log n), we need to understand what a logarithm is.

A logarithm answers the question: **to what power must I raise a base number to get this result?**

```
log₂(8)  = 3   because 2³ = 8
log₂(16) = 4   because 2⁴ = 16
log₂(32) = 5   because 2⁵ = 32
```

Notice something important in those examples: every time the input doubles, the logarithm increases by only 1. Going from 16 to 32 (doubling the input) increases log₂ from 4 to 5. Going from 32 to 64 increases it from 5 to 6.

This property is what makes O(log n) algorithms so powerful. **Doubling the input adds only a single extra step.** A sorted array of one million elements requires at most 20 comparisons with binary search, because log₂(1,000,000) ≈ 20.

In computer science the base is almost always 2, because algorithms typically divide problems in half at each step. In Big-O notation we write O(log n) without specifying the base, because changing the base only multiplies the result by a constant, and constants are dropped in Big-O.

```
log₂(n)  =  log₁₀(n) / log₁₀(2)
```

The ratio between any two logarithm bases is a constant, so for Big-O purposes all logarithms are equivalent.

### The complexity classes

| Notation | Name | Doubling n does what to the work? |
|---|---|---|
| O(1) | Constant | Nothing |
| O(log n) | Logarithmic | Adds one step |
| O(n) | Linear | Doubles the work |
| O(n log n) | Log-linear | Slightly more than doubles |
| O(n²) | Quadratic | Quadruples the work |
| O(2ⁿ) | Exponential | Doubles for each additional element |

The "doubling n" column is the most useful intuition to carry with you. O(n²) means doubling your enemy count makes the algorithm four times slower. At n=1,000 an O(n²) algorithm does roughly one million operations. An O(n log n) algorithm does roughly ten thousand. At n=10,000 the gap is one hundred million versus one hundred and thirty thousand. That is the difference between a game that runs and a game that freezes.

### Best case, average case, worst case

Big-O typically describes the worst case, but the same algorithm behaves differently on different inputs.

- **Best case**: the most favourable possible input. Insertion sort on an already-sorted array is O(n).
- **Average case**: expected behaviour across all realistic inputs.
- **Worst case**: the most demanding possible input. This is what Big-O typically expresses.

```cpp
// Linear search - best case O(1), worst case O(n)
int find(int* arr, int n, int target)
{
    for (int i = 0; i < n; i++)
        if (arr[i] == target)
            return i;   // found immediately if target is first element
    return -1;          // not found - had to scan everything
}
```

For a game AI pathfinder, the worst case might be a completely blocked maze. For a sort, it might be a reverse-ordered list. Knowing these cases tells you whether an algorithm is safe in a given context. An algorithm that is fast on average but catastrophic on sorted input is dangerous if your data frequently arrives nearly sorted.

---

## Arrays and `std::vector`

### Memory layout and random access

An array is a contiguous block of memory. All elements sit directly adjacent to one another. To access the element at index `i`, the CPU computes:

```
address = base_address + (i * element_size)
```

No traversal, no searching. One arithmetic operation. This makes index access O(1) regardless of array size.

```cpp
int arr[100];
arr[0]  = 10;    // address = base
arr[50] = 20;    // address = base + (50 * 4)
arr[99] = 30;    // address = base + (99 * 4)
// All three take exactly the same time
```

This O(1) access is what makes arrays the foundation of almost every performance-sensitive data structure in games. A position lookup in a spatial grid, a frame in an animation track, a vertex in a mesh buffer - all rely on this property.

### `std::vector` and amortised growth

A raw C array has a fixed size. `std::vector` wraps a dynamic array that can grow at runtime while keeping the same contiguous memory layout.

When a `std::vector` runs out of capacity it allocates a new block (typically double the current size), copies all existing elements, and frees the old block. This reallocation is O(n) but happens exponentially rarely - at sizes 1, 2, 4, 8, 16, 32... The **amortised** cost per insertion averages to O(1).

```cpp
std::vector<int> v;
v.push_back(1);   // capacity: 1
v.push_back(2);   // capacity: 2, reallocate
v.push_back(3);   // capacity: 4, reallocate
v.push_back(4);   // fits
v.push_back(5);   // capacity: 8, reallocate
// Reallocations get rarer and rarer as the vector grows
```

Key operation costs:

- `v[i]` index access: O(1), same as raw array
- `v.push_back(x)`: O(1) amortised
- `v.insert(v.begin(), x)` insert at front: O(n), every element must shift right
- `v.erase(v.begin())` erase at front: O(n), every element must shift left

For sorting, we always work with index access and swaps. Both are O(1), which is why `std::vector<int>` is the right container for the upcoming project.

### Swapping elements

A swap exchanges two elements. With index access this is always O(1):

```cpp
void swap(std::vector<int>& arr, int a, int b)
{
    int temp = arr[a];
    arr[a]   = arr[b];
    arr[b]   = temp;
}
```

Three assignments, regardless of how large the array is. Sorting algorithms are largely characterised by how many comparisons they make and how many swaps they make. We will track both in the exercises today.

---

## Bubble Sort

### The algorithm

Bubble sort repeatedly steps through the array comparing adjacent pairs. If a pair is in the wrong order it swaps them. After each complete pass through the unsorted region, the largest remaining unsorted element has bubbled rightward into its final position.

```
Initial: [5, 3, 8, 1, 9, 2]

Pass 1:
  Compare 5, 3  -> swap   [3, 5, 8, 1, 9, 2]
  Compare 5, 8  -> no swap
  Compare 8, 1  -> swap   [3, 5, 1, 8, 9, 2]
  Compare 8, 9  -> no swap
  Compare 9, 2  -> swap   [3, 5, 1, 8, 2, 9]
                                           ^ confirmed sorted

Pass 2:
  Compare 3, 5  -> no swap
  Compare 5, 1  -> swap   [3, 1, 5, 8, 2, 9]
  Compare 5, 8  -> no swap
  Compare 8, 2  -> swap   [3, 1, 5, 2, 8, 9]
                                       ^ confirmed sorted
...
```

After each pass, one more element locks into its final position from the right. The sorted region grows pass by pass until the entire array is confirmed.

### Complexity analysis

The outer loop runs n-1 times. The inner loop shrinks by one on each pass:

```
Pass 1:  n-1 comparisons
Pass 2:  n-2 comparisons
Pass 3:  n-3 comparisons
...
Pass n-1: 1 comparison

Total: (n-1) + (n-2) + ... + 1 = n(n-1)/2
```

`n(n-1)/2` simplifies to O(n²). For n=100 that is roughly 5,000 comparisons. For n=1,000 it is 500,000. For n=10,000 it is 50,000,000.

The number of swaps depends on the input. A reversed array swaps on nearly every comparison. A nearly-sorted array makes very few. But comparisons happen regardless, so the comparison count is always quadratic.

The naive implementation has the same complexity in its best case as its worst case: O(n²). Even on a fully sorted array it runs every comparison. This is what Exercise 1 addresses.

### Why we implement this first

Bubble sort is not a practical algorithm. It is slower than insertion sort on nearly every input, and insertion sort is itself outclassed by merge and quick sort. We implement it first because:

- The logic is simple enough to build in one session, letting us focus on the step-based model rather than algorithm complexity
- The O(n²) cost becomes viscerally visible in a visualizer at modest array sizes
- Having seen what quadratic growth looks like, every faster algorithm we implement will feel like a genuine improvement rather than just a better number in a table
