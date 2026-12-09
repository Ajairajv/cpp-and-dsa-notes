# DSA — Unit 5

Simple notes for all Unit 5 topics. All programs are in **C++**.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**
```bash
g++ program.cpp -o program
./program
```

### Topics
36. [Heaps: introduction](#36-heaps-introduction)
37. [Heap insertion (reheap up)](#37-heap-insertion-reheap-up)
38. [Heap deletion (reheap down)](#38-heap-deletion-reheap-down)
39. [Heap sort](#39-heap-sort)
40. [Hashing: hash table, hash functions and collisions](#40-hashing-hash-table-hash-functions-and-collisions)
41. [Open hashing (separate chaining)](#41-open-hashing-separate-chaining)
42. [Closed hashing: linear probing](#42-closed-hashing-linear-probing)
43. [Quadratic probing and double hashing](#43-quadratic-probing-and-double-hashing)

---

## 36. Heaps: introduction

**What it is**

A **heap** is a special **binary tree**. It follows **two rules**:

1. **Shape rule:** it must be a **complete binary tree**.
2. **Order rule (heap property):** every parent is compared with its children in a fixed way
   (bigger or smaller — see max-heap and min-heap below).

**Complete binary tree**

A binary tree is **complete** when:
- every level is **full**, except maybe the **last** level, and
- the last level is filled from **left to right**, with no gaps.

```
   Complete                 NOT complete               NOT complete
                            (gap on the last level)    (last level not filled
                                                        from the left)
       A                         A                          A
     /   \                     /   \                      /   \
    B     C                   B     C                    B     C
   / \   /                   /     /                          / \
  D   E F                   D     F                          F   G
```

**Max-heap and min-heap**

| Type | Rule | Root holds |
|---|---|---|
| **Max-heap** | Every parent **>=** its children | The **largest** item |
| **Min-heap** | Every parent **<=** its children | The **smallest** item |

```
        Max-heap                          Min-heap

          50                                10
        /    \                            /    \
      30      40                        20      15
     /  \    /                         /  \
   10    20 35                       30    40
```

**Note:** a heap is **not sorted**. The rule is only between a parent and its children. There is
no rule between two brothers (siblings). In the max-heap above, `30` is on the left and `40` is
on the right — that is fine.

**Array representation**

Because a heap is a **complete** tree, it has no gaps. So we can store it in a simple **array**,
level by level, from left to right. We do **not** need any pointers.

```
            50 [0]
          /       \
      30 [1]      40 [2]
      /   \       /
  10 [3] 20 [4] 35 [5]

index:   0    1    2    3    4    5
       +----+----+----+----+----+----+
       | 50 | 30 | 40 | 10 | 20 | 35 |
       +----+----+----+----+----+----+
```

**Index formulas** (for a node at index `i`)

| Find | Index starts from **0** (used in our programs) | Index starts from **1** |
|---|---|---|
| **Parent** | `(i - 1) / 2` | `i / 2` |
| **Left child** | `2*i + 1` | `2*i` |
| **Right child** | `2*i + 2` | `2*i + 1` |

(`/` is integer division, so the decimal part is dropped.)

Example (index from 0): node `40` is at index `2`.
- its parent is at `(2 - 1) / 2 = 0` → `50`
- its left child is at `2*2 + 1 = 5` → `35`
- its right child is at `2*2 + 2 = 6` → index 6 does not exist (only 6 items), so no right child.

**Some useful facts**

| Fact | Value |
|---|---|
| Height of a heap with `n` items | about `log2(n)` (because the tree is complete) |
| Leaves (nodes with no children), index from 0 | from index `n/2` to `n - 1` |
| Last parent (last non-leaf node), index from 0 | `n/2 - 1` |

**Where heaps are used**
- **Priority queue** (Unit 3, topic 24): the root is always the item with the highest priority.
  The C++ `priority_queue` is made using a heap.
- **Heap sort** (topic 39).

**Program**

This program prints the parent and children of every node using the formulas, and checks
whether an array is a max-heap, a min-heap, or not a heap.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// index formulas (index starts from 0)
int parent(int i)     { return (i - 1) / 2; }
int leftChild(int i)  { return 2 * i + 1; }
int rightChild(int i) { return 2 * i + 2; }

// MAX-HEAP: every parent must be >= its children
bool isMaxHeap(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        int l = leftChild(i), r = rightChild(i);
        if (l < n && arr[l] > arr[i]) return false;
        if (r < n && arr[r] > arr[i]) return false;
    }
    return true;
}

// MIN-HEAP: every parent must be <= its children
bool isMinHeap(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        int l = leftChild(i), r = rightChild(i);
        if (l < n && arr[l] < arr[i]) return false;
        if (r < n && arr[r] < arr[i]) return false;
    }
    return true;
}

void check(int arr[], int n) {
    for (int i = 0; i < n; i++) cout << arr[i] << " ";
    cout << "-> ";
    if (isMaxHeap(arr, n))      cout << "Max-heap" << endl;
    else if (isMinHeap(arr, n)) cout << "Min-heap" << endl;
    else                        cout << "Not a heap" << endl;
}

int main() {
    int heap[] = {50, 30, 40, 10, 20, 35};
    int n = 6;

    cout << left << setw(7) << "Index" << setw(7) << "Value" << setw(8) << "Parent"
         << setw(6) << "Left" << "Right" << endl;
    for (int i = 0; i < n; i++) {
        int l = leftChild(i), r = rightChild(i);
        cout << setw(7) << i << setw(7) << heap[i];
        if (i == 0) cout << setw(8) << "-";            // root has no parent
        else        cout << setw(8) << heap[parent(i)];
        if (l < n) cout << setw(6) << heap[l]; else cout << setw(6) << "-";
        if (r < n) cout << heap[r];            else cout << "-";
        cout << endl;
    }
    cout << endl;

    int a[] = {10, 20, 15, 30, 40};
    int b[] = {50, 60, 40, 10};
    check(heap, 6);
    check(a, 5);
    check(b, 4);
    return 0;
}
```

**Output**
```
Index  Value  Parent  Left  Right
0      50     -       30    40
1      30     50      10    20
2      40     50      35    -
3      10     30      -     -
4      20     30      -     -
5      35     40      -     -

50 30 40 10 20 35 -> Max-heap
10 20 15 30 40 -> Min-heap
50 60 40 10 -> Not a heap
```

**Practice question**

**Q36.** A max-heap is stored in an array (index from 0): `[90, 70, 80, 30, 60, 50, 20]`.
(a) Draw the tree.
(b) Which values are the children of `70`?
(c) What is the parent of `50`?
(d) Is the array `[90, 70, 80, 75, 60]` a max-heap? Why or why not?

---

## 37. Heap insertion (reheap up)

**What it is**

When we insert a new item, the heap must stay **complete** and must follow the **heap
property**. We do it in two steps.

**Algorithm: insert into a max-heap**

1. Put the new item at the **end** of the array (the next free place on the last level). The
   tree stays complete.
2. **Reheap up** (also called **bubble up** / **sift up**): compare the new item with its
   **parent**. If the new item is **bigger**, **swap** them. Keep doing this until the parent
   is bigger, or the item reaches the root.

(For a **min-heap**, swap when the new item is **smaller** than its parent.)

**Example:** insert `10, 20, 15, 30, 40` one by one into an empty max-heap.

| Insert | What happens | Array after insert |
|---|---|---|
| 10 | first item, becomes the root | `10` |
| 20 | 20 > parent 10 → swap | `20 10` |
| 15 | 15 < parent 20 → stop | `20 10 15` |
| 30 | 30 > parent 10 → swap; 30 > parent 20 → swap | `30 20 15 10` |
| 40 | 40 > parent 20 → swap; 40 > parent 30 → swap | `40 30 15 10 20` |

**Insert 40 step by step** (heap before it: `30 20 15 10`)

```
 Step 1: put 40 at the end      Step 2: 40 > 20, swap        Step 3: 40 > 30, swap
         (index 4)                                                  (40 is the root now)

          30                          30                           40
        /    \                      /    \                       /    \
      20      15                  40      15                   30      15
     /  \                        /  \                         /  \
   10    40                    10    20                     10    20
```

Final array: `40 30 15 10 20`

**Time complexity:** the new item moves up at most the **height** of the tree, so insertion is
**O(log n)**.

**Program**

```cpp
#include <iostream>
using namespace std;

#define MAX 20

int heap[MAX];
int n = 0;                 // number of items in the heap

void display() {
    cout << "   Heap: ";
    for (int i = 0; i < n; i++)
        cout << heap[i] << " ";
    cout << endl;
}

// INSERT into a MAX-heap (reheap up)
void insert(int val) {
    if (n == MAX) {
        cout << "Heap Overflow! Cannot insert " << val << endl;
        return;
    }
    cout << "Insert " << val << endl;
    int i = n;             // step 1: put the new item at the end
    heap[i] = val;
    n++;

    // step 2: move it UP while it is bigger than its parent
    while (i > 0 && heap[(i - 1) / 2] < heap[i]) {
        int p = (i - 1) / 2;
        cout << "   swap " << heap[i] << " with parent " << heap[p] << endl;
        int temp = heap[i];
        heap[i] = heap[p];
        heap[p] = temp;
        i = p;             // continue from the parent's position
    }
    display();
}

int main() {
    insert(10);
    insert(20);
    insert(15);
    insert(30);
    insert(40);
    return 0;
}
```

**Output**
```
Insert 10
   Heap: 10
Insert 20
   swap 20 with parent 10
   Heap: 20 10
Insert 15
   Heap: 20 10 15
Insert 30
   swap 30 with parent 10
   swap 30 with parent 20
   Heap: 30 20 15 10
Insert 40
   swap 40 with parent 20
   swap 40 with parent 30
   Heap: 40 30 15 10 20
```

**Practice question**

**Q37.** Insert these keys one by one into an empty **max-heap**:
`35, 33, 42, 10, 14, 19, 27, 44, 26, 31`. Show the array after each insertion.

---

## 38. Heap deletion (reheap down)

**What it is**

In a heap, we always delete the **root**. In a max-heap, the root is the **largest** item, so
deletion gives us the largest item. (This is exactly what a priority queue needs.)

**Algorithm: delete the root from a max-heap**

1. Save the root (this is the item we return).
2. Move the **last** item of the array to the **root**, and make the size one less. The tree
   stays complete.
3. **Reheap down** (also called **heapify** / **sift down**): compare this item with its
   **two children**. If a child is bigger, **swap** it with the **bigger** child. Keep doing this
   until the item is bigger than both children, or it becomes a leaf.

(For a **min-heap**, swap with the **smaller** child.)

**Why swap with the bigger child?** The bigger child goes up and becomes the parent of the other
child. Because it is the bigger one, it is still `>=` the other child, so the heap property
stays correct.

**Example:** delete the root from the max-heap `50 30 40 10 20 35`

```
 Step 1: remove 50, move the    Step 2: children of 35 are   Step 3: 35 has no children
         last item (35) to the          30 and 40; the bigger         now, so stop
         root                           is 40 > 35, swap

          35                            40                          40
        /    \                        /    \                      /    \
      30      40                    30      35                  30      35
     /  \                          /  \                        /  \
   10    20                      10    20                    10    20
```

Array: `50 30 40 10 20 35` → `40 30 35 10 20` (50 was deleted).

**Time complexity:** the item moves down at most the **height** of the tree, so deletion is
**O(log n)**.

**Program**

```cpp
#include <iostream>
using namespace std;

int heap[20] = {50, 30, 40, 10, 20, 35};
int n = 6;

void display() {
    cout << "   Heap: ";
    for (int i = 0; i < n; i++)
        cout << heap[i] << " ";
    cout << endl;
}

// REHEAP DOWN (heapify): move heap[i] down to its correct place
void heapify(int i) {
    while (true) {
        int largest = i;
        int l = 2 * i + 1, r = 2 * i + 2;
        if (l < n && heap[l] > heap[largest]) largest = l;
        if (r < n && heap[r] > heap[largest]) largest = r;
        if (largest == i)          // parent is bigger than both children: stop
            break;
        cout << "   swap " << heap[i] << " with child " << heap[largest] << endl;
        int temp = heap[i];
        heap[i] = heap[largest];
        heap[largest] = temp;
        i = largest;               // continue from the child's position
    }
}

// DELETE the root (the largest item) from a MAX-heap
int deleteRoot() {
    if (n == 0) {
        cout << "Heap Underflow! Nothing to delete" << endl;
        return -1;
    }
    int root = heap[0];
    cout << "Delete " << root << ", move last item " << heap[n - 1] << " to the root" << endl;
    heap[0] = heap[n - 1];        // step 1: last item goes to the root
    n--;                          // step 2: heap becomes smaller by one
    heapify(0);                   // step 3: reheap down from the root
    display();
    return root;
}

int main() {
    cout << "Starting max-heap" << endl;
    display();
    deleteRoot();
    deleteRoot();
    deleteRoot();
    return 0;
}
```

**Output**
```
Starting max-heap
   Heap: 50 30 40 10 20 35
Delete 50, move last item 35 to the root
   swap 35 with child 40
   Heap: 40 30 35 10 20
Delete 40, move last item 20 to the root
   swap 20 with child 35
   Heap: 35 30 20 10
Delete 35, move last item 10 to the root
   swap 10 with child 30
   Heap: 30 10 20
```

See how the deleted values come out in **decreasing** order: `50, 40, 35`. This idea gives us
heap sort (next topic).

**Practice question**

**Q38.** Take the max-heap you made in Q37. Delete the root **two times**. Show the array after
each deletion.

---

## 39. Heap sort

**What it is**

**Heap sort** sorts an array using a max-heap. It works in **two phases**:

**Phase 1 — Build a max-heap** from the array.
- All leaves are already small heaps (one item each), so we skip them.
- Start from the **last parent** (index `n/2 - 1`) and go **back to index 0**. Call
  **heapify** (reheap down) on each one.

**Phase 2 — Sort.** Repeat until the heap has only one item:
1. **Swap** the root (the largest item) with the **last** item of the heap. Now the largest item
   is in its **correct final place** at the end.
2. Make the heap size **one less** (the sorted part at the end is not touched again).
3. **Heapify** the new root.

```
 The array is split into two parts during phase 2:

   +------------------------+------------------+
   |   heap (not sorted)    |  sorted part     |
   +------------------------+------------------+
    ^ root = largest of       grows from the
      the remaining items     right end
```

**Example:** sort `25 10 40 5 30 15` (`n = 6`)

**Phase 1: build the max-heap** (last parent = `6/2 - 1 = 2`)

| Heapify at index | Item | What happens | Array |
|---|---|---|---|
| (start) | | | `25 10 40 5 30 15` |
| 2 | 40 | child 15 is smaller → no swap | `25 10 40 5 30 15` |
| 1 | 10 | children 5, 30 → bigger is 30 → swap | `25 30 40 5 10 15` |
| 0 | 25 | children 30, 40 → bigger is 40 → swap; then 25 > child 15 → stop | `40 30 25 5 10 15` |

```
 Max-heap after phase 1:
            40
          /    \
        30      25
       /  \    /
      5   10  15
```

**Phase 2: sort** (`|` separates the heap from the sorted part)

| Step | Swap root with last | After heapify |
|---|---|---|
| 1 | 40 ↔ 15 | `30 15 25 5 10 \| 40` |
| 2 | 30 ↔ 10 | `25 15 10 5 \| 30 40` |
| 3 | 25 ↔ 5 | `15 5 10 \| 25 30 40` |
| 4 | 15 ↔ 10 | `10 5 \| 15 25 30 40` |
| 5 | 10 ↔ 5 | `5 \| 10 15 25 30 40` |

Sorted: `5 10 15 25 30 40`

**Complexity**

| Case | Time |
|---|---|
| Build heap (phase 1) | O(n) |
| Each of the `n - 1` steps of phase 2 | O(log n) |
| **Heap sort: best, average and worst case** | **O(n log n)** |
| Extra space | **O(1)** (sorts inside the same array) |

- Heap sort is **not stable** (equal items may change their order).
- A max-heap gives **ascending** order. To sort in **descending** order, use a **min-heap**.

**Program**

```cpp
#include <iostream>
using namespace std;

void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;
}

// REHEAP DOWN: make the subtree at index i a max-heap
// (only the first n items of arr are treated as the heap)
void heapify(int arr[], int n, int i) {
    int largest = i;
    int l = 2 * i + 1, r = 2 * i + 2;
    if (l < n && arr[l] > arr[largest]) largest = l;
    if (r < n && arr[r] > arr[largest]) largest = r;
    if (largest != i) {
        int temp = arr[i];
        arr[i] = arr[largest];
        arr[largest] = temp;
        heapify(arr, n, largest);      // the swapped item may need to go further down
    }
}

void heapSort(int arr[], int n) {
    // PHASE 1: build a max-heap
    // start from the last parent (n/2 - 1) and go back to the root
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);
    cout << "Max-heap built   : ";
    printArray(arr, n);

    // PHASE 2: again and again, move the root (largest) to the end
    for (int last = n - 1; last > 0; last--) {
        int temp = arr[0];             // swap root with the last item of the heap
        arr[0] = arr[last];
        arr[last] = temp;
        heapify(arr, last, 0);         // heap size is now 'last'
        cout << "After placing " << arr[last] << " : ";
        printArray(arr, n);
    }
}

int main() {
    int arr[] = {25, 10, 40, 5, 30, 15};
    int n = 6;
    cout << "Original array   : ";
    printArray(arr, n);
    heapSort(arr, n);
    cout << "Sorted array     : ";
    printArray(arr, n);
    return 0;
}
```

**Output**
```
Original array   : 25 10 40 5 30 15
Max-heap built   : 40 30 25 5 10 15
After placing 40 : 30 15 25 5 10 40
After placing 30 : 25 15 10 5 30 40
After placing 25 : 15 5 10 25 30 40
After placing 15 : 10 5 15 25 30 40
After placing 10 : 5 10 15 25 30 40
Sorted array     : 5 10 15 25 30 40
```

**Practice question**

**Q39.** Sort the array `12 11 13 5 6 7` using heap sort. Show the array after building the
max-heap, and after every step of phase 2.

---

## 40. Hashing: hash table, hash functions and collisions

**What it is**

Linear search takes **O(n)** time and binary search takes **O(log n)** time. **Hashing** tries to
find an item in **O(1)** time (on average) — in one step, without comparing with other items.

The idea: use a formula on the **key** to calculate **where** the item should be stored. Later,
use the same formula to find it again directly.

**Important words**

| Word | Meaning |
|---|---|
| **Key** | The value we want to store and search (like a roll number) |
| **Hash table** | An array where the keys are stored. Each box is called a **slot** (or **bucket**) |
| **Hash function** `h(k)` | A formula that changes a key `k` into a slot number (index) |
| **Hash value / hash address** | The slot number given by the hash function |
| **Table size** `m` | Number of slots in the hash table |

```
   key               hash function             hash table (m = 10)
                                               +-----+
   25  ------>  h(25) = 25 % 10 = 5  ------>   | [5] | 25
                                               +-----+
   72  ------>  h(72) = 72 % 10 = 2  ------>   | [2] | 72
                                               +-----+
```

**A good hash function should:**
- be **easy and fast** to calculate,
- spread the keys **evenly** over all slots (few collisions),
- always give a slot number between `0` and `m - 1`.

**Hash function methods**

**1. Division method** — `h(k) = k mod m`
- Divide the key by the table size and take the **remainder**.
- Choose `m` as a **prime number** (like 97), not close to a power of 10 or 2. Then the keys
  spread better.

**2. Mid-square method**
- **Square** the key, and take some digits from the **middle** of the answer.
- Example (2-digit address): `3205² = 10272025` → middle digits `72` → `h(3205) = 72`.

**3. Folding method**
- **Cut** the key into parts (each part has as many digits as the address), then **add** the
  parts. If there is a carry, ignore it.
- Example (2-digit address): `3205` → `32 + 05 = 37` → `h(3205) = 37`.
  `7148` → `71 + 48 = 119` → ignore the carry `1` → `h(7148) = 19`.

| Key | Division (`k mod 97`) | Mid-square | Folding |
|---|---|---|---|
| 3205 | 4 | 72 | 37 |
| 7148 | 67 | 93 | 19 |
| 2345 | 17 | 99 | 68 |

**Collision**

A **collision** happens when **two different keys** get the **same** slot.
Example with `m = 10`: `h(25) = 5` and `h(45) = 5`. Both want slot 5!

Collisions cannot be fully avoided (there are many more possible keys than slots). So we need a
**collision resolution** method:

| Method | Idea | Topic |
|---|---|---|
| **Open hashing** (separate chaining) | Each slot keeps a **linked list** of all keys that come to it | 41 |
| **Closed hashing** (open addressing) | Every key is stored **inside the table**. On a collision, look for another **free slot** | 42, 43 |

(The names can confuse you: "**open hashing**" = chaining, but "**open addressing**" =
closed hashing.)

**Load factor**

The **load factor** tells how full the table is:

```
   load factor  α  =  n / m       n = number of keys stored, m = number of slots
```

Example: 7 keys in a table of 10 slots → `α = 7 / 10 = 0.7`.
- A bigger load factor means **more collisions** and slower search.
- In closed hashing, `α` can never be more than **1** (the table can hold at most `m` keys).
- In chaining, `α` can be more than 1 (lists can grow).

**Program**

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// 1. DIVISION method: h(k) = k mod m
int divisionHash(int k, int m) {
    return k % m;
}

// 2. MID-SQUARE method: square the key, take the middle 2 digits
//    (here: the 4th and 5th digits counted from the right)
int midSquareHash(int k) {
    long long sq = (long long)k * k;
    return (sq / 1000) % 100;
}

// 3. FOLDING method: cut the 4-digit key into two 2-digit parts and add them.
//    Keep only the last 2 digits (ignore the carry).
int foldingHash(int k) {
    int part1 = k / 100;      // first two digits
    int part2 = k % 100;      // last two digits
    return (part1 + part2) % 100;
}

int main() {
    int keys[] = {3205, 7148, 2345};
    cout << left << setw(7) << "Key" << setw(12) << "Division"
         << setw(12) << "Key^2" << setw(12) << "Mid-square" << "Folding" << endl;
    for (int i = 0; i < 3; i++) {
        int k = keys[i];
        cout << setw(7) << k
             << setw(12) << divisionHash(k, 97)
             << setw(12) << (long long)k * k
             << setw(12) << midSquareHash(k)
             << foldingHash(k) << endl;
    }

    // a COLLISION: two different keys, same slot
    cout << endl << "With m = 10: h(25) = " << divisionHash(25, 10)
         << " and h(45) = " << divisionHash(45, 10) << " -> collision!" << endl;

    // LOAD FACTOR = n / m
    int n = 7, m = 10;
    cout << "Load factor with 7 keys in 10 slots = " << (double)n / m << endl;
    return 0;
}
```

**Output**
```
Key    Division    Key^2       Mid-square  Folding
3205   4           10272025    72          37
7148   67          51093904    93          19
2345   17          5499025     99          68

With m = 10: h(25) = 5 and h(45) = 5 -> collision!
Load factor with 7 keys in 10 slots = 0.7
```

**Practice question**

**Q40.** Find the hash value of the keys `1234` and `5678` (2-digit addresses) using
(a) the division method with `m = 97`, (b) the mid-square method, (c) the folding method.
Also find the load factor when 30 keys are stored in a table of 40 slots.

---

## 41. Open hashing (separate chaining)

**What it is**

In **separate chaining**, every slot of the hash table is the **head of a linked list** (a
"chain"). All keys that get the same slot are kept in the **same list**. So a collision is not a
problem — the new key is simply added to the list.

**Example:** `m = 7`, `h(k) = k mod 7`, keys `50, 700, 76, 85, 92, 73, 101`

| Key | `k mod 7` | Slot |
|---|---|---|
| 50 | 50 % 7 | 1 |
| 700 | 700 % 7 | 0 |
| 76 | 76 % 7 | 6 |
| 85 | 85 % 7 | 1 (collision with 50) |
| 92 | 92 % 7 | 1 (collision again) |
| 73 | 73 % 7 | 3 |
| 101 | 101 % 7 | 3 (collision with 73) |

```
 slot
 [0] --> [700| ]--> NULL
 [1] --> [ 50| ]--> [ 85| ]--> [ 92| ]--> NULL
 [2] --> NULL
 [3] --> [ 73| ]--> [101| ]--> NULL
 [4] --> NULL
 [5] --> NULL
 [6] --> [ 76| ]--> NULL
```

**Operations**

| Operation | How |
|---|---|
| **Insert** | Find the slot `h(k)`, add the key to that list (at the beginning or at the end) |
| **Search** | Find the slot `h(k)`, walk **only that one list** |
| **Delete** | Find the slot `h(k)`, delete the node from that list (same as Unit 2, topic 13) |

**Advantages**
- The table **never becomes full** — lists can keep growing.
- **Delete is easy** (normal linked list delete).
- Works well even when the load factor is more than 1.

**Disadvantages**
- Extra memory for the `next` pointers.
- If many keys go to the same slot, one list becomes long, and search becomes slow.
- Some slots may stay empty (wasted space).

**Time complexity**

| Case | Search |
|---|---|
| Average (keys spread evenly) | **O(1 + α)** → about O(1) |
| Worst (all keys in one list) | **O(n)** |

**Program**

```cpp
#include <iostream>
using namespace std;

#define M 7                    // table size

struct Node {
    int key;
    Node *next;
};

Node *table[M];                // each slot is the head of a linked list

int hashFunc(int key) {
    return key % M;
}

// INSERT: add the key at the END of its chain
void insert(int key) {
    int idx = hashFunc(key);
    Node *newNode = new Node;
    newNode->key = key;
    newNode->next = nullptr;

    if (table[idx] == nullptr) {
        table[idx] = newNode;          // chain was empty
    } else {
        Node *p = table[idx];
        while (p->next != nullptr)     // go to the last node of the chain
            p = p->next;
        p->next = newNode;
    }
    cout << "Inserted " << key << " in slot " << idx << endl;
}

// SEARCH: go to the slot, then walk only that one chain
bool search(int key) {
    int idx = hashFunc(key);
    Node *p = table[idx];
    while (p != nullptr) {
        if (p->key == key) return true;
        p = p->next;
    }
    return false;
}

// DELETE: remove the key from its chain (like deleting from a linked list)
void removeKey(int key) {
    int idx = hashFunc(key);
    Node *p = table[idx], *prev = nullptr;
    while (p != nullptr && p->key != key) {
        prev = p;
        p = p->next;
    }
    if (p == nullptr) {
        cout << key << " not found, cannot delete" << endl;
        return;
    }
    if (prev == nullptr) table[idx] = p->next;   // it was the first node
    else                 prev->next = p->next;
    delete p;
    cout << "Deleted " << key << " from slot " << idx << endl;
}

void display() {
    for (int i = 0; i < M; i++) {
        cout << "[" << i << "]";
        Node *p = table[i];
        while (p != nullptr) {
            cout << " -> " << p->key;
            p = p->next;
        }
        cout << " -> NULL" << endl;
    }
}

int main() {
    for (int i = 0; i < M; i++)
        table[i] = nullptr;            // all chains are empty at the start

    int keys[] = {50, 700, 76, 85, 92, 73, 101};
    for (int i = 0; i < 7; i++)
        insert(keys[i]);
    display();

    cout << "Search 92 : " << (search(92) ? "Found" : "Not found") << endl;
    cout << "Search 30 : " << (search(30) ? "Found" : "Not found") << endl;

    removeKey(85);
    removeKey(30);
    display();
    return 0;
}
```

**Output**
```
Inserted 50 in slot 1
Inserted 700 in slot 0
Inserted 76 in slot 6
Inserted 85 in slot 1
Inserted 92 in slot 1
Inserted 73 in slot 3
Inserted 101 in slot 3
[0] -> 700 -> NULL
[1] -> 50 -> 85 -> 92 -> NULL
[2] -> NULL
[3] -> 73 -> 101 -> NULL
[4] -> NULL
[5] -> NULL
[6] -> 76 -> NULL
Search 92 : Found
Search 30 : Not found
Deleted 85 from slot 1
30 not found, cannot delete
[0] -> 700 -> NULL
[1] -> 50 -> 92 -> NULL
[2] -> NULL
[3] -> 73 -> 101 -> NULL
[4] -> NULL
[5] -> NULL
[6] -> 76 -> NULL
```

**Practice question**

**Q41.** Insert the keys `12, 22, 42, 15, 25, 31, 18` into a hash table of size `5` using
`h(k) = k mod 5` and **separate chaining** (add each key at the end of its list). Draw the table.
Which slot has the longest chain? What is the load factor?

---

## 42. Closed hashing: linear probing

**What it is**

In **closed hashing** (also called **open addressing**), all keys are stored **inside the hash
table itself**. There are no linked lists. When a slot is already full (collision), we **probe**
(check) other slots, one after another, until we find an **empty** slot.

The general formula is:

```
   h(k, i) = ( h(k) + f(i) ) mod m        i = 0, 1, 2, ...  (the attempt number)
```

| Method | `f(i)` | Slots tried |
|---|---|---|
| **Linear probing** | `i` | `h, h+1, h+2, h+3, ...` |
| **Quadratic probing** | `i²` | `h, h+1, h+4, h+9, ...` |
| **Double hashing** | `i * h2(k)` | `h, h+h2, h+2*h2, ...` |

(All with `mod m`, so after the last slot we wrap around to slot 0.)

**Linear probing**

```
   h(k, i) = ( h(k) + i ) mod m
```

If the slot is full, try the **next** slot, then the next, and so on.

**Example:** `m = 10`, `h(k) = k mod 10`, keys `89, 18, 49, 58, 69`

| Key | `h(k)` | Slots tried | Placed at |
|---|---|---|---|
| 89 | 9 | 9 | 9 |
| 18 | 8 | 8 | 8 |
| 49 | 9 | 9 (full), 0 | 0 |
| 58 | 8 | 8, 9, 0 (all full), 1 | 1 |
| 69 | 9 | 9, 0, 1 (all full), 2 | 2 |

```
 slot:  0    1    2    3    4    5    6    7    8    9
      +----+----+----+----+----+----+----+----+----+----+
      | 49 | 58 | 69 |    |    |    |    |    | 18 | 89 |
      +----+----+----+----+----+----+----+----+----+----+
       \_____________/                         \_______/
          one big cluster (it wraps around from 8 to 2)
```

**Search** follows the **same path** as insert:
- start at `h(k)`, move to the next slot each time,
- **found** if the key is there; **not found** if we reach an **empty** slot (or we checked all
  `m` slots).

Example: search `39` → `h = 9`. Check 9 (89), 0 (49), 1 (58), 2 (69), 3 (empty) → **not found**
after 5 checks.

**Delete problem:** if we simply make a slot empty, a later search may stop at that hole too
early and miss a key that is after it. So we put a special **"DELETED"** mark there instead.
Insert can reuse a DELETED slot, but search does not stop at it.

**Primary clustering**

In linear probing, full slots join together into long **blocks** (clusters). Any key that lands
**anywhere** in a cluster has to walk to the end of the cluster. So the cluster becomes even
bigger, and search becomes slower. This problem is called **primary clustering**.

In the example, `58` needed 4 tries and `69` needed 4 tries, only because of the cluster
`8, 9, 0, 1`.

| Advantages of linear probing | Disadvantages |
|---|---|
| Very simple | **Primary clustering** |
| No extra memory for pointers | Table can become **full** (`α` must stay <= 1) |
| Always finds a free slot if there is one | Delete needs a special "DELETED" mark |

**Program**

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

#define M 10                   // table size
#define EMPTY -1

int table[M];

int hashFunc(int key) {
    return key % M;
}

// INSERT using LINEAR PROBING: try h, h+1, h+2, ... (with wrap-around)
void insert(int key) {
    int h = hashFunc(key);
    cout << "Insert " << key << ": h = " << h << ", tried";
    for (int i = 0; i < M; i++) {
        int idx = (h + i) % M;
        cout << " " << idx;
        if (table[idx] == EMPTY) {
            table[idx] = key;
            cout << " -> placed at " << idx << endl;
            return;
        }
    }
    cout << " -> Table is full!" << endl;
}

// SEARCH: follow the same path; stop at the key or at an EMPTY slot
int search(int key) {
    int h = hashFunc(key);
    for (int i = 0; i < M; i++) {
        int idx = (h + i) % M;
        if (table[idx] == EMPTY) return -1;    // reached a hole: key is not here
        if (table[idx] == key)   return idx;
    }
    return -1;
}

void display() {
    cout << "Slot :";
    for (int i = 0; i < M; i++) cout << setw(4) << i;
    cout << endl << "Key  :";
    for (int i = 0; i < M; i++) {
        if (table[i] == EMPTY) cout << setw(4) << "-";
        else                   cout << setw(4) << table[i];
    }
    cout << endl;
}

int main() {
    for (int i = 0; i < M; i++)
        table[i] = EMPTY;

    int keys[] = {89, 18, 49, 58, 69};
    for (int i = 0; i < 5; i++)
        insert(keys[i]);
    display();

    cout << "Search 58 -> slot " << search(58) << endl;
    cout << "Search 39 -> slot " << search(39) << " (not found)" << endl;
    return 0;
}
```

**Output**
```
Insert 89: h = 9, tried 9 -> placed at 9
Insert 18: h = 8, tried 8 -> placed at 8
Insert 49: h = 9, tried 9 0 -> placed at 0
Insert 58: h = 8, tried 8 9 0 1 -> placed at 1
Insert 69: h = 9, tried 9 0 1 2 -> placed at 2
Slot :   0   1   2   3   4   5   6   7   8   9
Key  :  49  58  69   -   -   -   -   -  18  89
Search 58 -> slot 1
Search 39 -> slot -1 (not found)
```

**Practice question**

**Q42.** Insert the keys `10, 22, 31, 4, 15, 28, 17, 88, 59` into a hash table of size `11`
using `h(k) = k mod 11` and **linear probing**. Show the final table.

---

## 43. Quadratic probing and double hashing

**What it is**

These two methods are also **closed hashing**. They try to fix the **primary clustering** problem
of linear probing by **jumping** further away instead of checking the very next slot.

### Quadratic probing

```
   h(k, i) = ( h(k) + i² ) mod m        i = 0, 1, 2, 3, ...
```

Slots tried: `h`, `h+1`, `h+4`, `h+9`, `h+16`, ... (the jump grows every time).

**Example:** same keys as topic 42: `m = 10`, keys `89, 18, 49, 58, 69`

| Key | `h(k)` | Slots tried | Placed at |
|---|---|---|---|
| 89 | 9 | 9 | 9 |
| 18 | 8 | 8 | 8 |
| 49 | 9 | 9 (full), (9+1)%10 = 0 | 0 |
| 58 | 8 | 8 (full), (8+1)%10 = 9 (full), (8+4)%10 = 2 | 2 |
| 69 | 9 | 9 (full), (9+1)%10 = 0 (full), (9+4)%10 = 3 | 3 |

```
 slot:  0    1    2    3    4    5    6    7    8    9
      +----+----+----+----+----+----+----+----+----+----+
      | 49 |    | 58 | 69 |    |    |    |    | 18 | 89 |
      +----+----+----+----+----+----+----+----+----+----+
```

`58` and `69` jumped over slot 1, so no long cluster was made.

**Good point:** no primary clustering.

**Problems**
- **Secondary clustering:** keys with the **same** `h(k)` still try the **same** list of slots.
  (`49` and `69` both start at 9, so both try 9, 0, 3, ...)
- It may **not find** a free slot even if one exists. Example: with `m = 10`, `i² mod 10` is
  only ever `0, 1, 4, 9, 6, 5`, so from any start it can reach only 6 of the 10 slots.
  To be safe: make `m` a **prime** number and keep the table **less than half full** (`α < 0.5`).

### Double hashing

Use a **second hash function** `h2(k)` to decide the **jump size**:

```
   h(k, i) = ( h1(k) + i * h2(k) ) mod m        i = 0, 1, 2, 3, ...
```

Slots tried: `h1`, `h1 + h2`, `h1 + 2*h2`, `h1 + 3*h2`, ...

Rules for `h2`:
- `h2(k)` must **never be 0** (otherwise we would try the same slot forever).
- A common choice: `h2(k) = R - (k mod R)`, where `R` is a prime **smaller** than `m`.
- `m` should be a **prime** number, so all slots can be reached.

**Example:** `m = 10`, `h1(k) = k mod 10`, `h2(k) = 7 - (k mod 7)`, keys `89, 18, 49, 58, 69`

| Key | `h1(k)` | `h2(k)` | Slots tried | Placed at |
|---|---|---|---|---|
| 89 | 9 | — | 9 | 9 |
| 18 | 8 | — | 8 | 8 |
| 49 | 9 | 7 - (49 % 7) = 7 - 0 = 7 | 9 (full), (9+7)%10 = 6 | 6 |
| 58 | 8 | 7 - (58 % 7) = 7 - 2 = 5 | 8 (full), (8+5)%10 = 3 | 3 |
| 69 | 9 | 7 - (69 % 7) = 7 - 6 = 1 | 9 (full), (9+1)%10 = 0 | 0 |

(`h2` is needed only when there is a collision.)

```
 slot:  0    1    2    3    4    5    6    7    8    9
      +----+----+----+----+----+----+----+----+----+----+
      | 69 |    |    | 58 |    |    | 49 |    | 18 | 89 |
      +----+----+----+----+----+----+----+----+----+----+
```

`49` and `69` both start at slot 9, but they have **different** jump sizes (7 and 1), so they
follow **different** paths. This removes **both** primary and secondary clustering.

(Here `m = 10` is used only to compare with topic 42. In real use, `m` should be prime.)

**Comparison of collision resolution methods**

| | Separate chaining | Linear probing | Quadratic probing | Double hashing |
|---|---|---|---|---|
| Where keys are kept | Linked lists | Inside the table | Inside the table | Inside the table |
| Next slot on collision | Same slot, add to list | `h + i` | `h + i²` | `h1 + i*h2` |
| Primary clustering | No | **Yes** | No | No |
| Secondary clustering | No | Yes | **Yes** | No |
| Load factor `α` | Can be > 1 | <= 1 | Best < 0.5 | <= 1 |
| Easy to code | Yes (needs lists) | Easiest | Easy | Needs 2 hash functions |

**Program**

This program fills three empty tables with the same keys, using linear probing, quadratic
probing and double hashing, so you can compare them.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

#define M 10                   // table size
#define EMPTY -1

int table[M];

int h1(int key) { return key % M; }          // main hash function
int h2(int key) { return 7 - (key % 7); }    // second hash function (never 0)

// i-th place to try, for each method
int probe(int key, int i, char method) {
    if (method == 'L') return (h1(key) + i) % M;              // linear
    if (method == 'Q') return (h1(key) + i * i) % M;          // quadratic
    return (h1(key) + i * h2(key)) % M;                       // double hashing
}

void insert(int key, char method) {
    cout << "Insert " << key << ": tried";
    for (int i = 0; i < M; i++) {
        int idx = probe(key, i, method);
        cout << " " << idx;
        if (table[idx] == EMPTY) {
            table[idx] = key;
            cout << " -> placed at " << idx << endl;
            return;
        }
    }
    cout << " -> no free slot found!" << endl;
}

void display() {
    cout << "Slot :";
    for (int i = 0; i < M; i++) cout << setw(4) << i;
    cout << endl << "Key  :";
    for (int i = 0; i < M; i++) {
        if (table[i] == EMPTY) cout << setw(4) << "-";
        else                   cout << setw(4) << table[i];
    }
    cout << endl;
}

void run(char method, const char name[]) {
    for (int i = 0; i < M; i++)
        table[i] = EMPTY;                   // start with an empty table
    cout << "=== " << name << " ===" << endl;
    int keys[] = {89, 18, 49, 58, 69};
    for (int i = 0; i < 5; i++)
        insert(keys[i], method);
    display();
    cout << endl;
}

int main() {
    run('L', "Linear probing");
    run('Q', "Quadratic probing");
    run('D', "Double hashing");
    return 0;
}
```

**Output**
```
=== Linear probing ===
Insert 89: tried 9 -> placed at 9
Insert 18: tried 8 -> placed at 8
Insert 49: tried 9 0 -> placed at 0
Insert 58: tried 8 9 0 1 -> placed at 1
Insert 69: tried 9 0 1 2 -> placed at 2
Slot :   0   1   2   3   4   5   6   7   8   9
Key  :  49  58  69   -   -   -   -   -  18  89

=== Quadratic probing ===
Insert 89: tried 9 -> placed at 9
Insert 18: tried 8 -> placed at 8
Insert 49: tried 9 0 -> placed at 0
Insert 58: tried 8 9 2 -> placed at 2
Insert 69: tried 9 0 3 -> placed at 3
Slot :   0   1   2   3   4   5   6   7   8   9
Key  :  49   -  58  69   -   -   -   -  18  89

=== Double hashing ===
Insert 89: tried 9 -> placed at 9
Insert 18: tried 8 -> placed at 8
Insert 49: tried 9 6 -> placed at 6
Insert 58: tried 8 3 -> placed at 3
Insert 69: tried 9 0 -> placed at 0
Slot :   0   1   2   3   4   5   6   7   8   9
Key  :  69   -   -  58   -   -  49   -  18  89
```

**Practice question**

**Q43.** Insert the keys `10, 22, 31, 4, 15, 28, 17, 88, 59` into a hash table of size `11`
using `h1(k) = k mod 11` and:
(a) **quadratic probing**: `h(k, i) = (h1(k) + i²) mod 11`
(b) **double hashing**: `h(k, i) = (h1(k) + i * h2(k)) mod 11`, with `h2(k) = 1 + (k mod 10)`
Show the final table for each.

---
---

# Answers

**Q36.** Array `[90, 70, 80, 30, 60, 50, 20]`

(a)
```
              90 [0]
            /        \
       70 [1]         80 [2]
       /    \         /    \
   30 [3]  60 [4]  50 [5]  20 [6]
```

(b) `70` is at index `1`. Left child = `2*1 + 1 = 3` → **30**. Right child = `2*1 + 2 = 4` →
**60**.

(c) `50` is at index `5`. Parent = `(5 - 1) / 2 = 2` → **80**.

(d) **No.** `75` is at index `3`. Its parent is at `(3 - 1) / 2 = 1`, which is `70`. In a
max-heap, a parent must be `>=` its child, but `70 < 75`. So it is **not** a max-heap.

**Q37.** Keys `35, 33, 42, 10, 14, 19, 27, 44, 26, 31`

| Insert | Swaps (reheap up) | Array after insert |
|---|---|---|
| 35 | — | `35` |
| 33 | — (33 < 35) | `35 33` |
| 42 | 42 ↔ 35 | `42 33 35` |
| 10 | — | `42 33 35 10` |
| 14 | — | `42 33 35 10 14` |
| 19 | — | `42 33 35 10 14 19` |
| 27 | — | `42 33 35 10 14 19 27` |
| 44 | 44 ↔ 10, 44 ↔ 33, 44 ↔ 42 | `44 42 35 33 14 19 27 10` |
| 26 | — (26 < parent 33) | `44 42 35 33 14 19 27 10 26` |
| 31 | 31 ↔ 14 | `44 42 35 33 31 19 27 10 26 14` |

Final max-heap:
```
                  44
              /        \
            42          35
          /    \       /   \
        33      31    19    27
       /  \    /
     10   26  14
```

**Q38.** Start: `44 42 35 33 31 19 27 10 26 14`

**Delete 1:** remove `44`, move the last item `14` to the root.
- 14: children 42, 35 → bigger is 42 → swap
- 14: children 33, 31 → bigger is 33 → swap
- 14: children 10, 26 → bigger is 26 → swap
- 14 is a leaf now → stop

Array: `42 33 35 26 31 19 27 10 14`

**Delete 2:** remove `42`, move the last item `14` to the root.
- 14: children 33, 35 → bigger is 35 → swap
- 14: children 19, 27 → bigger is 27 → swap
- 14 is a leaf now → stop

Array: `35 33 27 26 31 19 14 10`

**Q39.** Array `12 11 13 5 6 7` (`n = 6`, last parent = index 2)

Phase 1 (build max-heap):
- index 2 (13): child 7 is smaller → no swap
- index 1 (11): children 5, 6 are smaller → no swap
- index 0 (12): children 11, 13 → 13 is bigger → swap → `13 11 12 5 6 7`; then 12 > child 7
  → stop

Max-heap: `13 11 12 5 6 7`

Phase 2:

| Step | Swap root with last | After heapify |
|---|---|---|
| 1 | 13 ↔ 7 | `12 11 7 5 6 \| 13` |
| 2 | 12 ↔ 6 | `11 6 7 5 \| 12 13` |
| 3 | 11 ↔ 5 | `7 6 5 \| 11 12 13` |
| 4 | 7 ↔ 5 | `6 5 \| 7 11 12 13` |
| 5 | 6 ↔ 5 | `5 \| 6 7 11 12 13` |

Sorted: `5 6 7 11 12 13`

(You can check this by changing the array in the topic 39 program to
`{12, 11, 13, 5, 6, 7}`.)

**Q40.**

| Key | (a) Division `k mod 97` | (b) Mid-square | (c) Folding |
|---|---|---|---|
| 1234 | `1234 - 97*12 = 1234 - 1164` = **70** | `1234² = 1522756` → **22** | `12 + 34` = **46** |
| 5678 | `5678 - 97*58 = 5678 - 5626` = **52** | `5678² = 32239684` → **39** | `56 + 78 = 134` → ignore carry → **34** |

(For mid-square we take the 4th and 5th digits from the right, same as the program in topic 40.)

Load factor `α = n / m = 30 / 40` = **0.75**.

**Q41.** `h(k) = k mod 5`: `12 → 2`, `22 → 2`, `42 → 2`, `15 → 0`, `25 → 0`, `31 → 1`, `18 → 3`

```
 [0] --> 15 --> 25 --> NULL
 [1] --> 31 --> NULL
 [2] --> 12 --> 22 --> 42 --> NULL
 [3] --> 18 --> NULL
 [4] --> NULL
```

The longest chain is at **slot 2** (3 keys). Load factor `α = 7 / 5` = **1.4** (more than 1,
which is possible only in chaining).

**Q42.** `h(k) = k mod 11`, linear probing

| Key | `h(k)` | Slots tried | Placed at |
|---|---|---|---|
| 10 | 10 | 10 | 10 |
| 22 | 0 | 0 | 0 |
| 31 | 9 | 9 | 9 |
| 4 | 4 | 4 | 4 |
| 15 | 4 | 4, 5 | 5 |
| 28 | 6 | 6 | 6 |
| 17 | 6 | 6, 7 | 7 |
| 88 | 0 | 0, 1 | 1 |
| 59 | 4 | 4, 5, 6, 7, 8 | 8 |

```
 slot:  0    1    2    3    4    5    6    7    8    9   10
      +----+----+----+----+----+----+----+----+----+----+----+
      | 22 | 88 |    |    |  4 | 15 | 28 | 17 | 59 | 31 | 10 |
      +----+----+----+----+----+----+----+----+----+----+----+
```

`59` needed 5 tries because of the cluster from slot 4 to slot 10.

**Q43.**

(a) Quadratic probing, `h(k, i) = (k mod 11 + i²) mod 11`

| Key | `h(k)` | Slots tried | Placed at |
|---|---|---|---|
| 10 | 10 | 10 | 10 |
| 22 | 0 | 0 | 0 |
| 31 | 9 | 9 | 9 |
| 4 | 4 | 4 | 4 |
| 15 | 4 | 4, 5 | 5 |
| 28 | 6 | 6 | 6 |
| 17 | 6 | 6, 7 | 7 |
| 88 | 0 | 0, 1 | 1 |
| 59 | 4 | 4, 5, (4+4)%11 = 8 | 8 |

```
 slot:  0    1    2    3    4    5    6    7    8    9   10
      +----+----+----+----+----+----+----+----+----+----+----+
      | 22 | 88 |    |    |  4 | 15 | 28 | 17 | 59 | 31 | 10 |
      +----+----+----+----+----+----+----+----+----+----+----+
```

The final table is the same as linear probing here, but `59` needed only **3** tries instead of
5, because it jumped over slots 6 and 7.

(b) Double hashing, `h2(k) = 1 + (k mod 10)`

| Key | `h1(k)` | `h2(k)` | Slots tried | Placed at |
|---|---|---|---|---|
| 10 | 10 | — | 10 | 10 |
| 22 | 0 | — | 0 | 0 |
| 31 | 9 | — | 9 | 9 |
| 4 | 4 | — | 4 | 4 |
| 15 | 4 | 6 | 4, (4+6)%11 = 10, (4+12)%11 = 5 | 5 |
| 28 | 6 | — | 6 | 6 |
| 17 | 6 | 8 | 6, (6+8)%11 = 3 | 3 |
| 88 | 0 | 9 | 0, (0+9)%11 = 9, (0+18)%11 = 7 | 7 |
| 59 | 4 | 10 | 4, (4+10)%11 = 3, (4+20)%11 = 2 | 2 |

```
 slot:  0    1    2    3    4    5    6    7    8    9   10
      +----+----+----+----+----+----+----+----+----+----+----+
      | 22 |    | 59 | 17 |  4 | 15 | 28 | 88 |    | 31 | 10 |
      +----+----+----+----+----+----+----+----+----+----+----+
```

---

[Back to top](#dsa--unit-5)
