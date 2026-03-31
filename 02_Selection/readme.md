# 02 - Selection Sort, Insertion Sort and Stability

Now we cover two more O(n²) sorting algorithms, examine why one of them dramatically outperforms the others on certain inputs, and introduce the concept of stability in sorting.

---

## Selection Sort

### The idea

Selection sort divides the array into two regions: a sorted left region that grows one element at a time, and an unsorted right region that shrinks correspondingly. On each pass, it scans the entire unsorted region to find the minimum value, then swaps that minimum into the next position in the sorted region.

The defining characteristic of selection sort is that it always makes exactly one swap per pass, regardless of input. It finds the correct element first, then places it. Compare this to bubble sort which may make many swaps per pass while gradually nudging elements toward their destinations.

```
[64, 25, 12, 22, 11]

Pass 1: scan indices 0-4, minimum is 11 at index 4
        swap index 0 with index 4
        [11, 25, 12, 22, 64]
          ^ confirmed sorted

Pass 2: scan indices 1-4, minimum is 12 at index 2
        swap index 1 with index 2
        [11, 12, 25, 22, 64]
              ^ confirmed sorted

Pass 3: scan indices 2-4, minimum is 22 at index 3
        swap index 2 with index 3
        [11, 12, 22, 25, 64]
                   ^ confirmed sorted

Pass 4: scan indices 3-4, minimum is 25 at index 3
        already in position, no swap needed
        [11, 12, 22, 25, 64]
                        ^ confirmed sorted

Done.
```

### Complexity

The scan on pass `i` examines `n - i` elements. Summing across all passes:

```
(n-1) + (n-2) + (n-3) + ... + 1  =  n(n-1)/2
```

This is O(n²) comparisons, always. Unlike bubble sort with an early exit optimisation, selection sort has no best case. It must scan the full unsorted region on every pass because it cannot confirm the minimum until it has seen every candidate.

Swaps, however, are at most n-1, one per pass. This is O(n). In situations where write operations are significantly more expensive than reads, such as writing to flash storage, selection sort's low write count can make it the practical choice despite its quadratic comparison count.

---

## Insertion Sort

### The idea

Insertion sort maintains a sorted left region and grows it one element at a time. For each new element, it walks leftward through the sorted region, shifting elements right until it finds the correct insertion point.

The name comes directly from the operation: each unsorted element is inserted into its correct position within the already-sorted left region. In practice this is implemented as a sequence of swaps moving the element leftward one step at a time.

```
[64, 25, 12, 22, 11]
 ^ sorted region is just [64], trivially sorted

Take 25.
  swap 64 and 25: [25, 64, 12, 22, 11]
  25 is at index 0, nothing left to compare. Placed.
  sorted region: [25, 64]

Take 12.
  swap 64 and 12: [25, 12, 64, 22, 11]
  swap 25 and 12: [12, 25, 64, 22, 11]
  12 is at index 0, nothing left to compare. Placed.
  sorted region: [12, 25, 64]

Take 22.
  swap 64 and 22: [12, 25, 22, 64, 11]
  swap 25 and 22: [12, 22, 25, 64, 11]
  12 < 22, stop. Placed.
  sorted region: [12, 22, 25, 64]

Take 11.
  swap 64 and 11: [12, 22, 25, 11, 64]
  swap 25 and 11: [12, 22, 11, 25, 64]
  swap 22 and 11: [12, 11, 22, 25, 64]
  swap 12 and 11: [11, 12, 22, 25, 64]
  11 is at index 0, nothing left to compare. Placed.

Done: [11, 12, 22, 25, 64]
```

### Why insertion sort is adaptive

An algorithm is **adaptive** if it performs better on inputs that are already partially sorted. Insertion sort is strongly adaptive. On a fully sorted array it is O(n).

Here is why: if the array is already sorted, every element we pick up is already larger than the last element in the sorted region. The inner comparison check immediately finds that the left neighbour is smaller, and stops without performing any shifts.

```cpp
// On a sorted array, this condition is false immediately every time.
// One comparison per element, then we advance m_i. Never shifts.
if (m_bars.Get(m_j - 1) > m_bars.Get(m_j))
{
    // this block never executes on sorted input
}
```

On a nearly-sorted array the inner loop runs only a few steps per element rather than potentially n steps. In practice this makes insertion sort extremely competitive on data that changes gradually frame to frame, which is common in games. It is also why `std::sort` in many STL implementations uses insertion sort as a fallback for small sub-arrays inside a larger divide-and-conquer sort: once a sub-array is small enough, insertion sort's simplicity and adaptivity win.

### Complexity

- **Worst case**: O(n²) comparisons and shifts. Occurs on a reversed array where every element must travel all the way to position 0.
- **Best case**: O(n) comparisons, O(1) shifts. Occurs on an already-sorted array.
- **Average case**: O(n²) comparisons and shifts.

---

## Stability

### What stability means

A sorting algorithm is **stable** if elements with equal values maintain their original relative order after sorting.

Consider sorting a list of game scores where multiple players have the same score:

```
Before sort (by score):
  [(Alice, 100), (Bob, 200), (Carol, 100), (Dave, 150)]

After stable sort by score:
  [(Alice, 100), (Carol, 100), (Dave, 150), (Bob, 200)]
                                              ^ Alice still before Carol

After unstable sort by score:
  [(Carol, 100), (Alice, 100), (Dave, 150), (Bob, 200)]
                                              ^ order of equal entries not guaranteed
```

### Why stability matters

Stability is essential when sorting by multiple keys sequentially. A common pattern is to sort by a secondary key first, then sort by the primary key. If the second sort is stable, objects with the same primary key retain the ordering established by the first sort.

```
Sort players by name:   [(Alice,100), (Bob,200), (Carol,100), (Dave,150)]
Then stable sort by score: [(Alice,100), (Carol,100), (Dave,150), (Bob,200)]

Equal-score players are now in alphabetical order because the stable
sort preserved the name ordering for equal-score entries.
```

If the second sort is unstable, the alphabetical ordering within equal scores is lost.

### Stability of the algorithms covered

| Algorithm | Stable | Reason |
|---|---|---|
| Bubble sort | Yes | Only swaps adjacent elements when strictly out of order |
| Selection sort | No | The long-distance swap can leapfrog equal elements |
| Insertion sort | Yes | Only shifts an element left past elements strictly greater than it |

Selection sort's instability is a direct consequence of its swap strategy. When it finds the minimum and swaps it to the front of the unsorted region, that swap can jump over equal elements:

```
[3a, 3b, 1]     subscript shows original order, values are equal for 3a and 3b

Minimum is 1 at index 2. Swap index 0 with index 2.
[1, 3b, 3a]

3a and 3b are now in reversed relative order. Stability is broken.
```

---

## Comparing the Three O(n²) Algorithms

| Algorithm | Comparisons | Swaps/Shifts | Adaptive | Stable |
|---|---|---|---|---|
| Bubble | O(n²) | O(n²) | Yes, with early exit | Yes |
| Selection | O(n²) | O(n) | No | No |
| Insertion | O(n²) | O(n²) | Yes, strongly | Yes |

All three have the same asymptotic comparison complexity. In practice their behaviour diverges significantly on non-random inputs. Insertion sort is generally the most practical of the three: it handles nearly-sorted input well, it is stable, and it is simple to implement correctly. Selection sort's only advantage over the others is its low swap count. Bubble sort with early exit is the most intuitive to understand but the least useful in practice.
