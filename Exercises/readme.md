# Exercises - Algorithms and Data Structures

All exercises in this course use a single console project. Each 0x adds new exercises to the same `main.cpp`. Comment out completed exercises rather than deleting them so you can refer back to earlier work.

The project has no dependencies beyond the C++ standard library.

At the bottom of this readme you'll find the main.cpp implementation that you can use as a base for all the exercises to run.

---

## 01 - Big-O and Bubble Sort

### Exercise 1 - Complexity from code

Determine the Big-O time complexity of each function below. Each function has a comment asking you to fill in the answer, then the program prints whether your answer matches the expected result.

Read each function, count the loops and their ranges, then fill in the `answer` string before running.

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <cmath>

// Helper to check your answers
void check(const std::string& label, const std::string& expected, const std::string& answer)
{
    bool correct = (answer == expected);
    std::cout << (correct ? "[PASS] " : "[FAIL] ")
              << label
              << "  ->  your answer: O(" << answer << ")"
              << (correct ? "" : "  expected: O(" + expected + ")")
              << "\n";
}

// --- Functions to analyse ---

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
                (void)(i + j + k); // simulated work
}

void funcE(const std::vector<int>& arr)
{
    // outer loop runs n times
    // inner loop always runs exactly 100 times regardless of n
    for (int i = 0; i < (int)arr.size(); i++)
        for (int j = 0; j < 100; j++)
            (void)(arr[i] + j);
}

// --- Fill in your answers here ---
void 01_exercise1()
{
    std::cout << "=== 01 Exercise 1 - Complexity analysis ===\n";

    // Replace "?" with your answer for each function.
    // Valid answers: 1, log n, n, n log n, n^2, n^3
    check("funcA - single loop over array", "n",            "?");
    check("funcB - nested loop, j starts at i+1","n^2",     "?");
    check("funcC - binary search", "log n",                 "?");
    check("funcD - triple nested loop", "n^3",              "?");
    check("funcE - outer n, inner always 100", "n",         "?");

    std::cout << "\n";

    // Additional question - answer these by printing your response:
    // For funcC on a sorted array of 1024 elements:
    //   How many iterations does funcC need at most?
    int maxIterations1024 = 0;  // fill this in
    std::cout << "funcC on 1024 elements, max iterations: " << maxIterations1024
              << "  (expected: " << (int)std::ceil(std::log2(1024)) << ")\n";

    // For funcC on a sorted array of 1048576 elements:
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
#include <string>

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
    // Return the sorted array and both counts in a SortResult.

    int comparisons = 0;
    int swaps = 0;

    // your implementation here

    return { arr, comparisons, swaps };
}

void 01_exercise2()
{
    std::cout << "=== 01 Exercise 2 - Bubble sort trace ===\n";

    // Test 1: small known array - verify the final state is correct
    std::vector<int> arr1 = { 4, 2, 7, 1, 5 };
    SortResult r1 = bubbleSortCounted(arr1);

    std::cout << "Input:  4 2 7 1 5\n";
    std::cout << "Output: ";
    for (int x : r1.sorted) std::cout << x << " ";
    std::cout << "\n";
    std::cout << "Comparisons: " << r1.comparisons
              << "  (expected: " << (5 * 4 / 2) << " max)\n";
    std::cout << "Swaps:       " << r1.swaps << "\n\n";

    // Test 2: verify O(n^2) scaling - doubling n should roughly quadruple comparisons
    std::vector<int> arr30, arr60, arr120;
    for (int i = 30; i >= 1; i--) arr30.push_back(i);   // worst case: reversed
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

    // Test 3: early exit optimisation
    // TODO: add a bool 'swapped' flag to your bubbleSortCounted implementation.
    // If a full pass completes with no swaps, mark the array as sorted and stop early.
    // Then verify: how many comparisons does it take on an already-sorted array?
    std::vector<int> sorted30 = { };
    for (int i = 1; i <= 30; i++) sorted30.push_back(i);   // already sorted
    SortResult rSorted = bubbleSortCounted(sorted30);
    std::cout << "Early exit test (already sorted, n=30):\n";
    std::cout << "Comparisons: " << rSorted.comparisons
              << "  (with early exit should be: 29, without: " << (30 * 29 / 2) << ")\n\n";
}
```

---

## 02 - Selection Sort, Insertion Sort and Stability

### Exercise 1 - Implement and compare both algorithms

```cpp
#include <vector>
#include <iostream>

struct SortResult
{
    std::vector<int> sorted;
    int comparisons;
    int swaps;      // selection sort: swaps. insertion sort: shifts.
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
    std::cout << "  Sorted:       ";
    for (int x : r.sorted) std::cout << x << " ";
    std::cout << "\n";
    std::cout << "  Comparisons:  " << r.comparisons << "\n";
    std::cout << "  " << metric2 << ":       " << r.swaps << "\n";
}

void 02_exercise1()
{
    std::cout << "=== 02 Exercise 1 - Selection vs Insertion sort ===\n\n";

    std::vector<int> arr = { 5, 2, 8, 1, 9, 3 };

    SortResult rs = selectionSortCounted(arr);
    SortResult ri = insertionSortCounted(arr);

    printResult("Selection sort:", rs, "Swaps     ");
    std::cout << "\n";
    printResult("Insertion sort:", ri, "Shifts    ");
    std::cout << "\n";

    // Adaptivity test: nearly-sorted input
    // Selection sort should show no improvement. Insertion sort should drop dramatically.
    std::vector<int> nearlySorted = { 1, 2, 3, 5, 4, 6, 7, 8, 9, 10 };  // one swap away
    SortResult rsNear = selectionSortCounted(nearlySorted);
    SortResult riNear = insertionSortCounted(nearlySorted);

    std::cout << "Nearly-sorted input (one swap away from sorted):\n";
    std::cout << "  Selection comparisons: " << rsNear.comparisons
              << "  (should be same as random input: ~" << (10*9/2) << ")\n";
    std::cout << "  Insertion comparisons: " << riNear.comparisons
              << "  (should be much lower than random input)\n\n";

    // Already-sorted input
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
#include <algorithm>

struct Pair
{
    int   key;
    char  label;    // original position label: A, B, C, D, E
};

// Prints a vector of Pairs
void printPairs(const std::vector<Pair>& v)
{
    for (const auto& p : v)
        std::cout << "(" << p.key << "," << p.label << ") ";
    std::cout << "\n";
}

// Stable sort using bubble sort (only swaps adjacent elements when strictly out of order)
std::vector<Pair> stableBubbleSort(std::vector<Pair> arr)
{
    // TODO: implement bubble sort on Pair, comparing by key only.
    // Only swap when arr[j].key > arr[j+1].key (strictly greater, not >=).
    // This preserves equal elements' original order.

    // your implementation here

    return arr;
}

// Unstable sort using selection sort
std::vector<Pair> unstableSelectionSort(std::vector<Pair> arr)
{
    // TODO: implement selection sort on Pair, comparing by key only.
    // Find the minimum key in the unsorted region and swap it to the front.

    // your implementation here

    return arr;
}

void 02_exercise2()
{
    std::cout << "=== 02 Exercise 2 - Stability ===\n\n";

    std::vector<Pair> input = { {3,'A'}, {1,'B'}, {3,'C'}, {2,'D'}, {1,'E'} };

    std::cout << "Input:          ";
    printPairs(input);

    std::vector<Pair> bubble    = stableBubbleSort(input);
    std::vector<Pair> selection = unstableSelectionSort(input);

    std::cout << "Bubble (stable):     ";
    printPairs(bubble);

    std::cout << "Selection (unstable): ";
    printPairs(selection);

    // Verify stability automatically
    // For bubble sort: among equal keys, original label order must be preserved
    // Key 1: B before E. Key 3: A before C.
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

    std::cout << "\nBubble sort stable: " << (bubbleStable ? "YES [PASS]" : "NO [FAIL]")
              << "  (B before E, A before C among equal keys)\n";

    // For selection sort: check whether the equal-key order is broken
    bool selectionPreserved = true;
    int sBPos1 = -1, sEPos1 = -1, sAPos3 = -1, sCPos3 = -1;
    for (int i = 0; i < (int)selection.size(); i++)
    {
        if (selection[i].key == 1 && selection[i].label == 'B') sBPos1 = i;
        if (selection[i].key == 1 && selection[i].label == 'E') sEPos1 = i;
        if (selection[i].key == 3 && selection[i].label == 'A') sAPos3 = i;
        if (selection[i].key == 3 && selection[i].label == 'C') sCPos3 = i;
    }
    if (sBPos1 > sEPos1 || sAPos3 > sCPos3) selectionPreserved = false;

    std::cout << "Selection sort stable: " << (selectionPreserved ? "YES (unexpected)" : "NO (expected - unstable)")
              << "\n\n";
}
```

---

## 03 - Heaps and Priority Queue

### Exercise 1 - Heap property verification

```cpp
#include <vector>
#include <iostream>
#include <string>

// Returns true if arr is a valid max-heap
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

    // Print parent/child info for index 2
    if (arr.size() > 2)
    {
        int i = 2;
        std::cout << "  Index 2 value: " << arr[i];
        if (2*i+1 < (int)arr.size()) std::cout << "  left child (idx " << 2*i+1 << "): " << arr[2*i+1];
        if (2*i+2 < (int)arr.size()) std::cout << "  right child (idx " << 2*i+2 << "): " << arr[2*i+2];
        std::cout << "  parent (idx " << (i-1)/2 << "): " << arr[(i-1)/2] << "\n";
    }
    std::cout << "\n";
}

void 03_exercise1()
{
    std::cout << "=== 03 Exercise 1 - Heap property verification ===\n\n";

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
#include <algorithm>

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
    // If i is not the largest, swap and recurse/loop.
    // Increment comparisons for each element-vs-element comparison made.
}

HeapSortTrace heapSortCounted(std::vector<int> arr)
{
    int n = (int)arr.size();
    int buildComparisons   = 0;
    int extractComparisons = 0;

    // Phase 1: build heap
    for (int i = n / 2 - 1; i >= 0; i--)
        siftDown(arr, n, i, buildComparisons);

    // Phase 2: extract
    for (int end = n - 1; end > 0; end--)
    {
        std::swap(arr[0], arr[end]);
        siftDown(arr, end, 0, extractComparisons);
    }

    return { arr, buildComparisons + extractComparisons,
             buildComparisons, extractComparisons };
}

void 03_exercise2()
{
    std::cout << "=== 03 Exercise 2 - Heap sort trace ===\n\n";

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
    double theoretical = n * std::log2(n);
    std::cout << "Theoretical O(n log n) for n=" << n
              << ": ~" << (int)theoretical << "\n";
    std::cout << "Note: for small n, O(n log n) is an asymptotic bound.\n"
              << "Actual count may differ but should be in the same order.\n\n";

    // Scaling test
    std::cout << "Scaling test (random-ish input):\n";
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

## 04 - Merge Sort and Quick Sort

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

int quickSortCounted(std::vector<int>& arr, int low, int high, int& comparisons)
{
    if (low < high)
    {
        int pivot = partitionCounted(arr, low, high, comparisons);
        quickSortCounted(arr, low, pivot - 1, comparisons);
        quickSortCounted(arr, pivot + 1, high, comparisons);
    }
    return comparisons;
}

void 04_exercise1()
{
    std::cout << "=== 04 Exercise 1 - Quick sort worst case ===\n\n";

    int n = 20;

    // Test 1: sorted input (worst case for last-element pivot)
    std::vector<int> sorted(n);
    for (int i = 0; i < n; i++) sorted[i] = i + 1;
    int cSorted = 0;
    std::vector<int> s1 = sorted;
    quickSortCounted(s1, 0, n - 1, cSorted);

    // Test 2: reversed input (also worst case)
    std::vector<int> reversed(n);
    for (int i = 0; i < n; i++) reversed[i] = n - i;
    int cReversed = 0;
    std::vector<int> s2 = reversed;
    quickSortCounted(s2, 0, n - 1, cReversed);

    // Test 3: random-ish input (average case)
    std::vector<int> random(n);
    for (int i = 0; i < n; i++) random[i] = (i * 7 + 3) % n + 1;
    int cRandom = 0;
    std::vector<int> s3 = random;
    quickSortCounted(s3, 0, n - 1, cRandom);

    double avgCase  = n * std::log2(n);
    double worstCase = (double)n * (n - 1) / 2;

    std::cout << "n = " << n << "\n";
    std::cout << "Sorted input:   " << cSorted   << " comparisons\n";
    std::cout << "Reversed input: " << cReversed << " comparisons\n";
    std::cout << "Random input:   " << cRandom   << " comparisons\n\n";
    std::cout << "Theoretical O(n^2) worst case:    ~" << (int)worstCase << "\n";
    std::cout << "Theoretical O(n log n) average:   ~" << (int)avgCase   << "\n\n";

    // TODO: now add a middle-element pivot selection.
    // Before calling partition, swap arr[(low+high)/2] with arr[high].
    // Re-run on sorted input and compare the comparison count.
    // Does it improve?
    std::cout << "TODO: implement middle-element pivot and compare counts.\n\n";
}
```

### Exercise 2 - Merge sort auxiliary space

```cpp
#include <vector>
#include <iostream>

int mergeSortCounted(std::vector<int>& arr, int left, int right,
                     std::vector<int>& aux, int& comparisons)
{
    if (left >= right) return 0;

    int mid = (left + right) / 2;
    mergeSortCounted(arr, left,    mid,   aux, comparisons);
    mergeSortCounted(arr, mid + 1, right, aux, comparisons);

    // Merge step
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

void 04_exercise2()
{
    std::cout << "=== 04 Exercise 2 - Merge sort and auxiliary space ===\n\n";

    // Demonstrate that merge sort needs O(n) auxiliary space
    for (int n : { 10, 100, 1000, 10000 })
    {
        std::vector<int> arr(n);
        for (int i = 0; i < n; i++) arr[i] = n - i;   // reversed: stresses the merge

        std::vector<int> aux(n);   // auxiliary buffer - size n
        int comparisons = 0;
        mergeSortCounted(arr, 0, n - 1, aux, comparisons);

        double theoretical = n * std::log2(n);
        std::cout << "n=" << n
                  << "  comparisons=" << comparisons
                  << "  n*log2(n)=" << (int)theoretical
                  << "  auxiliary elements allocated=" << n << "\n";
    }

    std::cout << "\nConclusion: auxiliary buffer size always equals n regardless of input.\n";
    std::cout << "This confirms merge sort O(n) space complexity.\n\n";

    // Memory pressure question:
    // If you must sort 10000 elements with O(1) extra space, which algorithm?
    // Fill in your answer:
    std::string answer = "?"; // replace with: "heap sort"
    std::cout << "Best O(1)-space O(n log n) algorithm: " << answer << "\n";
    std::cout << (answer == "heap sort" ? "[PASS]" : "[FAIL] expected: heap sort") << "\n\n";
}
```

---

## `main.cpp` - Entry Point

Wire all exercises together here. Comment out exercises you have not yet reached.

```cpp
// main.cpp
#include <iostream>

// Forward declarations - implement each in this file above main()
void 01_exercise1();
void 01_exercise2();
void 02_exercise1();
void 02_exercise2();
void 03_exercise1();
void 03_exercise2();
void 04_exercise1();
void 04_exercise2();
void 05_exercise1();
void 05_exercise2();
void 06_exercise1();
void 06_exercise2();
void 07_exercise1();
void 08_exercise1();

int main()
{
    // Uncomment each block as you progress through the course.

    // --- 01 ---
    // 01_exercise1();
    // 01_exercise2();

    // --- 02 ---
    // 02_exercise1();
    // 02_exercise2();

    // --- 03 ---
    // 03_exercise1();
    // 03_exercise2();

    // --- 04 ---
    // 04_exercise1();
    // 04_exercise2();

    // --- 05 ---
    // 05_exercise1();
    // 05_exercise2();

    // --- 06 ---
    // 06_exercise1();
    // 06_exercise2();

    // --- 07 ---
    // 07_exercise1();

    // --- 08 ---
    // 08_exercise1();

    return 0;
}
```