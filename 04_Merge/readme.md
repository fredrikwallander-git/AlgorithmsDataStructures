# 04 - Merge Sort, Quick Sort and Divide and Conquer

Next we will implement the final two sorting algorithms and learn what divide and conquer is.

---

## Divide and Conquer

### The strategy

Divide and conquer is a problem-solving pattern that appears throughout computer science. The idea is to break a problem into smaller subproblems, solve each subproblem independently, and combine the results. Applied recursively, this often reduces an O(n²) problem to O(n log n) by avoiding redundant work.

Three steps define every divide-and-conquer algorithm:

- **Divide**: split the input into smaller parts
- **Conquer**: solve each part, often by recursing on it
- **Combine**: merge the solved parts into the final answer

Both merge sort and quick sort follow this pattern, but they make very different choices about where the real work happens.

In merge sort the **combine** step does the work. Splitting is trivial (just find the midpoint), but merging two sorted halves requires careful element-by-element comparison.

In quick sort the **divide** step does the work. Choosing a pivot and partitioning the array around it is non-trivial, but once the pivot is in its correct position the two halves can be sorted independently with no combining step at all.

---

## Merge Sort

### The algorithm

Merge sort recursively splits the array in half until each sub-array is a single element (trivially sorted), then merges adjacent sorted sub-arrays back together.

```
[38, 27, 43, 3, 9, 82, 10]

Split:
[38, 27, 43]        [3, 9, 82, 10]

Split again:
[38]  [27, 43]      [3, 9]  [82, 10]

Split again:
[38]  [27] [43]     [3] [9]  [82] [10]

Merge pairs:
[27, 38]  [43]      [3, 9]  [10, 82]

Merge:
[27, 38, 43]        [3, 9, 10, 82]

Merge:
[3, 9, 10, 27, 38, 43, 82]
```

The merge step takes two sorted arrays and produces one sorted array by maintaining a pointer into each and always taking the smaller front element:

```cpp
// Merging [27, 38] and [43]:
// Compare 27 and 43 -> take 27
// Compare 38 and 43 -> take 38
// Nothing left in left half -> take 43
// Result: [27, 38, 43]
```

### Complexity

Each level of the recursion does O(n) total work across all merges at that level. There are O(log n) levels because we halve the array at each step. Total: O(n log n).

This is guaranteed regardless of input. A sorted array, a reversed array, all equal values - merge sort always takes O(n log n). There is no best or worst case distinction.

The cost is auxiliary space. The merge step cannot happen in-place cleanly - it writes into a separate buffer and copies back. This requires O(n) additional memory.

| Property | Value |
|---|---|
| Best case | O(n log n) |
| Average case | O(n log n) |
| Worst case | O(n log n) |
| Additional space | O(n) |
| Stable | Yes |

Merge sort is stable because when merging two halves, equal elements from the left half are always placed before equal elements from the right half. The left-before-right tie-breaking rule preserves original relative order.

### Bottom-up merge sort for animation

Recursive merge sort is elegant but harder to animate step-by-step.

Instead of splitting top-down, we start at the bottom and merge sub-arrays of increasing width: first width 1 (merge every pair of single elements), then width 2 (merge every pair of two-element sub-arrays), then width 4, and so on, doubling each pass.

```
Width 1: [38|27] [43|3] [9|82] [10|?]   -> [27,38] [3,43] [9,82] [10]
Width 2: [27,38 | 3,43]  [9,82 | 10]    -> [3,27,38,43]  [9,10,82]
Width 4: [3,27,38,43 | 9,10,82]         -> [3,9,10,27,38,43,82]
```

Each `Update()` tick performs one width-level merge of one pair of sub-arrays. The visual result is groups of bars being sorted in sync, with the groups doubling in size each pass.

---

## Quick Sort

### The algorithm

Quick sort selects a **pivot** element and **partitions** the array so that all elements smaller than the pivot end up to its left and all larger elements end up to its right. After partitioning, the pivot is in its final sorted position. Quick sort then recurses on the left and right sub-arrays independently.

```
[38, 27, 43, 3, 9, 82, 10]   pivot = 10 (last element)

Partition:
  i starts at -1
  j scans left to right
  when arr[j] <= pivot: i++, swap arr[i] and arr[j]

  j=0: 38 > 10, skip
  j=1: 27 > 10, skip
  j=2: 43 > 10, skip
  j=3:  3 <= 10, i=0, swap arr[0] and arr[3] -> [3, 27, 43, 38, 9, 82, 10]
  j=4:  9 <= 10, i=1, swap arr[1] and arr[4] -> [3, 9, 43, 38, 27, 82, 10]
  j=5: 82 > 10, skip
  Final swap: arr[i+1] with pivot   -> [3, 9, 10, 38, 27, 82, 43]
                       ^
                       10 is now in final position at index 2

Recurse left:  [3, 9]
Recurse right: [38, 27, 82, 43]
```

### Pivot selection

The choice of pivot determines quick sort's behaviour:

**Last element pivot**: simple to implement. Degrades to O(n²) on sorted or reverse-sorted input because the pivot is always the minimum or maximum, producing maximally unbalanced partitions.

**Random pivot**: swap a random element into the last position before partitioning. Expected O(n log n) on any input. No pathological worst case from sorted data.

**Median-of-three**: take the median of the first, middle, and last elements as the pivot. Good practical performance, handles sorted input well.

Exercise 1 demonstrates the degradation.

### Complexity

| Property | Value |
|---|---|
| Best case | O(n log n) |
| Average case | O(n log n) |
| Worst case | O(n²) |
| Additional space | O(log n) average (call stack) |
| Stable | No |

Quick sort is not stable. The partition step moves elements across large distances, potentially swapping equal elements past each other.

Despite the O(n²) worst case, quick sort is often the fastest sorting algorithm in practice on random input. It operates in-place (no auxiliary array), and its access pattern is cache-friendly compared to merge sort's auxiliary buffer writes.

---

## Full Comparison Table

| Algorithm | Best | Average | Worst | Space | Stable | Adaptive |
|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | No |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | No |

Q: A practical question worth discussing: which algorithm would you choose to sort a list of active game entities each frame, where the list changes only slightly between frames?

A: Insertion sort. Its O(n) best case and strong adaptivity make it ideal when the data arrives nearly sorted. No O(n log n) algorithm can match it on that specific input shape.