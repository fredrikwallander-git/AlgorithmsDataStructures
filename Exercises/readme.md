# Exercises - Algorithms and Data Structures

All exercises in this course use a single console project. Each day adds new exercises to the same `main.cpp`. Comment out completed exercises rather than deleting them so you can refer back to earlier work.

The project has no dependencies beyond the C++ standard library.

At the bottom of this file you will find the `main.cpp` entry point that wires everything together.

---

## Day 01 - Big-O and Bubble Sort

### Exercise 1 - Complexity from code

Determine the Big-O time complexity of each function below. Each function has a comment asking you to fill in the answer, then the program prints whether your answer matches the expected result.

Read each function, count the loops and their ranges, then fill in the `answer` string before running.

How to calculate the number of iterations for binary search:

Each iteration halves the search space. Starting from n elements:
```
After 1 iteration: n/2 remain
After 2 iterations: n/4 remain
After k iterations: n / 2^k remain
```
The search stops when 1 element remains, so we solve for k: `n / 2^k = 1` -> `2^k = n` -> `k = log2(n)`.

For n = 1024: count the powers of 2: 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024. That is 10 steps, so log2(1024) = 10.

For n = 1048576: notice 1048576 = 1024 * 1024 = 2^10 * 2^10 = 2^20. Therefore log2(1048576) = 20.

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <cmath>

void check(const std::string& label, const std::string& expected, const std::string& answer)
{
    bool correct = (answer == expected);
    std::cout << (correct ? "[PASS] " : "[FAIL] ")
              << label
              << "  ->  your answer: O(" << answer << ")"
              << (correct ? "" : "  expected: O(" + expected + ")")
              << "\n";
}

int funcA(const std::vector<int>& arr)
{
    int sum = 0;
    for (int x : arr)
        sum += x;
    return sum;
}

bool funcB(const std::vector<int>& arr)
{
    for (int i = 0; i < (int)arr.size(); i++)
        for (int j = i + 1; j < (int)arr.size(); j++)
            if (arr[i] == arr[j]) return true;
    return false;
}

int funcC(const std::vector<int>& sorted, int target)
{
    int low = 0, high = (int)sorted.size() - 1;
    while (low <= high)
    {
        int mid = (low + high) / 2;
        if      (sorted[mid] == target) return mid;
        else if (sorted[mid] <  target) low  = mid + 1;
        else                            high = mid - 1;
    }
    return -1;
}

void funcD(int n)
{
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            for (int k = 0; k < n; k++)
                (void)(i + j + k);
}

void funcE(const std::vector<int>& arr)
{
    for (int i = 0; i < (int)arr.size(); i++)
        for (int j = 0; j < 100; j++)
            (void)(arr[i] + j);
}

void day01_exercise1()
{
    std::cout << "=== Day 01 Exercise 1 - Complexity analysis ===\n";

    // Replace "?" with your answer. Valid answers: 1, log n, n, n log n, n^2, n^3
    check("funcA - single loop over array",       "n",     "?");
    check("funcB - nested loop, j starts at i+1", "n^2",   "?");
    check("funcC - binary search",                "log n", "?");
    check("funcD - triple nested loop",           "n^3",   "?");
    check("funcE - outer n, inner always 100",    "n",     "?");

    std::cout << "\n";

    // For funcC on a sorted array of 1024 elements: log2(1024) = 10
    int maxIterations1024 = 0;  // fill this in
    std::cout << "funcC on 1024 elements, max iterations: " << maxIterations1024
              << "  (expected: " << (int)std::ceil(std::log2(1024)) << ")\n";

    // For funcC on a sorted array of 1048576 elements: 1048576 = 2^20, so log2 = 20
    int maxIterations1M = 0;    // fill this in
    std::cout << "funcC on 1048576 elements, max iterations: " << maxIterations1M
              << "  (expected: " << (int)std::ceil(std::log2(1048576)) << ")\n\n";
}
```

### Exercise 2 - Bubble sort trace and counter

Implement bubble sort with a comparison and swap counter. Run it on the provided test arrays and verify your counts match the theoretical O(n²) prediction.

```cpp
#include <vector>
#include <iostream>

struct SortResult
{
    std::vector<int> sorted;
    int comparisons;
    int swaps;
};

SortResult bubbleSortCounted(std::vector<int> arr)
{
    // TODO: implement bubble sort here.
    // Increment a comparison counter every time two elements are compared.
    // Increment a swap counter every time two elements are swapped.
    // Add a bool 'swapped' flag for early exit: if a full pass completes
    // with no swaps, the array is already sorted - stop early.

    int comparisons = 0;
    int swaps       = 0;

    // your implementation here

    return { arr, comparisons, swaps };
}

void day01_exercise2()
{
    std::cout << "=== Day 01 Exercise 2 - Bubble sort trace ===\n";

    std::vector<int> arr1 = { 4, 2, 7, 1, 5 };
    SortResult r1 = bubbleSortCounted(arr1);

    std::cout << "Input:  4 2 7 1 5\n";
    std::cout << "Output: ";
    for (int x : r1.sorted) std::cout << x << " ";
    std::cout << "\n";
    std::cout << "Comparisons: " << r1.comparisons
              << "  (expected: " << (5 * 4 / 2) << " max)\n";
    std::cout << "Swaps:       " << r1.swaps << "\n\n";

    std::vector<int> arr30, arr60, arr120;
    for (int i = 30; i >= 1; i--) arr30.push_back(i);
    for (int i = 60; i >= 1; i--) arr60.push_back(i);
    for (int i = 120; i >= 1; i--) arr120.push_back(i);

    SortResult r30  = bubbleSortCounted(arr30);
    SortResult r60  = bubbleSortCounted(arr60);
    SortResult r120 = bubbleSortCounted(arr120);

    std::cout << "Scaling test (reversed arrays, worst case):\n";
    std::cout << "n=30:  " << r30.comparisons  << " comparisons\n";
    std::cout << "n=60:  " << r60.comparisons  << " comparisons  ratio vs n=30: "
              << (float)r60.comparisons / r30.comparisons << "\n";
    std::cout << "n=120: " << r120.comparisons << " comparisons  ratio vs n=60: "
              << (float)r120.comparisons / r60.comparisons << "\n";
    std::cout << "Expected ratio: ~4.0 (O(n^2) means doubling n quadruples work)\n\n";

    std::vector<int> sorted30;
    for (int i = 1; i <= 30; i++) sorted30.push_back(i);
    SortResult rSorted = bubbleSortCounted(sorted30);
    std::cout << "Early exit test (already sorted, n=30):\n";
    std::cout << "Comparisons: " << rSorted.comparisons
              << "  (with early exit: 29, without: " << (30 * 29 / 2) << ")\n\n";
}
```

---

## Day 02 - Selection Sort, Insertion Sort and Stability

### Exercise 1 - Implement and compare both algorithms

```cpp
#include <vector>
#include <iostream>
#include <string>

struct SortResult
{
    std::vector<int> sorted;
    int comparisons;
    int swaps;
};

SortResult selectionSortCounted(std::vector<int> arr)
{
    // TODO: implement selection sort.
    // Count comparisons (every time two elements are compared during the scan).
    // Count swaps (once per pass when the minimum is moved into position).
    int comparisons = 0, swaps = 0;

    // your implementation here

    return { arr, comparisons, swaps };
}

SortResult insertionSortCounted(std::vector<int> arr)
{
    // TODO: implement insertion sort.
    // Count comparisons (every time arr[j-1] is compared against arr[j]).
    // Count shifts (every time an element is moved one position left).
    int comparisons = 0, shifts = 0;

    // your implementation here

    return { arr, comparisons, shifts };
}

void printResult(const std::string& label, const SortResult& r, const std::string& metric2)
{
    std::cout << label << "\n";
    std::cout << "  Sorted:      ";
    for (int x : r.sorted) std::cout << x << " ";
    std::cout << "\n";
    std::cout << "  Comparisons: " << r.comparisons << "\n";
    std::cout << "  " << metric2 << ":      " << r.swaps << "\n";
}

void day02_exercise1()
{
    std::cout << "=== Day 02 Exercise 1 - Selection vs Insertion sort ===\n\n";

    std::vector<int> arr = { 5, 2, 8, 1, 9, 3 };

    SortResult rs = selectionSortCounted(arr);
    SortResult ri = insertionSortCounted(arr);

    printResult("Selection sort:", rs, "Swaps   ");
    std::cout << "\n";
    printResult("Insertion sort:", ri, "Shifts  ");
    std::cout << "\n";

    std::vector<int> nearlySorted = { 1, 2, 3, 5, 4, 6, 7, 8, 9, 10 };
    SortResult rsNear = selectionSortCounted(nearlySorted);
    SortResult riNear = insertionSortCounted(nearlySorted);

    std::cout << "Nearly-sorted input (one swap away from sorted):\n";
    std::cout << "  Selection comparisons: " << rsNear.comparisons
              << "  (same as random: ~" << (10*9/2) << " - not adaptive)\n";
    std::cout << "  Insertion comparisons: " << riNear.comparisons
              << "  (much lower - adaptive)\n\n";

    std::vector<int> alreadySorted = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
    SortResult rsSort = selectionSortCounted(alreadySorted);
    SortResult riSort = insertionSortCounted(alreadySorted);

    std::cout << "Already-sorted input (n=10):\n";
    std::cout << "  Selection comparisons: " << rsSort.comparisons
              << "  expected: " << (10*9/2) << "  (not adaptive)\n";
    std::cout << "  Insertion comparisons: " << riSort.comparisons
              << "  expected: 9  (adaptive - O(n) best case)\n\n";
}
```

### Exercise 2 - Stability demonstration

```cpp
#include <vector>
#include <iostream>
#include <string>

struct Pair
{
    int  key;
    char label;
};

void printPairs(const std::vector<Pair>& v)
{
    for (const auto& p : v)
        std::cout << "(" << p.key << "," << p.label << ") ";
    std::cout << "\n";
}

std::vector<Pair> stableBubbleSort(std::vector<Pair> arr)
{
    // TODO: implement bubble sort on Pair, comparing by key only.
    // Only swap when arr[j].key > arr[j+1].key (strictly greater, not >=).
    // This preserves equal elements' original order.

    // your implementation here

    return arr;
}

std::vector<Pair> unstableSelectionSort(std::vector<Pair> arr)
{
    // TODO: implement selection sort on Pair, comparing by key only.
    // Find the minimum key in the unsorted region and swap it to the front.

    // your implementation here

    return arr;
}

void day02_exercise2()
{
    std::cout << "=== Day 02 Exercise 2 - Stability ===\n\n";

    std::vector<Pair> input = { {3,'A'}, {1,'B'}, {3,'C'}, {2,'D'}, {1,'E'} };

    std::cout << "Input:                ";
    printPairs(input);

    std::vector<Pair> bubble    = stableBubbleSort(input);
    std::vector<Pair> selection = unstableSelectionSort(input);

    std::cout << "Bubble (stable):      ";
    printPairs(bubble);

    std::cout << "Selection (unstable): ";
    printPairs(selection);

    bool bubbleStable = true;
    int bPos1 = -1, ePos1 = -1, aPos3 = -1, cPos3 = -1;
    for (int i = 0; i < (int)bubble.size(); i++)
    {
        if (bubble[i].key == 1 && bubble[i].label == 'B') bPos1 = i;
        if (bubble[i].key == 1 && bubble[i].label == 'E') ePos1 = i;
        if (bubble[i].key == 3 && bubble[i].label == 'A') aPos3 = i;
        if (bubble[i].key == 3 && bubble[i].label == 'C') cPos3 = i;
    }
    if (bPos1 > ePos1 || aPos3 > cPos3) bubbleStable = false;

    int sBPos1 = -1, sEPos1 = -1, sAPos3 = -1, sCPos3 = -1;
    for (int i = 0; i < (int)selection.size(); i++)
    {
        if (selection[i].key == 1 && selection[i].label == 'B') sBPos1 = i;
        if (selection[i].key == 1 && selection[i].label == 'E') sEPos1 = i;
        if (selection[i].key == 3 && selection[i].label == 'A') sAPos3 = i;
        if (selection[i].key == 3 && selection[i].label == 'C') sCPos3 = i;
    }
    bool selectionStable = (sBPos1 < sEPos1) && (sAPos3 < sCPos3);

    std::cout << "\nBubble sort stable:    "
              << (bubbleStable ? "YES [PASS]" : "NO [FAIL]") << "\n";
    std::cout << "Selection sort stable: "
              << (selectionStable ? "YES (unexpected)" : "NO [PASS - expected unstable]") << "\n\n";
}
```

---

## Day 03 - Heaps and Priority Queue

### Exercise 1 - Heap property verification

```cpp
#include <vector>
#include <iostream>
#include <string>

bool isMaxHeap(const std::vector<int>& arr)
{
    // TODO: check every non-leaf node.
    // For each node at index i, verify:
    //   - left child  (2*i+1) is within bounds and arr[i] >= arr[2*i+1]
    //   - right child (2*i+2) is within bounds and arr[i] >= arr[2*i+2]
    // Return false as soon as any violation is found.

    // your implementation here

    return true; // placeholder
}

void printHeapInfo(const std::string& label, const std::vector<int>& arr)
{
    std::cout << label << ": ";
    for (int x : arr) std::cout << x << " ";
    bool valid = isMaxHeap(arr);
    std::cout << "  -> " << (valid ? "[VALID max-heap]" : "[INVALID - violation found]") << "\n";

    if ((int)arr.size() > 2)
    {
        int i = 2;
        std::cout << "  Index 2 value: " << arr[i];
        if (2*i+1 < (int)arr.size()) std::cout << "  left child (idx " << 2*i+1 << "): " << arr[2*i+1];
        if (2*i+2 < (int)arr.size()) std::cout << "  right child (idx " << 2*i+2 << "): " << arr[2*i+2];
        std::cout << "  parent (idx " << (i-1)/2 << "): " << arr[(i-1)/2] << "\n";
    }
    std::cout << "\n";
}

void day03_exercise1()
{
    std::cout << "=== Day 03 Exercise 1 - Heap property verification ===\n\n";

    printHeapInfo("Array A", { 90, 75, 80, 55, 60, 70, 65 });
    printHeapInfo("Array B", { 50, 30, 40, 20, 35, 10, 45 });
    printHeapInfo("Array C", { 100, 80, 90, 70, 75, 85, 60 });
    printHeapInfo("Array D", { 10, 9, 8, 7, 6, 5, 4, 3, 2, 1 });
}
```

### Exercise 2 - Manual heap sort trace

```cpp
#include <vector>
#include <iostream>
#include <cmath>

struct HeapSortTrace
{
    std::vector<int> result;
    int comparisons;
    int buildPhaseComparisons;
    int extractPhaseComparisons;
};

void siftDown(std::vector<int>& arr, int n, int i, int& comparisons)
{
    // TODO: implement sift-down with a comparison counter.
    // Find the largest of arr[i], arr[2*i+1], arr[2*i+2] (within bounds).
    // If i is not the largest, swap and continue down.
    // Increment comparisons for each element-vs-element comparison made.
    //
    // Note: n is passed explicitly because during the extract phase n shrinks
    // as sorted elements accumulate at the right end. arr.size() always returns
    // the full array length and would incorrectly include already-sorted elements.
}

HeapSortTrace heapSortCounted(std::vector<int> arr)
{
    int n = (int)arr.size();
    int buildComparisons   = 0;
    int extractComparisons = 0;

    for (int i = n / 2 - 1; i >= 0; i--)
        siftDown(arr, n, i, buildComparisons);

    for (int end = n - 1; end > 0; end--)
    {
        std::swap(arr[0], arr[end]);
        siftDown(arr, end, 0, extractComparisons);
    }

    return { arr, buildComparisons + extractComparisons,
             buildComparisons, extractComparisons };
}

void day03_exercise2()
{
    std::cout << "=== Day 03 Exercise 2 - Heap sort trace ===\n\n";

    std::vector<int> arr = { 4, 10, 3, 5, 1 };

    std::cout << "Input: ";
    for (int x : arr) std::cout << x << " ";
    std::cout << "\n\n";

    HeapSortTrace r = heapSortCounted(arr);

    std::cout << "Output: ";
    for (int x : r.result) std::cout << x << " ";
    std::cout << "\n\n";

    std::cout << "Build phase comparisons:   " << r.buildPhaseComparisons   << "\n";
    std::cout << "Extract phase comparisons: " << r.extractPhaseComparisons << "\n";
    std::cout << "Total comparisons:         " << r.comparisons             << "\n\n";

    int n = (int)arr.size();
    std::cout << "Theoretical O(n log n) for n=" << n
              << ": ~" << (int)(n * std::log2(n)) << "\n";
    std::cout << "Note: for small n, O(n log n) is an asymptotic bound.\n"
              << "Actual count may differ but should be in the same order.\n\n";

    std::cout << "Scaling test:\n";
    for (int sz : { 100, 1000, 10000 })
    {
        std::vector<int> v(sz);
        for (int i = 0; i < sz; i++) v[i] = (sz - i) % 97 * 13 + i % 31;
        HeapSortTrace sr = heapSortCounted(v);
        std::cout << "  n=" << sz << "  comparisons=" << sr.comparisons
                  << "  n*log2(n)=" << (int)(sz * std::log2(sz)) << "\n";
    }
    std::cout << "\n";
}
```

---

## Day 04 - Merge Sort and Quick Sort

### Exercise 1 - Quick sort worst case

```cpp
#include <vector>
#include <iostream>
#include <cmath>

int partitionCounted(std::vector<int>& arr, int low, int high, int& comparisons)
{
    // TODO: implement Lomuto partition using arr[high] as pivot.
    // Increment comparisons for each arr[j] <= pivot check.
    // Return the final pivot index.
    return low; // placeholder
}

void quickSortCounted(std::vector<int>& arr, int low, int high, int& comparisons)
{
    if (low < high)
    {
        int pivot = partitionCounted(arr, low, high, comparisons);
        quickSortCounted(arr, low, pivot - 1, comparisons);
        quickSortCounted(arr, pivot + 1, high, comparisons);
    }
}

void day04_exercise1()
{
    std::cout << "=== Day 04 Exercise 1 - Quick sort worst case ===\n\n";

    int n = 20;

    std::vector<int> sorted(n), reversed(n), random(n);
    for (int i = 0; i < n; i++) sorted[i]   = i + 1;
    for (int i = 0; i < n; i++) reversed[i] = n - i;
    for (int i = 0; i < n; i++) random[i]   = (i * 7 + 3) % n + 1;

    int cSorted = 0, cReversed = 0, cRandom = 0;
    auto s1 = sorted;   quickSortCounted(s1, 0, n-1, cSorted);
    auto s2 = reversed; quickSortCounted(s2, 0, n-1, cReversed);
    auto s3 = random;   quickSortCounted(s3, 0, n-1, cRandom);

    double avgCase   = n * std::log2(n);
    double worstCase = (double)n * (n - 1) / 2;

    std::cout << "n = " << n << "\n";
    std::cout << "Sorted input:   " << cSorted   << " comparisons\n";
    std::cout << "Reversed input: " << cReversed << " comparisons\n";
    std::cout << "Random input:   " << cRandom   << " comparisons\n\n";
    std::cout << "Theoretical O(n^2) worst case:    ~" << (int)worstCase << "\n";
    std::cout << "Theoretical O(n log n) average:   ~" << (int)avgCase   << "\n\n";

    // TODO: add a middle-element pivot version.
    // Before calling partition, swap arr[(low+high)/2] with arr[high].
    // Re-run on sorted input and compare the comparison count.
    std::cout << "TODO: implement middle-element pivot and compare counts.\n\n";
}
```

### Exercise 2 - Merge sort auxiliary space

```cpp
#include <vector>
#include <iostream>
#include <cmath>
#include <string>

int mergeSortCounted(std::vector<int>& arr, int left, int right,
                     std::vector<int>& aux, int& comparisons)
{
    if (left >= right) return 0;

    int mid = (left + right) / 2;
    mergeSortCounted(arr, left,    mid,   aux, comparisons);
    mergeSortCounted(arr, mid + 1, right, aux, comparisons);

    int i = left, j = mid + 1, k = left;
    while (i <= mid && j <= right)
    {
        comparisons++;
        if (arr[i] <= arr[j]) aux[k++] = arr[i++];
        else                  aux[k++] = arr[j++];
    }
    while (i <= mid)   aux[k++] = arr[i++];
    while (j <= right) aux[k++] = arr[j++];
    for (int x = left; x <= right; x++) arr[x] = aux[x];

    return comparisons;
}

void day04_exercise2()
{
    std::cout << "=== Day 04 Exercise 2 - Merge sort and auxiliary space ===\n\n";

    for (int n : { 10, 100, 1000, 10000 })
    {
        std::vector<int> arr(n);
        for (int i = 0; i < n; i++) arr[i] = n - i;

        std::vector<int> aux(n);
        int comparisons = 0;
        mergeSortCounted(arr, 0, n - 1, aux, comparisons);

        std::cout << "n=" << n
                  << "  comparisons=" << comparisons
                  << "  n*log2(n)=" << (int)(n * std::log2(n))
                  << "  auxiliary elements=" << n << "\n";
    }

    std::cout << "\nConclusion: auxiliary buffer is always n elements regardless of input.\n";
    std::cout << "This confirms O(n) space complexity for merge sort.\n\n";

    std::string answer = "?"; // replace with: "heap sort"
    std::cout << "Best O(1)-space O(n log n) algorithm: " << answer << "\n";
    std::cout << (answer == "heap sort" ? "[PASS]" : "[FAIL] expected: heap sort") << "\n\n";
}
```

---

## Day 05 - Graph Properties and Adjacency

### Exercise 1 - Graph property identification

```cpp
#include <iostream>
#include <string>

struct GraphProperties
{
    bool directed;
    bool weighted;
    bool hasCycles;
    std::string justification;
};

void printProperties(const std::string& system, const GraphProperties& p)
{
    std::cout << system << "\n";
    std::cout << "  Directed:  " << (p.directed  ? "yes" : "no") << "\n";
    std::cout << "  Weighted:  " << (p.weighted  ? "yes" : "no") << "\n";
    std::cout << "  Cycles:    " << (p.hasCycles ? "yes" : "no") << "\n";
    std::cout << "  Reason:    " << p.justification << "\n\n";
}

void day05_exercise1()
{
    std::cout << "=== Day 05 Exercise 1 - Graph property identification ===\n\n";

    // Fill in each struct with your answers.
    // directed:  true if edges have a direction (A->B does not imply B->A)
    // weighted:  true if edges have different costs
    // hasCycles: true if a path can return to its starting node

    GraphProperties tileGrid =
    {
        false, false, true,
        "Symmetric movement, equal cost, looping paths possible"
    };

    GraphProperties navMesh =
    {
        // TODO: fill in for a navigation mesh where some areas are slower
        false, false, false, "?"
    };

    GraphProperties dialogueTree =
    {
        // TODO: fill in for a branching dialogue where choices are one-way
        false, false, false, "?"
    };

    GraphProperties skillTree =
    {
        // TODO: fill in for a skill tree where prerequisites flow one direction
        false, false, false, "?"
    };

    GraphProperties roadNetwork =
    {
        // TODO: fill in for a road network with one-way streets and varying travel times
        false, false, false, "?"
    };

    printProperties("Tile grid (uniform terrain)",          tileGrid);
    printProperties("Navigation mesh (varied terrain)",     navMesh);
    printProperties("Dialogue tree (branching choices)",    dialogueTree);
    printProperties("Skill tree (unlock prerequisites)",    skillTree);
    printProperties("Road network (one-way, speed limits)", roadNetwork);
}
```

### Exercise 2 - Adjacency list graph

```cpp
#include <iostream>
#include <unordered_map>
#include <vector>
#include <algorithm>
#include <string>

class Graph
{
public:
    // TODO: implement AddEdge(int a, int b).
    // Add b to a's neighbour list and a to b's neighbour list (undirected).
    // Do not add duplicate edges.
    void AddEdge(int a, int b)
    {
        // your implementation here
    }

    // TODO: implement Degree(int node).
    // Return the number of neighbours node has.
    int Degree(int node) const
    {
        // your implementation here
        return 0;
    }

    // TODO: implement AreAdjacent(int a, int b).
    // Return true if b is in a's neighbour list.
    bool AreAdjacent(int a, int b) const
    {
        // your implementation here
        return false;
    }

    // TODO: implement EdgeCount().
    // Return total number of unique edges.
    // Each undirected edge appears in two adjacency lists - divide by 2.
    int EdgeCount() const
    {
        // your implementation here
        return 0;
    }

    const std::vector<int>& Neighbours(int node) const
    {
        static std::vector<int> empty;
        auto it = m_adj.find(node);
        return it != m_adj.end() ? it->second : empty;
    }

private:
    std::unordered_map<int, std::vector<int>> m_adj;
};

void check(const std::string& label, bool result, bool expected)
{
    std::cout << (result == expected ? "[PASS] " : "[FAIL] ") << label << "\n";
}

void day05_exercise2()
{
    std::cout << "=== Day 05 Exercise 2 - Adjacency list graph ===\n\n";

    Graph g;
    g.AddEdge(0, 1);
    g.AddEdge(0, 2);
    g.AddEdge(1, 3);
    g.AddEdge(1, 4);
    g.AddEdge(2, 4);
    g.AddEdge(3, 5);
    g.AddEdge(4, 5);

    check("Node 0 degree is 2", g.Degree(0) == 2, true);
    check("Node 1 degree is 3", g.Degree(1) == 3, true);
    check("Node 4 degree is 3", g.Degree(4) == 3, true);
    check("Node 5 degree is 2", g.Degree(5) == 2, true);

    check("0 and 1 are adjacent",     g.AreAdjacent(0, 1), true);
    check("0 and 5 are not adjacent", g.AreAdjacent(0, 5), false);
    check("3 and 4 are not adjacent", g.AreAdjacent(3, 4), false);
    check("4 and 5 are adjacent",     g.AreAdjacent(4, 5), true);

    check("Total edges is 7", g.EdgeCount() == 7, true);

    std::cout << "\nNeighbour lists:\n";
    for (int i = 0; i <= 5; i++)
    {
        std::cout << "  Node " << i << ": ";
        for (int n : g.Neighbours(i)) std::cout << n << " ";
        std::cout << "\n";
    }
    std::cout << "\n";
}
```

---

## Day 06 - BFS and DFS

### Exercise 1 - BFS and DFS step count comparison

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <stack>
#include <unordered_map>
#include <unordered_set>
#include <algorithm>
#include <string>

using Graph = std::unordered_map<int, std::vector<int>>;

struct SearchResult
{
    std::vector<int> path;
    int              nodesVisited;
};

void printPath(const std::vector<int>& path)
{
    for (int i = 0; i < (int)path.size(); i++)
        std::cout << path[i] << (i < (int)path.size()-1 ? " -> " : "");
    std::cout << "\n";
}

// TODO: implement BFS.
// Use std::queue<int>. Mark visited when enqueued (not when dequeued).
// cameFrom[start] = start as sentinel.
// Increment nodesVisited each time a node is dequeued and processed.
SearchResult bfs(const Graph& graph, int start, int goal)
{
    SearchResult result;
    result.nodesVisited = 0;
    // your implementation here
    return result;
}

// TODO: implement DFS.
// Use std::stack<int>. Check visited on POP, not on push.
// Increment nodesVisited each time a node is popped and confirmed unvisited.
SearchResult dfs(const Graph& graph, int start, int goal)
{
    SearchResult result;
    result.nodesVisited = 0;
    // your implementation here
    return result;
}

void day06_exercise1()
{
    std::cout << "=== Day 06 Exercise 1 - BFS vs DFS step count ===\n\n";

    Graph graph;
    graph[0]  = { 1, 2, 3 };
    graph[1]  = { 0, 4 };
    graph[2]  = { 0, 5 };
    graph[3]  = { 0, 6 };
    graph[4]  = { 1, 7 };
    graph[5]  = { 2, 8 };
    graph[6]  = { 3, 9 };
    graph[7]  = { 4, 10 };
    graph[8]  = { 5, 10 };
    graph[9]  = { 6, 10 };
    graph[10] = { 7, 8, 9 };

    SearchResult bfsR = bfs(graph, 0, 10);
    SearchResult dfsR = dfs(graph, 0, 10);

    std::cout << "BFS:\n";
    std::cout << "  Nodes visited: " << bfsR.nodesVisited << "\n";
    std::cout << "  Path length:   " << bfsR.path.size() << " nodes\n";
    std::cout << "  Path: "; printPath(bfsR.path);

    std::cout << "\nDFS:\n";
    std::cout << "  Nodes visited: " << dfsR.nodesVisited << "\n";
    std::cout << "  Path length:   " << dfsR.path.size() << " nodes\n";
    std::cout << "  Path: "; printPath(dfsR.path);

    std::cout << "\nBFS path is shortest or equal length: "
              << (bfsR.path.size() <= dfsR.path.size() ? "[PASS]" : "[FAIL]") << "\n\n";
}
```

### Exercise 2 - Shortest path verification by brute force

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <algorithm>
#include <limits>

using Graph = std::unordered_map<int, std::vector<int>>;

// TODO: recursive DFS with backtracking.
// Add current to path and visited.
// If current == goal, store a copy of path in allPaths.
// Otherwise recurse on each unvisited neighbour.
// Backtrack: remove current from path and visited before returning.
void findAllPaths(const Graph& graph, int current, int goal,
                  std::vector<int>& path,
                  std::unordered_set<int>& visited,
                  std::vector<std::vector<int>>& allPaths)
{
    // your implementation here
}

void day06_exercise2()
{
    std::cout << "=== Day 06 Exercise 2 - Shortest path verification ===\n\n";

    Graph graph;
    graph[0]  = { 1, 2, 3 };
    graph[1]  = { 0, 4 };
    graph[2]  = { 0, 5 };
    graph[3]  = { 0, 6 };
    graph[4]  = { 1, 7 };
    graph[5]  = { 2, 8 };
    graph[6]  = { 3, 9 };
    graph[7]  = { 4, 10 };
    graph[8]  = { 5, 10 };
    graph[9]  = { 6, 10 };
    graph[10] = { 7, 8, 9 };

    std::vector<std::vector<int>> allPaths;
    std::vector<int> currentPath;
    std::unordered_set<int> visited;
    findAllPaths(graph, 0, 10, currentPath, visited, allPaths);

    int shortestLen = std::numeric_limits<int>::max();
    for (const auto& p : allPaths)
        shortestLen = std::min(shortestLen, (int)p.size());

    std::cout << "Brute force found " << allPaths.size() << " total paths\n";
    std::cout << "Shortest path length: " << shortestLen << " nodes\n\n";

    SearchResult bfsR = bfs(graph, 0, 10);
    std::cout << "BFS path length: " << bfsR.path.size() << " nodes\n";
    std::cout << "BFS matches shortest: "
              << ((int)bfsR.path.size() == shortestLen ? "[PASS]" : "[FAIL]") << "\n\n";

    std::vector<int> lengths;
    for (const auto& p : allPaths) lengths.push_back((int)p.size());
    std::sort(lengths.begin(), lengths.end());
    lengths.erase(std::unique(lengths.begin(), lengths.end()), lengths.end());

    std::cout << "Distinct path lengths: ";
    for (int l : lengths) std::cout << l << " ";
    std::cout << "\n\n";
}
```

---

## Day 07 - Dijkstra

### Exercise 1 - Dijkstra vs BFS on a weighted graph

The graph below has two paths from node 0 to node 5 with no direct connection between them:

- Path A (cheap, 3 hops): 0 --1-- 1 --1-- 2 --1-- 5, total cost 3
- Path B (expensive, 2 hops): 0 --8-- 3 --8-- 5, total cost 16

BFS picks Path B because it has fewer hops. Dijkstra picks Path A because it has lower total cost.

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <unordered_map>
#include <algorithm>
#include <limits>
#include <cstdio>

using WGraph = std::unordered_map<int, std::vector<std::pair<int,float>>>;

struct PathResult
{
    std::vector<int> path;
    float            totalCost;
    int              hops;
};

void printPathResult(const std::string& label, const PathResult& r)
{
    std::cout << label << "\n";
    std::cout << "  Path:  ";
    for (int i = 0; i < (int)r.path.size(); i++)
        std::cout << r.path[i] << (i < (int)r.path.size()-1 ? " -> " : "");
    std::cout << "\n";
    printf("  Hops:  %d\n", r.hops);
    printf("  Cost:  %.1f\n\n", r.totalCost);
}

// TODO: implement Dijkstra on a weighted graph.
// Use std::priority_queue with std::greater<std::pair<float,int>> for min-heap.
// Track costSoFar and cameFrom. Reconstruct path on goal found.
PathResult dijkstra(const WGraph& graph, int start, int goal)
{
    PathResult result;
    result.totalCost = 0.0f;
    result.hops      = 0;
    // your implementation here
    return result;
}

// TODO: implement BFS that ignores weights and finds the fewest-hop path.
// Also accumulate the actual edge costs along the path BFS found
// so we can compare true cost between the two algorithms.
PathResult bfsOnWeighted(const WGraph& graph, int start, int goal)
{
    PathResult result;
    result.totalCost = 0.0f;
    result.hops      = 0;
    // your implementation here
    return result;
}

void day07_exercise1()
{
    std::cout << "=== Day 07 Exercise 1 - Dijkstra vs BFS on weighted graph ===\n\n";

    // Path A (cheap, 3 hops):    0 --1-- 1 --1-- 2 --1-- 5   cost = 3
    // Path B (expensive, 2 hops): 0 --8-- 3 --8-- 5           cost = 16
    //
    // BFS picks Path B: fewer hops (2 vs 3). Cost = 16. Wrong answer.
    // Dijkstra picks Path A: lower cost (3 vs 16). Correct answer.
    WGraph graph;
    graph[0] = { {1, 1.0f}, {3, 8.0f} };
    graph[1] = { {0, 1.0f}, {2, 1.0f} };
    graph[2] = { {1, 1.0f}, {5, 1.0f} };
    graph[3] = { {0, 8.0f}, {5, 8.0f} };
    graph[5] = { {2, 1.0f}, {3, 8.0f} };

    PathResult dResult = dijkstra(graph, 0, 5);
    PathResult bResult = bfsOnWeighted(graph, 0, 5);

    printPathResult("Dijkstra:", dResult);
    printPathResult("BFS (ignores weights):", bResult);

    std::cout << "Dijkstra finds equal or cheaper path than BFS: "
              << (dResult.totalCost <= bResult.totalCost ? "[PASS]" : "[FAIL]") << "\n";

    // Path A costs 3, Path B costs 16
    std::cout << "Dijkstra optimal (expected cost 3.0): "
              << (dResult.totalCost == 3.0f ? "[PASS]" : "[FAIL]") << "\n";
    std::cout << "BFS picks more expensive path: "
              << (bResult.totalCost > dResult.totalCost ? "[PASS]" : "[FAIL]") << "\n\n";
}
```

### Exercise 2 - Terrain cost simulation

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <unordered_map>
#include <algorithm>
#include <limits>
#include <cstdio>

enum class Terrain { Road = 1, Grass = 2, Forest = 3, Swamp = 6 };

float terrainCost(Terrain t) { return static_cast<float>(t); }

struct GridCell { int x, y; };

const int GRID_W = 7;
const int GRID_H = 5;
Terrain grid[GRID_H][GRID_W] =
{
    { Terrain::Road,   Terrain::Road,   Terrain::Swamp,  Terrain::Swamp,  Terrain::Swamp,  Terrain::Road,  Terrain::Road  },
    { Terrain::Grass,  Terrain::Road,   Terrain::Swamp,  Terrain::Forest, Terrain::Swamp,  Terrain::Road,  Terrain::Grass },
    { Terrain::Forest, Terrain::Road,   Terrain::Swamp,  Terrain::Forest, Terrain::Swamp,  Terrain::Road,  Terrain::Road  },
    { Terrain::Forest, Terrain::Grass,  Terrain::Grass,  Terrain::Grass,  Terrain::Grass,  Terrain::Grass, Terrain::Road  },
    { Terrain::Road,   Terrain::Road,   Terrain::Road,   Terrain::Road,   Terrain::Road,   Terrain::Road,  Terrain::Road  },
};

int cellKey(int x, int y) { return y * GRID_W + x; }

struct Node
{
    float cost;
    int   x, y;
    bool operator>(const Node& o) const { return cost > o.cost; }
};

struct GridResult
{
    std::vector<GridCell> path;
    float                 totalCost;
    int                   steps;
};

// TODO: implement Dijkstra on the terrain grid.
// Neighbours are the four cardinal directions within bounds.
// Edge cost = terrainCost(grid[ny][nx]) for moving INTO cell (nx, ny).
// Track costSoFar and cameFrom (as flat int keys via cellKey()).
// Reconstruct path of GridCells on goal found.
GridResult dijkstraGrid(int startX, int startY, int goalX, int goalY)
{
    GridResult result;
    result.totalCost = 0.0f;
    result.steps     = 0;
    // your implementation here
    return result;
}

void day07_exercise2()
{
    std::cout << "=== Day 07 Exercise 2 - Terrain cost simulation ===\n\n";

    std::cout << "Grid (R=Road/1, G=Grass/2, F=Forest/3, S=Swamp/6):\n";
    for (int y = 0; y < GRID_H; y++)
    {
        for (int x = 0; x < GRID_W; x++)
        {
            switch (grid[y][x])
            {
                case Terrain::Road:   std::cout << "R "; break;
                case Terrain::Grass:  std::cout << "G "; break;
                case Terrain::Forest: std::cout << "F "; break;
                case Terrain::Swamp:  std::cout << "S "; break;
            }
        }
        std::cout << "\n";
    }
    std::cout << "\nStart: (0,0)   Goal: (6,4)\n\n";

    GridResult r = dijkstraGrid(0, 0, 6, 4);

    std::cout << "Path found (" << r.path.size() << " cells, cost " << r.totalCost << "):\n";
    for (const auto& c : r.path)
        printf("  (%d,%d) terrain=%s cost=%.0f\n",
               c.x, c.y,
               (grid[c.y][c.x] == Terrain::Road   ? "Road"   :
                grid[c.y][c.x] == Terrain::Grass  ? "Grass"  :
                grid[c.y][c.x] == Terrain::Forest ? "Forest" : "Swamp"),
               terrainCost(grid[c.y][c.x]));

    // The direct path across row 0 goes through three swamp tiles: cost = 1+1+6+6+6+1+1 = 22
    // Dijkstra should route down column 1 then along row 4 to avoid swamp entirely.
    bool avoidedSwamp = true;
    for (const auto& c : r.path)
        if (grid[c.y][c.x] == Terrain::Swamp) { avoidedSwamp = false; break; }

    std::cout << "\nDijkstra avoided swamp: "
              << (avoidedSwamp ? "[PASS]" : "[FAIL] - check your cost function") << "\n\n";
}
```

---

## Day 08 - A* and Admissibility

### Exercise 1 - A* vs Dijkstra node count

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <unordered_map>
#include <algorithm>
#include <cmath>
#include <cstdio>

struct GraphNode
{
    float x, y;
    std::vector<std::pair<int, float>> neighbours;
};

float manhattan(const GraphNode& a, const GraphNode& b)
{
    return std::abs(a.x - b.x) + std::abs(a.y - b.y);
}

struct SearchStats
{
    std::vector<int> path;
    float            totalCost;
    int              nodesExplored;
};

// TODO: implement Dijkstra on the GraphNode vector.
// Increment nodesExplored each time a node is popped from the heap.
SearchStats dijkstraNodes(const std::vector<GraphNode>& nodes, int start, int goal)
{
    SearchStats stats;
    stats.totalCost     = 0.0f;
    stats.nodesExplored = 0;
    // your implementation here
    return stats;
}

// TODO: implement A* on the GraphNode vector.
// Use manhattan() as the heuristic. f = g + h.
// Increment nodesExplored the same way.
SearchStats aStarNodes(const std::vector<GraphNode>& nodes, int start, int goal)
{
    SearchStats stats;
    stats.totalCost     = 0.0f;
    stats.nodesExplored = 0;
    // your implementation here
    return stats;
}

void day08_exercise1()
{
    std::cout << "=== Day 08 Exercise 1 - A* vs Dijkstra node count ===\n\n";

    // 5x5 grid of nodes. Index = y * 5 + x. Column 2 has high-cost edges (like swamp).
    std::vector<GraphNode> nodes(25);
    for (int y = 0; y < 5; y++)
    for (int x = 0; x < 5; x++)
    {
        int idx = y * 5 + x;
        nodes[idx].x = static_cast<float>(x);
        nodes[idx].y = static_cast<float>(y);
    }

    auto addEdge = [&](int a, int b)
    {
        float cost = (b % 5 == 2) ? 8.0f : 1.0f;  // column 2 = expensive
        nodes[a].neighbours.push_back({ b, cost });
        nodes[b].neighbours.push_back({ a, cost });
    };

    for (int y = 0; y < 5; y++)
    for (int x = 0; x < 5; x++)
    {
        if (x + 1 < 5) addEdge(y*5+x, y*5+x+1);
        if (y + 1 < 5) addEdge(y*5+x, (y+1)*5+x);
    }

    SearchStats dStats = dijkstraNodes(nodes, 0, 24);
    SearchStats aStats = aStarNodes(nodes, 0, 24);

    printf("Dijkstra: explored=%d  cost=%.1f\n", dStats.nodesExplored, dStats.totalCost);
    printf("A*:       explored=%d  cost=%.1f\n", aStats.nodesExplored, aStats.totalCost);

    std::cout << "\nA* explored fewer or equal nodes than Dijkstra: "
              << (aStats.nodesExplored <= dStats.nodesExplored ? "[PASS]" : "[FAIL]") << "\n";
    std::cout << "Both find the same optimal cost: "
              << (std::abs(aStats.totalCost - dStats.totalCost) < 0.01f ? "[PASS]" : "[FAIL]") << "\n\n";
}
```

### Exercise 2 - Admissibility check

```cpp
#include <vector>
#include <iostream>
#include <cmath>
#include <string>
#include <algorithm>

struct Cell { int x, y; };

float trueCost(Cell a, Cell b)
{
    return static_cast<float>(std::abs(a.x - b.x) + std::abs(a.y - b.y));
}

float hManhattan(Cell a, Cell b) { return trueCost(a, b); }

float hChebyshev(Cell a, Cell b)
{
    return static_cast<float>(std::max(std::abs(a.x - b.x), std::abs(a.y - b.y)));
}

float hDoubled(Cell a, Cell b) { return 2.0f * trueCost(a, b); }

float hZero(Cell, Cell) { return 0.0f; }

float hMinusOne(Cell a, Cell b)
{
    return std::max(0.0f, trueCost(a, b) - 1.0f);
}

void testAdmissibility(const std::string& name,
                       float (*h)(Cell, Cell),
                       Cell goal,
                       const std::vector<Cell>& cells)
{
    bool admissible     = true;
    Cell firstViolation = { -1, -1 };

    for (const Cell& c : cells)
    {
        float hVal  = h(c, goal);
        float tCost = trueCost(c, goal);
        if (hVal > tCost + 1e-6f)
        {
            admissible     = false;
            firstViolation = c;
            break;
        }
    }

    std::cout << name << ": " << (admissible ? "ADMISSIBLE" : "NOT admissible") << "\n";

    if (!admissible)
    {
        std::cout << "  Violation at (" << firstViolation.x << "," << firstViolation.y
                  << "): h=" << h(firstViolation, goal)
                  << " > true cost=" << trueCost(firstViolation, goal) << "\n";
    }
}

void day08_exercise2()
{
    std::cout << "=== Day 08 Exercise 2 - Admissibility check ===\n\n";

    Cell goal = { 10, 10 };

    std::vector<Cell> cells;
    for (int y = 0; y <= 20; y++)
        for (int x = 0; x <= 20; x++)
            cells.push_back({ x, y });

    testAdmissibility("Manhattan",         hManhattan, goal, cells);
    testAdmissibility("Chebyshev",         hChebyshev, goal, cells);
    testAdmissibility("Doubled Manhattan", hDoubled,   goal, cells);
    testAdmissibility("Zero (h=0)",        hZero,      goal, cells);
    testAdmissibility("Manhattan minus 1", hMinusOne,  goal, cells);

    std::cout << "\nExpected results:\n";
    std::cout << "  Manhattan:         ADMISSIBLE  - equals true cost on 4-dir grid\n";
    std::cout << "  Chebyshev:         ADMISSIBLE  - underestimates (no diagonals allowed)\n";
    std::cout << "  Doubled Manhattan: NOT admissible - overestimates by 2x\n";
    std::cout << "  Zero:              ADMISSIBLE  - always underestimates (degrades to Dijkstra)\n";
    std::cout << "  Manhattan minus 1: ADMISSIBLE  - slightly under true cost\n\n";
}
```

---

## Day 09 - Final Sorting Comparison

### Exercise 1 - Full sorting comparison table

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <numeric>
#include <random>
#include <cmath>

// Paste your counted implementations from Days 01-04 above main(),
// or copy the core logic directly into each function body below.
int bubbleComparisons(std::vector<int> arr)    { /* from Day 01 */ return 0; }
int selectionComparisons(std::vector<int> arr) { /* from Day 02 */ return 0; }
int insertionComparisons(std::vector<int> arr) { /* from Day 02 */ return 0; }
int heapComparisons(std::vector<int> arr)      { /* from Day 03 */ return 0; }
int mergeComparisons(std::vector<int> arr)     { /* from Day 04 */ return 0; }
int quickComparisons(std::vector<int> arr)     { /* from Day 04 */ return 0; }

void day09_exercise1()
{
    std::cout << "=== Day 09 Exercise 1 - Full sorting comparison table ===\n\n";

    std::mt19937 rng(42);

    for (int n : { 60, 120 })
    {
        std::vector<int> arr(n);
        std::iota(arr.begin(), arr.end(), 1);
        std::shuffle(arr.begin(), arr.end(), rng);

        int    n2 = n * (n - 1) / 2;
        double nl = n * std::log2(n);

        std::cout << "n = " << n
                  << "  (O(n^2) worst = " << n2
                  << ", O(n log n) ~ " << (int)nl << ")\n";

        printf("  %-18s %8d\n", "Bubble sort",    bubbleComparisons(arr));
        printf("  %-18s %8d\n", "Selection sort", selectionComparisons(arr));
        printf("  %-18s %8d\n", "Insertion sort", insertionComparisons(arr));
        printf("  %-18s %8d\n", "Heap sort",      heapComparisons(arr));
        printf("  %-18s %8d\n", "Merge sort",     mergeComparisons(arr));
        printf("  %-18s %8d\n", "Quick sort",     quickComparisons(arr));
        std::cout << "\n";
    }

    std::cout << "Expected ratios when doubling n from 60 to 120:\n";
    std::cout << "  O(n^2) algorithms (Bubble, Selection, Insertion): ~4.0x\n";
    std::cout << "  O(n log n) algorithms (Heap, Merge, Quick):       ~2.1x\n\n";
}
```

---

## `main.cpp` - Entry Point

Wire all exercises together here. Comment out exercises you have not yet reached.

```cpp
// main.cpp
#include <iostream>

void day01_exercise1();
void day01_exercise2();
void day02_exercise1();
void day02_exercise2();
void day03_exercise1();
void day03_exercise2();
void day04_exercise1();
void day04_exercise2();
void day05_exercise1();
void day05_exercise2();
void day06_exercise1();
void day06_exercise2();
void day07_exercise1();
void day07_exercise2();
void day08_exercise1();
void day08_exercise2();
void day09_exercise1();

int main()
{
    // Uncomment each block as you progress through the course.

    // --- Day 01 ---
    // day01_exercise1();
    // day01_exercise2();

    // --- Day 02 ---
    // day02_exercise1();
    // day02_exercise2();

    // --- Day 03 ---
    // day03_exercise1();
    // day03_exercise2();

    // --- Day 04 ---
    // day04_exercise1();
    // day04_exercise2();

    // --- Day 05 ---
    // day05_exercise1();
    // day05_exercise2();

    // --- Day 06 ---
    // day06_exercise1();
    // day06_exercise2();

    // --- Day 07 ---
    // day07_exercise1();
    // day07_exercise2();

    // --- Day 08 ---
    // day08_exercise1();
    // day08_exercise2();

    // --- Day 09 ---
    // day09_exercise1();

    return 0;
}
```