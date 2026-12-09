# DSA — Unit 4

Simple notes for all Unit 4 topics. All programs are in **C++**.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**
```bash
g++ program.cpp -o program
./program
```

### Topics
26. [Introduction to recursion](#26-introduction-to-recursion)
27. [Towers of Hanoi](#27-towers-of-hanoi)
28. [Binary trees: introduction, complete and extended binary trees](#28-binary-trees-introduction-complete-and-extended-binary-trees)
29. [Memory representation of binary trees](#29-memory-representation-of-binary-trees)
30. [Tree traversals: in-order, pre-order, post-order](#30-tree-traversals-in-order-pre-order-post-order)
31. [Binary search tree: introduction and searching](#31-binary-search-tree-introduction-and-searching)
32. [BST: insertion](#32-bst-insertion)
33. [BST: deletion](#33-bst-deletion)
34. [Merge sort](#34-merge-sort)
35. [Quick sort](#35-quick-sort)

---

## 26. Introduction to recursion

**What it is**

**Recursion** means a function **calls itself**. A function that calls itself is called a
**recursive function**.

The idea: break a big problem into a **smaller problem of the same type**, solve the smaller one
(by calling the same function again), and use its answer to solve the big one.

Think of a set of Russian dolls. To open the biggest doll, you open it and find a smaller doll
inside. You keep opening smaller dolls until you reach the **smallest** one, which does not open.
That smallest doll is where you **stop**.

**Every recursive function has two parts**

| Part | What it does | Example in factorial |
|---|---|---|
| **Base case** | The **stopping condition**. It gives the answer directly, with **no** more calls. | `if (n == 0 \|\| n == 1) return 1;` |
| **Recursive case** | The function calls **itself** with a **smaller** input. | `return n * fact(n - 1);` |

**Very important:** if there is **no base case** (or the input never reaches it), the function
calls itself forever. The memory for calls runs out and the program crashes. This is called
**stack overflow**.

**Example: factorial**

`n! = n × (n-1) × ... × 2 × 1`, and `0! = 1! = 1`.
We can also write it as: `n! = n × (n-1)!`. This is a **recursive definition**.

```
fact(4) = 4 * fact(3)
        = 4 * (3 * fact(2))
        = 4 * (3 * (2 * fact(1)))
        = 4 * (3 * (2 * 1))          <- base case reached, now go back
        = 4 * (3 * 2)
        = 4 * 6
        = 24
```

**How recursion works inside: the call stack**

Every time a function is called, the computer pushes a box (called a **stack frame** or
**activation record**) on a **stack**. It keeps the function's local variables and the place to
return to. When the function finishes, its box is **popped**. So recursion uses a **stack**
(LIFO) — the **last** call made is the **first** one to finish.

```
 Calls go DOWN (push)                       Answers come back UP (pop)

 |            |                             |            |
 | fact(1)    |  <- top, returns 1 first    |            |
 | fact(2)    |                             | fact(2)=2  |  (2 * 1)
 | fact(3)    |                             | fact(3)=6  |  (3 * 2)
 | fact(4)    |                             | fact(4)=24 |  (4 * 6)
 +------------+                             +------------+
```

**Example: Fibonacci numbers**

The Fibonacci series is `0, 1, 1, 2, 3, 5, 8, 13, ...` Each number is the sum of the two before it.

- Base cases: `fib(0) = 0`, `fib(1) = 1`
- Recursive case: `fib(n) = fib(n-1) + fib(n-2)`

This function calls itself **two** times, so the calls make a **tree**:

```
                  fib(4)
               /          \
          fib(3)            fib(2)
          /    \            /    \
     fib(2)   fib(1)   fib(1)   fib(0)
     /    \
 fib(1)  fib(0)

fib(4) = 3, and it needs 9 calls. fib(2) is found two times -> wasted work.
```

**Types of recursion**

| Type | Meaning |
|---|---|
| **Direct recursion** | A function calls **itself** (e.g. `fact()` calls `fact()`). |
| **Indirect recursion** | Function `A()` calls `B()`, and `B()` calls `A()` again. |
| **Tail recursion** | The recursive call is the **last** thing the function does (nothing left to do after it returns). |

**Recursion vs iteration (loop)**

| Recursion | Iteration (loop) |
|---|---|
| A function calls itself | A set of statements repeats using `for` / `while` |
| Stops at the **base case** | Stops when the **loop condition** becomes false |
| Uses **extra memory** (one stack frame for every call) | No extra memory for calls |
| Usually **slower** (function call overhead) | Usually **faster** |
| Code is **short** and clean for problems like trees, Hanoi, merge sort | Code can become long for such problems |
| No base case → **stack overflow** | Wrong condition → **infinite loop** |

**Program**

The `depth` value is only used to print spaces, so we can see the calls going deeper and coming
back.

```cpp
#include <iostream>
using namespace std;

// print some spaces, so we can SEE how deep each call is
void indent(int depth) {
    for (int i = 0; i < depth; i++)
        cout << "    ";
}

// FACTORIAL using recursion (it also prints a trace)
int fact(int n, int depth) {
    indent(depth);
    cout << "fact(" << n << ") called" << endl;

    if (n == 0 || n == 1) {                   // BASE CASE: stop here
        indent(depth);
        cout << "fact(" << n << ") returns 1" << endl;
        return 1;
    }
    int result = n * fact(n - 1, depth + 1);  // RECURSIVE CASE: smaller problem
    indent(depth);
    cout << "fact(" << n << ") returns " << result << endl;
    return result;
}

// FIBONACCI using recursion: 0 1 1 2 3 5 8 ...
int fib(int n) {
    if (n == 0) return 0;                     // base case 1
    if (n == 1) return 1;                     // base case 2
    return fib(n - 1) + fib(n - 2);           // recursive case
}

// FACTORIAL using a loop (iteration), to compare
int factLoop(int n) {
    int result = 1;
    for (int i = 2; i <= n; i++)
        result = result * i;
    return result;
}

int main() {
    int f = fact(4, 0);
    cout << "4! = " << f << endl << endl;

    cout << "First 10 Fibonacci numbers: ";
    for (int i = 0; i < 10; i++)
        cout << fib(i) << " ";
    cout << endl;

    cout << "5! using a loop = " << factLoop(5) << endl;
    return 0;
}
```

**Output**
```
fact(4) called
    fact(3) called
        fact(2) called
            fact(1) called
            fact(1) returns 1
        fact(2) returns 2
    fact(3) returns 6
fact(4) returns 24
4! = 24

First 10 Fibonacci numbers: 0 1 1 2 3 5 8 13 21 34
5! using a loop = 120
```

**Complexity:** `fact(n)` makes `n` calls → time **O(n)**, and it also needs **O(n)** stack
memory. Simple recursive `fib(n)` is very slow → about **O(2ⁿ)** time, because it solves the same
small problems again and again.

**Practice question**

**Q26.** Write a recursive C++ function `power(x, n)` that returns `xⁿ` (use `x⁰ = 1` as the base
case). Show all the calls made for `power(2, 4)`.

---

## 27. Towers of Hanoi

**What it is**

Towers of Hanoi is a famous puzzle that is solved very easily with recursion.

There are **3 pegs** (rods): **A** (source), **B** (auxiliary / helper) and **C** (destination).
Peg A has `n` disks of different sizes, the biggest at the bottom and the smallest on top.

**Goal:** move all disks from **A** to **C**.

**Rules**
1. Move only **one disk** at a time.
2. Only the **top** disk of a peg can be moved.
3. A **bigger disk can never be placed on a smaller disk**.

```
Start (n = 3):

      |            |            |
     [1]           |            |
    [ 2 ]          |            |
   [  3  ]         |            |
  ----A----    ----B----    ----C----
  (source)     (helper)     (destination)

Goal:

      |            |            |
      |            |           [1]
      |            |          [ 2 ]
      |            |         [  3  ]
  ----A----    ----B----    ----C----
```

**The recursive idea**

To move `n` disks from A to C:

1. Move the top **`n - 1`** disks from **A to B** (using C as helper). ← recursive call
2. Move the **biggest** disk (disk `n`) from **A to C**. ← one move
3. Move the **`n - 1`** disks from **B to C** (using A as helper). ← recursive call

**Base case:** if `n == 1`, just move that one disk from source to destination.

```
TOH(n, A, C, B):
    if n == 1:
        move disk 1 from A to C
        return
    TOH(n-1, A, B, C)        // n-1 disks:  A -> B
    move disk n from A to C  // biggest disk
    TOH(n-1, B, C, A)        // n-1 disks:  B -> C
```

**All 7 moves for n = 3**

| Move | Disk | From → To | A | B | C |
|---|---|---|---|---|---|
| start | | | 3 2 1 | | |
| 1 | 1 | A → C | 3 2 | | 1 |
| 2 | 2 | A → B | 3 | 2 | 1 |
| 3 | 1 | C → B | 3 | 2 1 | |
| 4 | 3 | A → C | | 2 1 | 3 |
| 5 | 1 | B → A | 1 | 2 | 3 |
| 6 | 2 | B → C | 1 | | 3 2 |
| 7 | 1 | A → C | | | 3 2 1 |

(Each peg is shown from bottom to top. Moves 1–3 move the top 2 disks to B, move 4 moves the
biggest disk, and moves 5–7 move the 2 disks from B to C.)

**How many moves?**

Let `T(n)` = number of moves for `n` disks.
- `T(1) = 1`
- `T(n) = T(n-1) + 1 + T(n-1) = 2 × T(n-1) + 1`

This gives **`T(n) = 2ⁿ - 1`** moves. For example, `T(3) = 2³ - 1 = 7`.

**Program**

```cpp
#include <iostream>
using namespace std;

int moveCount = 0;     // counts how many moves we made

// Move n disks from peg 'from' to peg 'to', using peg 'aux' as helper
void hanoi(int n, char from, char to, char aux) {
    if (n == 1) {                              // BASE CASE: only one disk
        moveCount++;
        cout << "Move " << moveCount << ": disk 1 from "
             << from << " to " << to << endl;
        return;
    }
    hanoi(n - 1, from, aux, to);               // step 1: n-1 disks  from -> aux
    moveCount++;
    cout << "Move " << moveCount << ": disk " << n << " from "
         << from << " to " << to << endl;      // step 2: biggest disk from -> to
    hanoi(n - 1, aux, to, from);               // step 3: n-1 disks  aux -> to
}

int main() {
    int n = 3;
    cout << "Towers of Hanoi with " << n << " disks (A -> C, using B):" << endl;
    hanoi(n, 'A', 'C', 'B');
    cout << "Total moves = " << moveCount << endl << endl;

    // only count the moves for bigger n (do not print each move)
    for (int d = 1; d <= 6; d++) {
        long long moves = 1;
        for (int i = 0; i < d; i++) moves = moves * 2;   // 2^d
        cout << "n = " << d << "  ->  moves = 2^" << d << " - 1 = " << moves - 1 << endl;
    }
    return 0;
}
```

**Output**
```
Towers of Hanoi with 3 disks (A -> C, using B):
Move 1: disk 1 from A to C
Move 2: disk 2 from A to B
Move 3: disk 1 from C to B
Move 4: disk 3 from A to C
Move 5: disk 1 from B to A
Move 6: disk 2 from B to C
Move 7: disk 1 from A to C
Total moves = 7

n = 1  ->  moves = 2^1 - 1 = 1
n = 2  ->  moves = 2^2 - 1 = 3
n = 3  ->  moves = 2^3 - 1 = 7
n = 4  ->  moves = 2^4 - 1 = 15
n = 5  ->  moves = 2^5 - 1 = 31
n = 6  ->  moves = 2^6 - 1 = 63
```

**Complexity:** the number of moves doubles for every extra disk → time **O(2ⁿ)**. The recursion
goes `n` levels deep → stack memory **O(n)**.

**Practice question**

**Q27.** For `n = 4` disks (move from A to C using B):
(a) How many moves are needed?
(b) Write the first 3 moves.
(c) In which move does the biggest disk (disk 4) move, and from where to where?

---

## 28. Binary trees: introduction, complete and extended binary trees

**What it is**

Arrays, linked lists, stacks and queues are **linear** — items are in a line, one after another.
A **tree** is a **non-linear** data structure. It stores items in a **hierarchy** (levels), like a
family tree or the folders on your computer.

A **binary tree** is a tree in which **every node has at most 2 children**: a **left child** and a
**right child**. A binary tree is either:
- **empty** (no nodes), or
- a **root** node with a **left subtree** and a **right subtree**, which are also binary trees.

(This definition uses the word "binary tree" inside itself — a tree is a **recursive** structure.
That is why recursion is used so much with trees.)

```
                 A          <- root (level 0)
               /   \
              B     C       <- level 1
             / \     \
            D   E     F     <- level 2   (D, E, F are leaves)
```

**Terminology** (using the tree above)

| Term | Meaning | Example |
|---|---|---|
| **Node** | One item of the tree | A, B, C, D, E, F |
| **Root** | The top node. It has no parent. | A |
| **Parent** | A node that has a child below it | B is the parent of D and E |
| **Child** | A node just below another node | D and E are children of B |
| **Siblings** | Children of the same parent | D and E; B and C |
| **Leaf** (terminal node) | A node with **no** children | D, E, F |
| **Internal node** | A node with at least one child | A, B, C |
| **Edge** | The line joining a parent to a child | A–B |
| **Path** | A sequence of edges from one node to another | A → B → E |
| **Ancestor / Descendant** | Nodes above / below on the same path | A is an ancestor of E; E is a descendant of A |
| **Degree of a node** | Number of children it has (0, 1 or 2 in a binary tree) | degree(B) = 2, degree(C) = 1 |
| **Level** | Root is at level 0; its children at level 1, and so on | E is at level 2 |
| **Depth (height) of the tree** | The **number of levels** = number of nodes on the longest path from the root | 3 |

**Note:** some books count height in **edges**, so they get 1 less (height 2 for the tree above).
In these notes, **depth = number of levels**.

**Useful facts**

| Fact | Formula | Example |
|---|---|---|
| Maximum nodes at level `L` | `2^L` | level 2 → 4 nodes |
| Maximum nodes in a tree of depth `d` | `2^d - 1` | depth 3 → 7 nodes |
| Depth of a **complete** binary tree with `n` nodes | `⌊log₂ n⌋ + 1` | n = 6 → ⌊2.58⌋ + 1 = 3 |

**Complete binary tree**

A binary tree is **complete** if:
1. **every level is full**, except **maybe the last** level, and
2. in the last level, all nodes are **as far left as possible** (no gaps on the left).

If **all** levels (including the last) are full, it is called a **full** (or **perfect**) binary
tree.

```
   Complete                  Complete                  NOT complete
   (and also full)           (last level filled        (gap: C has no left
                              from the left)            child, but has a right one)
        A                         A                         A
      /   \                     /   \                     /   \
     B     C                   B     C                   B     C
    / \   / \                 / \   /                   / \     \
   D   E F   G               D   E F                   D   E     F
```

In a complete binary tree we can **number the nodes** 1, 2, 3, ... level by level, left to right.
Then for the node with number `k`:
- left child = `2k`, right child = `2k + 1`, parent = `⌊k / 2⌋`.

(This numbering is used for the array representation in the next topic.)

**Extended binary tree (2-tree)**

A binary tree is called an **extended binary tree** or **2-tree** if **every node has either 0 or
2 children** (never exactly 1).

- Nodes with **2 children** are called **internal nodes** (drawn as circles `( )`).
- Nodes with **0 children** are called **external nodes** (drawn as squares `[ ]`).

**How to make any binary tree a 2-tree:** wherever a child is **missing** (an empty subtree), add a
new **external node** `[ ]`. The old nodes all become internal nodes.

```
   Binary tree                     Its extended binary tree (2-tree)

        A                                   (A)
      /   \                              /       \
     B     C                          (B)         (C)
    /                                /    \       /   \
   D                              (D)     [ ]   [ ]   [ ]
                                 /   \
                               [ ]   [ ]

                                   Internal nodes N_I = 4   (A, B, C, D)
                                   External nodes N_E = 5
```

**Important fact:** in every 2-tree, **`N_E = N_I + 1`** (external nodes = internal nodes + 1).

Example uses of 2-trees: an **expression tree** like `(A + B) * C` (every operator has exactly two
operands), and the decision tree of a sorting/search algorithm.

**Program**

This program builds the tree from the first diagram using linked nodes (the next topic explains
this representation) and finds a few facts using recursion.

```cpp
#include <iostream>
using namespace std;

struct Node {
    char data;
    Node *left;
    Node *right;
};

// make a new node with no children
Node* newNode(char val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

// total number of nodes
int countNodes(Node *root) {
    if (root == nullptr) return 0;
    return 1 + countNodes(root->left) + countNodes(root->right);
}

// number of leaf nodes (nodes with no child)
int countLeaves(Node *root) {
    if (root == nullptr) return 0;
    if (root->left == nullptr && root->right == nullptr) return 1;
    return countLeaves(root->left) + countLeaves(root->right);
}

// depth = number of levels (longest path from root, counting nodes)
int depth(Node *root) {
    if (root == nullptr) return 0;
    int l = depth(root->left);
    int r = depth(root->right);
    return 1 + (l > r ? l : r);
}

// print every node with its children
void showChildren(Node *root) {
    if (root == nullptr) return;
    cout << root->data << ": left = "
         << (root->left  ? root->left->data  : '-') << ", right = "
         << (root->right ? root->right->data : '-') << endl;
    showChildren(root->left);
    showChildren(root->right);
}

int main() {
    /*        A
            /   \
           B     C
          / \     \
         D   E     F      */
    Node *root = newNode('A');
    root->left = newNode('B');
    root->right = newNode('C');
    root->left->left = newNode('D');
    root->left->right = newNode('E');
    root->right->right = newNode('F');

    showChildren(root);
    cout << "Total nodes = " << countNodes(root) << endl;
    cout << "Leaf nodes  = " << countLeaves(root) << endl;
    cout << "Depth (number of levels) = " << depth(root) << endl;
    return 0;
}
```

**Output**
```
A: left = B, right = C
B: left = D, right = E
D: left = -, right = -
E: left = -, right = -
C: left = -, right = F
F: left = -, right = -
Total nodes = 6
Leaf nodes  = 3
Depth (number of levels) = 3
```

**Practice question**

**Q28.**
(a) A complete binary tree has 20 nodes. What is its depth (number of levels)?
(b) An extended binary tree (2-tree) has 6 internal nodes. How many external nodes does it have?
(c) What is the maximum number of nodes at level 4? And in a whole tree of depth 4?

---

## 29. Memory representation of binary trees

**What it is**

There are **two** ways to store a binary tree in memory:
1. **Linked representation** (using nodes and pointers)
2. **Sequential representation** (using one array)

We will use this tree for both:

```
                 A
               /   \
              B     C
             / \     \
            D   E     F
```

**1. Linked representation**

Each node has **three** parts: the data (`INFO`), the address of the left child (`LEFT`), and the
address of the right child (`RIGHT`). A missing child is `NULL`. A pointer `ROOT` holds the address
of the root node. If `ROOT == NULL`, the tree is empty.

```
                     ROOT
                       |
                       v
                 +----+---+----+
                 |  * | A |  * |
                 +-|--+---+--|-+
           +-------+         +-------+
           v                         v
     +----+---+----+           +----+---+----+
     |  * | B |  * |           |NULL| C |  * |
     +-|--+---+--|-+           +----+---+--|-+
       v         v                         v
 +----+---+----+ +----+---+----+     +----+---+----+
 |NULL| D |NULL| |NULL| E |NULL|     |NULL| F |NULL|
 +----+---+----+ +----+---+----+     +----+---+----+
```

In C++:

```cpp
struct Node {
    char data;      // INFO
    Node *left;     // LEFT  (address of left child)
    Node *right;    // RIGHT (address of right child)
};
Node *root;         // ROOT
```

In books (like Lipschutz), the same idea is shown using **three parallel arrays** `INFO`, `LEFT`,
`RIGHT`, where a "pointer" is just an array index and `0` means NULL:

| Location | INFO | LEFT | RIGHT |
|---|---|---|---|
| 1 | A | 2 | 3 |
| 2 | B | 4 | 5 |
| 3 | C | 0 | 6 |
| 4 | D | 0 | 0 |
| 5 | E | 0 | 0 |
| 6 | F | 0 | 0 |

`ROOT = 1`

**2. Sequential (array) representation**

We use **one array** `TREE[]`. The root goes at index **1**, and for the node at index `k`:

| What | Index |
|---|---|
| Root | `1` |
| Left child of `k` | `2k` |
| Right child of `k` | `2k + 1` |
| Parent of `k` | `⌊k / 2⌋` (integer division `k / 2`) |

A missing node leaves an **empty box** (we write `-`).

```
index:    1    2    3    4    5    6    7
       +----+----+----+----+----+----+----+
TREE:  |  A |  B |  C |  D |  E |  - |  F |
       +----+----+----+----+----+----+----+

C is at 3  ->  left child at 2*3 = 6 (empty),  right child at 2*3+1 = 7 (F)
E is at 5  ->  parent at 5/2 = 2 (B)
```

(If the array starts at index **0** instead, the formulas become: left `2k + 1`, right `2k + 2`,
parent `(k - 1) / 2`.)

**Problem with the array method:** a tree of depth `d` may need up to `2^d - 1` boxes. For a
**skewed** tree (every node has only one child), most boxes stay empty:

```
  A                index:  1   2   3   4   5   6   7
   \                     +---+---+---+---+---+---+---+
    B                    | A | - | B | - | - | - | C |
     \                   +---+---+---+---+---+---+---+
      C             3 nodes, but 7 boxes needed (4 wasted)
```

**Linked vs Sequential**

| Linked representation | Sequential (array) representation |
|---|---|
| Uses pointers `left` and `right` | Uses index formulas `2k`, `2k + 1`, `k / 2` |
| No wasted space for missing nodes | Wastes boxes for missing nodes (very bad for skewed trees) |
| Extra memory for 2 pointers in every node | No memory for pointers |
| Easy to insert / delete nodes | Size is fixed; inserting may need a bigger array |
| Finding the **parent** is hard (no parent pointer) | Finding the parent is easy: `k / 2` |
| Good for **any** binary tree | Best for **complete** binary trees (no gaps) |

**Program**

This program stores the tree in an array (root at index 1), prints the children and parent of
each node using the formulas, and then builds the **linked** version from the array.

```cpp
#include <iostream>
using namespace std;

#define SIZE 8

/* SEQUENTIAL (array) representation, root at index 1.
   '-' means "no node here". Index 0 is not used.
            A                 index 1
          /   \
         B     C              index 2, 3
        / \     \
       D   E     F            index 4, 5, 7   (index 6 is empty)   */
char tree[SIZE] = {' ', 'A', 'B', 'C', 'D', 'E', '-', 'F'};

// LINKED representation
struct Node {
    char data;
    Node *left;
    Node *right;
};

// build the linked tree from the array (recursion!)
Node* build(int k) {
    if (k >= SIZE || tree[k] == '-')       // no node at this index
        return nullptr;
    Node *n = new Node;
    n->data = tree[k];
    n->left  = build(2 * k);              // left child is at 2k
    n->right = build(2 * k + 1);          // right child is at 2k + 1
    return n;
}

void printLinked(Node *root) {
    if (root == nullptr) return;
    cout << root->data << "(L=" << (root->left ? root->left->data : '-')
         << ", R=" << (root->right ? root->right->data : '-') << ")  ";
    printLinked(root->left);
    printLinked(root->right);
}

int main() {
    cout << "Sequential representation:" << endl;
    cout << "Index Node Left(2k) Right(2k+1) Parent(k/2)" << endl;
    for (int k = 1; k < SIZE; k++) {
        if (tree[k] == '-') {
            cout << "  " << k << "    -   (empty box)" << endl;
            continue;
        }
        char l = (2 * k < SIZE)     ? tree[2 * k]     : '-';
        char r = (2 * k + 1 < SIZE) ? tree[2 * k + 1] : '-';
        char p = (k > 1)            ? tree[k / 2]     : '-';
        cout << "  " << k << "    " << tree[k] << "      " << l
             << "         " << r << "           " << p << endl;
    }

    Node *root = build(1);
    cout << endl << "Linked representation (built from the array):" << endl;
    printLinked(root);
    cout << endl;
    return 0;
}
```

**Output**
```
Sequential representation:
Index Node Left(2k) Right(2k+1) Parent(k/2)
  1    A      B         C           -
  2    B      D         E           A
  3    C      -         F           A
  4    D      -         -           B
  5    E      -         -           B
  6    -   (empty box)
  7    F      -         -           C

Linked representation (built from the array):
A(L=B, R=C)  B(L=D, R=E)  D(L=-, R=-)  E(L=-, R=-)  C(L=-, R=F)  F(L=-, R=-)
```

**Practice question**

**Q29.** A binary tree is stored in an array with the root at index 1.
(a) At which indexes are the children of the node at index 6?
(b) At which index is the parent of the node at index 11?
(c) A tree has depth 4. How many array boxes are needed in the worst case?

---

## 30. Tree traversals: in-order, pre-order, post-order

**What it is**

**Traversal** means **visiting every node of the tree exactly once** (for example, to print it).
In a linked list there is only one way (start to end). In a binary tree there are many ways.
The three main ways are named by **when the root is visited**:

| Traversal | Order | Short form |
|---|---|---|
| **Pre-order** | **Root**, Left, Right | N L R |
| **In-order** | Left, **Root**, Right | L N R |
| **Post-order** | Left, Right, **Root** | L R N |

(Left and Right always keep the same order — **left first**. Only the root moves: pre = before,
in = in between, post = after.)

Each of these is written using **recursion**, because the left and right subtrees are also
binary trees.

```
in-order(node):
    if node is NULL: return          // base case
    in-order(node->left)
    print node->data
    in-order(node->right)
```

**Example**

```
                 A
               /   \
              B     C
             / \     \
            D   E     F
               /
              G
```

| Traversal | Result |
|---|---|
| Pre-order (N L R) | `A B D E G C F` |
| In-order (L N R) | `D B G E A C F` |
| Post-order (L R N) | `D G E B F C A` |

**Step-by-step in-order** (L N R)

```
in-order(A)
  in-order(B)
    in-order(D)  -> D has no children: print D
    print B
    in-order(E)
      in-order(G) -> print G
      print E
  print A
  in-order(C)
    (C has no left child)
    print C
    in-order(F) -> print F

Printed: D B G E A C F
```

**Quick tricks to check your answer**
- **Pre-order:** the **first** item is always the **root**.
- **Post-order:** the **last** item is always the **root**.
- **In-order:** the root is somewhere in the middle — everything on its **left** belongs to the
  left subtree, everything on its **right** belongs to the right subtree.

Because of these tricks, **pre-order + in-order** (or **post-order + in-order**) together give
**exactly one** tree. We can rebuild the tree from them.

**Link with Unit 3 (expression tree)**

If we store an expression in a tree (operators inside, operands at the leaves), the three
traversals give the three notations:

```
            *
          /   \
         +     -          Pre-order  = * + A B - C D   (prefix)
        / \   / \         In-order   = A + B * C - D   (infix, without brackets)
       A   B C   D        Post-order = A B + C D - *   (postfix)
```

**Program**

```cpp
#include <iostream>
using namespace std;

struct Node {
    char data;
    Node *left;
    Node *right;
};

Node* newNode(char val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

// PRE-ORDER:  Root, Left, Right
void preorder(Node *root) {
    if (root == nullptr) return;        // base case: empty tree
    cout << root->data << " ";          // 1. visit root
    preorder(root->left);               // 2. left subtree
    preorder(root->right);              // 3. right subtree
}

// IN-ORDER:   Left, Root, Right
void inorder(Node *root) {
    if (root == nullptr) return;
    inorder(root->left);                // 1. left subtree
    cout << root->data << " ";          // 2. visit root
    inorder(root->right);               // 3. right subtree
}

// POST-ORDER: Left, Right, Root
void postorder(Node *root) {
    if (root == nullptr) return;
    postorder(root->left);              // 1. left subtree
    postorder(root->right);             // 2. right subtree
    cout << root->data << " ";          // 3. visit root
}

int main() {
    /*          A
              /   \
             B     C
            / \     \
           D   E     F
              /
             G                 */
    Node *root = newNode('A');
    root->left = newNode('B');
    root->right = newNode('C');
    root->left->left = newNode('D');
    root->left->right = newNode('E');
    root->left->right->left = newNode('G');
    root->right->right = newNode('F');

    cout << "Pre-order  : "; preorder(root);  cout << endl;
    cout << "In-order   : "; inorder(root);   cout << endl;
    cout << "Post-order : "; postorder(root); cout << endl;

    /* Expression tree for (A + B) * (C - D)
                 *
               /   \
              +     -
             / \   / \
            A   B C   D        */
    Node *e = newNode('*');
    e->left = newNode('+');
    e->right = newNode('-');
    e->left->left = newNode('A');
    e->left->right = newNode('B');
    e->right->left = newNode('C');
    e->right->right = newNode('D');

    cout << endl << "Expression tree of (A + B) * (C - D):" << endl;
    cout << "Pre-order  (prefix)  : "; preorder(e);  cout << endl;
    cout << "In-order   (infix)   : "; inorder(e);   cout << endl;
    cout << "Post-order (postfix) : "; postorder(e); cout << endl;
    return 0;
}
```

**Output**
```
Pre-order  : A B D E G C F
In-order   : D B G E A C F
Post-order : D G E B F C A

Expression tree of (A + B) * (C - D):
Pre-order  (prefix)  : * + A B - C D
In-order   (infix)   : A + B * C - D
Post-order (postfix) : A B + C D - *
```

**Complexity:** every node is visited once → time **O(n)**. The recursion goes as deep as the tree
→ stack memory **O(depth)**.

**Practice question**

**Q30.** The pre-order and in-order traversals of a binary tree are:
Pre-order: `A B D G C E H I F`
In-order: `D G B A H E I C F`
Draw the tree and find its **post-order** traversal.

---

## 31. Binary search tree: introduction and searching

**What it is**

A **binary search tree (BST)** is a binary tree in which, for **every** node:
1. all values in its **left subtree** are **smaller** than the node,
2. all values in its **right subtree** are **bigger** than the node,
3. the left and right subtrees are also BSTs.

(Usually, duplicate values are not allowed.)

```
        Valid BST                         NOT a BST

           50                                50
         /    \                            /    \
       30      70                        30      70
      /  \    /  \                      /  \
     20  40  60  80                   20    60   <- 60 is in the LEFT subtree
                                                    of 50, but 60 > 50
```

**Why is it useful?** Searching is fast, like **binary search** on a sorted array. At every node,
we throw away one whole half of the tree.

**Very important property:** the **in-order** traversal of a BST gives the values in **sorted
(ascending) order**. For the valid BST above: `20 30 40 50 60 70 80`.

**Algorithm: search for `key`**

1. Start at the root.
2. If the node is `NULL` → **not found**.
3. If `key == node->data` → **found**.
4. If `key < node->data` → search in the **left** subtree.
5. If `key > node->data` → search in the **right** subtree.

**Example:** search **60** and **35** in the valid BST above.

```
Search 60:   50 -> 60 > 50, go right -> 70 -> 60 < 70, go left -> 60  FOUND (3 comparisons)
Search 35:   50 -> 35 < 50, go left  -> 30 -> 35 > 30, go right -> 40
             -> 35 < 40, go left -> NULL   NOT FOUND
```

**Minimum and maximum**
- **Smallest** value: keep going **left** until there is no left child (20 above).
- **Largest** value: keep going **right** until there is no right child (80 above).

**Program**

(In this program the tree is joined by hand. The next topic shows how to build it with an
`insert()` function.)

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left;
    Node *right;
};

Node* newNode(int val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

// SEARCH using recursion (also prints the path it follows)
Node* search(Node *root, int key) {
    if (root == nullptr) {                      // reached an empty place
        cout << "NULL" << endl;
        return nullptr;
    }
    cout << root->data << " ";
    if (key == root->data)                      // found
        return root;
    if (key < root->data)
        return search(root->left, key);         // smaller -> go LEFT
    else
        return search(root->right, key);        // bigger  -> go RIGHT
}

// SEARCH using a loop (no recursion)
bool searchLoop(Node *root, int key) {
    Node *p = root;
    while (p != nullptr) {
        if (key == p->data) return true;
        if (key < p->data) p = p->left;
        else               p = p->right;
    }
    return false;
}

// smallest value = keep going left; largest value = keep going right
int findMin(Node *root) {
    while (root->left != nullptr) root = root->left;
    return root->data;
}
int findMax(Node *root) {
    while (root->right != nullptr) root = root->right;
    return root->data;
}

int main() {
    /*            50
                /    \
              30      70
             /  \    /  \
            20  40  60  80          */
    Node *root = newNode(50);
    root->left = newNode(30);
    root->right = newNode(70);
    root->left->left = newNode(20);
    root->left->right = newNode(40);
    root->right->left = newNode(60);
    root->right->right = newNode(80);

    cout << "Search 60, path: ";
    if (search(root, 60) != nullptr) cout << "-> found" << endl;

    cout << "Search 35, path: ";
    if (search(root, 35) == nullptr) cout << "35 is not in the tree" << endl;

    cout << "searchLoop(40) = " << (searchLoop(root, 40) ? "found" : "not found") << endl;
    cout << "searchLoop(90) = " << (searchLoop(root, 90) ? "found" : "not found") << endl;

    cout << "Minimum = " << findMin(root) << ", Maximum = " << findMax(root) << endl;
    return 0;
}
```

**Output**
```
Search 60, path: 50 70 60 -> found
Search 35, path: 50 30 40 NULL
35 is not in the tree
searchLoop(40) = found
searchLoop(90) = not found
Minimum = 20, Maximum = 80
```

**Complexity:** search follows one path from the root down, so it takes **O(h)** steps, where `h`
is the depth of the tree.

| Case | Shape of tree | Search time |
|---|---|---|
| Best / average | Balanced (bushy) tree, `h ≈ log₂ n` | **O(log n)** |
| Worst | Skewed tree (like a linked list), `h = n` | **O(n)** |

**Practice question**

**Q31.** The values `45, 25, 65, 15, 35, 55, 75` are inserted into an empty BST in this order.
(a) Draw the BST.
(b) Which nodes are compared when searching for **35**? And for **60**?
(c) What are the minimum and maximum values, and how do you find them?

---

## 32. BST: insertion

**What it is**

To **insert** a new value, we do the **same steps as searching**. When we reach an **empty place**
(`NULL`), the new node goes there. A new node is **always added as a leaf**.

**Algorithm: insert `val`**

1. If the tree (or subtree) is empty → create a new node with `val`. It becomes the root of this
   subtree.
2. If `val < node->data` → insert into the **left** subtree.
3. If `val > node->data` → insert into the **right** subtree.
4. If `val == node->data` → it is a **duplicate**, do not insert.

**Example:** insert `50, 30, 70, 20, 40, 60, 80` one by one.

```
insert 50     insert 30     insert 70       insert 20, 40, 60, 80

   50            50            50                  50
                /             /  \               /    \
              30            30    70           30      70
                                              /  \    /  \
                                             20  40  60  80
```

Now insert **45**:

```
45 < 50  -> go left to 30
45 > 30  -> go right to 40
45 > 40  -> go right: it is NULL, so put 45 here

             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
             \
              45      <- new leaf
```

**The order of insertion changes the shape of the tree**

If the values come in **sorted order** (`10, 20, 30, 40, 50`), every new value goes to the right,
and we get a **skewed tree** (just like a linked list). Then search becomes slow — **O(n)**.

```
 10
   \
    20
      \
       30
         \
          40
            \
             50
```

**Program**

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left;
    Node *right;
};

Node* newNode(int val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

// INSERT using recursion. Returns the (new) root of this subtree.
Node* insert(Node *root, int val) {
    if (root == nullptr)                        // empty place found
        return newNode(val);                    // new node goes here
    if (val < root->data)
        root->left = insert(root->left, val);   // go LEFT
    else if (val > root->data)
        root->right = insert(root->right, val); // go RIGHT
    else
        cout << val << " is already in the tree (duplicate not inserted)" << endl;
    return root;
}

void inorder(Node *root) {
    if (root == nullptr) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

void preorder(Node *root) {
    if (root == nullptr) return;
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

int height(Node *root) {                        // number of levels
    if (root == nullptr) return 0;
    int l = height(root->left), r = height(root->right);
    return 1 + (l > r ? l : r);
}

int main() {
    int values[] = {50, 30, 70, 20, 40, 60, 80};
    Node *root = nullptr;                       // empty tree at the start

    for (int i = 0; i < 7; i++) {
        root = insert(root, values[i]);
        cout << "Inserted " << values[i] << "  -> in-order: ";
        inorder(root);
        cout << endl;
    }

    root = insert(root, 45);
    root = insert(root, 40);                    // duplicate
    cout << "Pre-order : "; preorder(root); cout << endl;
    cout << "In-order  : "; inorder(root);  cout << endl;
    cout << "Levels    : " << height(root) << endl << endl;

    // same values in SORTED order -> a skewed (one-sided) tree
    Node *skew = nullptr;
    for (int i = 1; i <= 5; i++)
        skew = insert(skew, i * 10);
    cout << "Insert 10 20 30 40 50 in order:" << endl;
    cout << "Pre-order : "; preorder(skew); cout << endl;
    cout << "Levels    : " << height(skew) << endl;
    return 0;
}
```

**Output**
```
Inserted 50  -> in-order: 50
Inserted 30  -> in-order: 30 50
Inserted 70  -> in-order: 30 50 70
Inserted 20  -> in-order: 20 30 50 70
Inserted 40  -> in-order: 20 30 40 50 70
Inserted 60  -> in-order: 20 30 40 50 60 70
Inserted 80  -> in-order: 20 30 40 50 60 70 80
40 is already in the tree (duplicate not inserted)
Pre-order : 50 30 20 40 45 70 60 80
In-order  : 20 30 40 45 50 60 70 80
Levels    : 4

Insert 10 20 30 40 50 in order:
Pre-order : 10 20 30 40 50
Levels    : 5
```

(The in-order output is always sorted — that is a quick way to check that the BST is correct.)

**Complexity:** same as searching → **O(h)**: **O(log n)** for a balanced tree, **O(n)** for a
skewed tree.

**Practice question**

**Q32.** Insert these values into an empty BST in this order:
`15, 10, 20, 8, 12, 17, 25, 6, 11`.
Draw the final tree and write its in-order, pre-order and post-order traversals.

---

## 33. BST: deletion

**What it is**

To delete a value, we first **search** for its node. Then there are **three cases**, depending on
how many children the node has. After deletion, the tree must **still be a BST**.

We use this tree:

```
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
                 \
                  65
```

**Case 1: the node is a leaf (no children)** → just remove it (its parent's link becomes `NULL`).

```
Delete 20:
             50                            50
           /    \                        /    \
         30      70          ->        30      70
        /  \    /  \                     \    /  \
       20  40  60  80                    40  60  80
                 \                             \
                  65                            65
```

**Case 2: the node has one child** → connect the node's **parent** directly to the node's
**child** (the child moves up into the node's place).

```
Delete 60 (it has only a right child, 65):
             50                            50
           /    \                        /    \
         30      70          ->        30      70
           \    /  \                     \    /  \
           40  60  80                    40  65  80
                 \
                  65
```

**Case 3: the node has two children** →
1. Find its **in-order successor** = the **smallest value in its right subtree** (go to the right
   child once, then keep going left).
2. **Copy** the successor's value into the node.
3. **Delete the successor** from the right subtree. (The successor has no left child, so this is
   always case 1 or case 2.)

```
Delete 50 (two children).  Right subtree of 50 = {70, 65, 80}. Smallest = 65.
So the in-order successor is 65.

             50                            65
           /    \                        /    \
         30      70          ->        30      70
           \    /  \                     \       \
           40  65  80                    40      80
```

**Why the in-order successor?** It is the **next bigger** value after the deleted one. It is bigger
than everything on the left and smaller than everything else on the right, so the BST rule is
kept.

(We can also use the **in-order predecessor** = the **largest value in the left subtree**. Both are
correct. These notes use the successor.)

**Summary**

| Case | Node has | What to do |
|---|---|---|
| 1 | No child (leaf) | Remove it; parent's link = `NULL` |
| 2 | One child | Replace the node by its child |
| 3 | Two children | Copy the in-order successor's value into it, then delete the successor |

**Program**

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left;
    Node *right;
};

Node* newNode(int val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

Node* insert(Node *root, int val) {
    if (root == nullptr) return newNode(val);
    if (val < root->data)      root->left  = insert(root->left, val);
    else if (val > root->data) root->right = insert(root->right, val);
    return root;
}

// smallest node of a subtree = go left as far as possible
Node* findMin(Node *root) {
    while (root->left != nullptr)
        root = root->left;
    return root;
}

// DELETE using recursion. Returns the (new) root of this subtree.
Node* deleteNode(Node *root, int key) {
    if (root == nullptr) {
        cout << key << " not found" << endl;
        return nullptr;
    }
    if (key < root->data) {
        root->left = deleteNode(root->left, key);       // search LEFT
    } else if (key > root->data) {
        root->right = deleteNode(root->right, key);     // search RIGHT
    } else {
        // found the node to delete

        // CASE 1 and CASE 2: no child, or only one child
        if (root->left == nullptr) {
            Node *child = root->right;    // may be nullptr (case 1)
            delete root;
            return child;                 // child takes the node's place
        }
        if (root->right == nullptr) {
            Node *child = root->left;
            delete root;
            return child;
        }

        // CASE 3: two children
        Node *succ = findMin(root->right);   // in-order successor
        cout << "(" << key << " has two children, in-order successor = "
             << succ->data << ")" << endl;
        root->data = succ->data;             // copy successor's value here
        root->right = deleteNode(root->right, succ->data);  // delete successor
    }
    return root;
}

void inorder(Node *root) {
    if (root == nullptr) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

void preorder(Node *root) {
    if (root == nullptr) return;
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

void show(Node *root) {
    cout << "  Pre-order: "; preorder(root); cout << endl;
    cout << "  In-order : "; inorder(root);  cout << endl;
}

int main() {
    int values[] = {50, 30, 70, 20, 40, 60, 80, 65};
    Node *root = nullptr;
    for (int i = 0; i < 8; i++)
        root = insert(root, values[i]);
    cout << "Starting tree:" << endl;
    show(root);

    cout << "Delete 20 (leaf):" << endl;
    root = deleteNode(root, 20);
    show(root);

    cout << "Delete 60 (one child):" << endl;
    root = deleteNode(root, 60);
    show(root);

    cout << "Delete 50 (two children):" << endl;
    root = deleteNode(root, 50);
    show(root);

    cout << "Delete 99:" << endl;
    root = deleteNode(root, 99);
    return 0;
}
```

**Output**
```
Starting tree:
  Pre-order: 50 30 20 40 70 60 65 80
  In-order : 20 30 40 50 60 65 70 80
Delete 20 (leaf):
  Pre-order: 50 30 40 70 60 65 80
  In-order : 30 40 50 60 65 70 80
Delete 60 (one child):
  Pre-order: 50 30 40 70 65 80
  In-order : 30 40 50 65 70 80
Delete 50 (two children):
(50 has two children, in-order successor = 65)
  Pre-order: 65 30 40 70 80
  In-order : 30 40 65 70 80
Delete 99:
99 not found
```

**Complexity:** finding the node and its successor follows one path down → **O(h)**: **O(log n)**
for a balanced tree, **O(n)** for a skewed tree.

**Practice question**

**Q33.** Take the BST you made in Q32. Delete these values **one after another** and draw the tree
after each deletion: (a) `8` (b) `10` (c) `15`. Say which case each deletion is.

---

## 34. Merge sort

**What it is**

**Merge sort** is a sorting method based on **divide and conquer**:

1. **Divide:** split the array into **two halves**.
2. **Conquer:** sort each half **recursively** (by calling merge sort again).
3. **Combine:** **merge** the two sorted halves into one sorted array.

**Base case:** an array with **0 or 1 item** is already sorted.

(Merging two sorted arrays was done in Unit 1, topic 9. Merge sort just uses that idea again and
again.)

**Example:** `[38 27 43 3 9 82 10]` (`mid = (low + high) / 2`)

```
                    [38 27 43 3 9 82 10]
                    /                  \
           [38 27 43 3]              [9 82 10]          DIVIDE
            /        \                /      \
        [38 27]    [43 3]         [9 82]    [10]
        /    \     /    \         /    \
     [38]  [27]  [43]  [3]      [9]  [82]
        \    /     \    /         \    /
        [27 38]    [3 43]         [9 82]    [10]          MERGE
            \        /                \      /
           [3 27 38 43]              [9 10 82]
                    \                  /
                  [3 9 10 27 38 43 82]
```

**How one merge works** — merging `[3 27 38 43]` and `[9 10 82]`:
compare the **front** items of both parts, copy the **smaller** one, and move ahead in that part.

| Left part | Right part | Compare | Result so far |
|---|---|---|---|
| **3** 27 38 43 | **9** 10 82 | 3 < 9 → take 3 | 3 |
| **27** 38 43 | **9** 10 82 | 9 < 27 → take 9 | 3 9 |
| **27** 38 43 | **10** 82 | 10 < 27 → take 10 | 3 9 10 |
| **27** 38 43 | **82** | 27 < 82 → take 27 | 3 9 10 27 |
| **38** 43 | **82** | 38 < 82 → take 38 | 3 9 10 27 38 |
| **43** | **82** | 43 < 82 → take 43 | 3 9 10 27 38 43 |
| (empty) | **82** | copy what is left | 3 9 10 27 38 43 82 |

**Algorithm**

```
MERGE-SORT(a, low, high):
    if low >= high: return                 // 0 or 1 item
    mid = (low + high) / 2
    MERGE-SORT(a, low, mid)
    MERGE-SORT(a, mid + 1, high)
    MERGE(a, low, mid, high)               // join the two sorted halves
```

**Program**

```cpp
#include <iostream>
using namespace std;

void printPart(int a[], int low, int high) {
    cout << "[";
    for (int i = low; i <= high; i++) {
        cout << a[i];
        if (i < high) cout << " ";
    }
    cout << "]";
}

// MERGE two sorted parts: a[low..mid] and a[mid+1..high]
void merge(int a[], int low, int mid, int high) {
    int temp[50];
    int i = low;          // walks the left part
    int j = mid + 1;      // walks the right part
    int k = 0;            // walks temp

    cout << "Merge ";
    printPart(a, low, mid);
    cout << " and ";
    printPart(a, mid + 1, high);

    while (i <= mid && j <= high) {      // pick the smaller front item
        if (a[i] <= a[j]) temp[k++] = a[i++];
        else              temp[k++] = a[j++];
    }
    while (i <= mid)  temp[k++] = a[i++];  // copy what is left
    while (j <= high) temp[k++] = a[j++];

    for (int t = 0; t < k; t++)          // copy back into a[]
        a[low + t] = temp[t];

    cout << " -> ";
    printPart(a, low, high);
    cout << endl;
}

// MERGE SORT using recursion
void mergeSort(int a[], int low, int high) {
    if (low >= high)                     // base case: 0 or 1 item is already sorted
        return;
    int mid = (low + high) / 2;
    mergeSort(a, low, mid);              // sort the left half
    mergeSort(a, mid + 1, high);         // sort the right half
    merge(a, low, mid, high);            // join the two sorted halves
}

int main() {
    int a[] = {38, 27, 43, 3, 9, 82, 10};
    int n = 7;

    cout << "Before: "; printPart(a, 0, n - 1); cout << endl;
    mergeSort(a, 0, n - 1);
    cout << "After : "; printPart(a, 0, n - 1); cout << endl;
    return 0;
}
```

**Output**
```
Before: [38 27 43 3 9 82 10]
Merge [38] and [27] -> [27 38]
Merge [43] and [3] -> [3 43]
Merge [27 38] and [3 43] -> [3 27 38 43]
Merge [9] and [82] -> [9 82]
Merge [9 82] and [10] -> [9 10 82]
Merge [3 27 38 43] and [9 10 82] -> [3 9 10 27 38 43 82]
After : [3 9 10 27 38 43 82]
```

**Complexity**

| | Merge sort |
|---|---|
| Best case | **O(n log n)** |
| Average case | **O(n log n)** |
| Worst case | **O(n log n)** |
| Extra space | **O(n)** (needs a temporary array for merging) |
| Stable? | **Yes** (equal items keep their order, because we use `<=` when merging) |

Why `n log n`? The array is halved again and again, so there are about **log₂ n** levels, and at
each level all `n` items are merged once.

**Practice question**

**Q34.** Sort `[12 11 13 5 6 7]` using merge sort. Show how the array is divided and every merge
step.

---

## 35. Quick sort

**What it is**

**Quick sort** is also a **divide and conquer** sorting method, but it works in a different way:

1. **Choose a pivot** (in these notes: the **last** item).
2. **Partition:** rearrange the array so that all items **smaller** than the pivot come **before**
   it, and all **bigger** items come **after** it. Now the pivot is at its **final sorted
   position**.
3. **Recursively** quick-sort the **left part** and the **right part**.

**Base case:** a part with **0 or 1 item** is already sorted.

(Merge sort does the hard work while **combining**. Quick sort does the hard work while
**dividing** (partition), and needs **no** combine step.)

**Partition (last item as pivot)**

- `pivot = a[high]`, and `i = low - 1` (`i` marks the end of the "smaller than pivot" part).
- For `j` from `low` to `high - 1`: if `a[j] < pivot`, then `i++` and swap `a[i]` and `a[j]`.
- At the end, swap `a[i + 1]` and `a[high]`. The pivot is now at index `i + 1`.

**Example:** first partition of `[40 20 70 10 60 50 30]`, pivot = **30**

| j | a[j] | a[j] < 30? | Action | i | Array |
|---|---|---|---|---|---|
| start | | | | -1 | 40 20 70 10 60 50 30 |
| 0 | 40 | no | — | -1 | 40 20 70 10 60 50 30 |
| 1 | 20 | yes | i = 0, swap a[0], a[1] | 0 | 20 40 70 10 60 50 30 |
| 2 | 70 | no | — | 0 | 20 40 70 10 60 50 30 |
| 3 | 10 | yes | i = 1, swap a[1], a[3] | 1 | 20 10 70 40 60 50 30 |
| 4 | 60 | no | — | 1 | 20 10 70 40 60 50 30 |
| 5 | 50 | no | — | 1 | 20 10 70 40 60 50 30 |
| end | | | swap a[2], a[6] (pivot) | | 20 10 **30** 40 60 50 70 |

Pivot 30 is now at index 2. Left part `[20 10]` is all smaller, right part `[40 60 50 70]` is all
bigger.

**The whole sort**

```
                  [40 20 70 10 60 50 30]          pivot 30
                   /                  \
             [20 10]   30   [40 60 50 70]          pivots 10 and 70
              /                  /
        10 [20]           [40 60 50]   70          pivot 50
                           /     \
                        [40] 50  [60]

Result: 10 20 30 40 50 60 70
```

**Algorithm**

```
QUICK-SORT(a, low, high):
    if low >= high: return                 // 0 or 1 item
    p = PARTITION(a, low, high)            // pivot goes to its final place p
    QUICK-SORT(a, low, p - 1)
    QUICK-SORT(a, p + 1, high)
```

(Some books, like Lipschutz, take the **first** item as the pivot and scan from both ends. The
idea is the same: put the pivot at its correct place, smaller items on one side, bigger on the
other.)

**Program**

```cpp
#include <iostream>
using namespace std;

int n = 7;

void printArray(int a[]) {
    for (int i = 0; i < n; i++)
        cout << a[i] << " ";
    cout << endl;
}

void swap(int &x, int &y) {
    int t = x;
    x = y;
    y = t;
}

// PARTITION: last item is the pivot.
// After this, smaller items are on the left of the pivot,
// bigger items are on the right, and the pivot is at its final place.
int partition(int a[], int low, int high) {
    int pivot = a[high];
    int i = low - 1;                  // end of the "smaller than pivot" part
    for (int j = low; j < high; j++) {
        if (a[j] < pivot) {
            i++;
            swap(a[i], a[j]);         // move the small item to the left part
        }
    }
    swap(a[i + 1], a[high]);          // put the pivot just after the small part
    return i + 1;                     // final position of the pivot
}

// QUICK SORT using recursion
void quickSort(int a[], int low, int high) {
    if (low >= high)                  // base case: 0 or 1 item
        return;
    int p = partition(a, low, high);
    cout << "Pivot " << a[p] << " placed at index " << p << ": ";
    printArray(a);
    quickSort(a, low, p - 1);         // sort the left part
    quickSort(a, p + 1, high);        // sort the right part
}

int main() {
    int a[] = {40, 20, 70, 10, 60, 50, 30};

    cout << "Before: ";
    printArray(a);
    quickSort(a, 0, n - 1);
    cout << "After : ";
    printArray(a);
    return 0;
}
```

**Output**
```
Before: 40 20 70 10 60 50 30
Pivot 30 placed at index 2: 20 10 30 40 60 50 70
Pivot 10 placed at index 0: 10 20 30 40 60 50 70
Pivot 70 placed at index 6: 10 20 30 40 60 50 70
Pivot 50 placed at index 4: 10 20 30 40 50 60 70
After : 10 20 30 40 50 60 70
```

**Complexity**

| | Quick sort |
|---|---|
| Best case | **O(n log n)** — the pivot splits the array into two equal halves every time |
| Average case | **O(n log n)** |
| Worst case | **O(n²)** — the pivot is always the smallest or biggest item (for example, the array is **already sorted** and we pick the last item) |
| Extra space | **O(log n)** on average for the recursion stack (**O(n)** in the worst case). No extra array — it sorts **in place** |
| Stable? | **No** (swaps can change the order of equal items) |

**Merge sort vs Quick sort**

| Merge sort | Quick sort |
|---|---|
| Divides into two **equal** halves (by position) | Divides around a **pivot** (parts may be unequal) |
| Hard work is in the **merge** (combine) step | Hard work is in the **partition** (divide) step |
| **O(n log n)** in all cases | **O(n log n)** average, **O(n²)** worst |
| Needs **O(n)** extra memory | Sorts **in place** (only stack memory) |
| **Stable** | **Not stable** |
| Good for linked lists and very large data | Usually the fastest in practice for arrays |

**Practice question**

**Q35.** Sort `[24 9 29 14 19 27]` using quick sort (last item as pivot). Show the array after each
partition. What happens to quick sort if the array is **already sorted**?

---
---

# Answers

**Q26.**
```cpp
#include <iostream>
using namespace std;

// x^n = x * x^(n-1),  and  x^0 = 1
int power(int x, int n) {
    cout << "power(" << x << ", " << n << ") called" << endl;
    if (n == 0)                       // base case
        return 1;
    return x * power(x, n - 1);       // recursive case
}

int main() {
    int r = power(2, 4);
    cout << "2^4 = " << r << endl;
    return 0;
}
```

**Output**
```
power(2, 4) called
power(2, 3) called
power(2, 2) called
power(2, 1) called
power(2, 0) called
2^4 = 16
```

5 calls are made: `power(2,4) → power(2,3) → power(2,2) → power(2,1) → power(2,0)`.
`power(2,0)` is the base case and returns 1. Then the answers come back:
`2 × 1 = 2`, `2 × 2 = 4`, `2 × 4 = 8`, `2 × 8 = 16`.

**Q27.**
(a) Moves = `2⁴ - 1` = **15**.
(b) The top 3 disks must first go to **B**, so the first moves are:
Move 1: disk 1 A → B,  Move 2: disk 2 A → C,  Move 3: disk 1 B → C.
(c) The biggest disk moves exactly in the middle: the first `2³ - 1 = 7` moves put disks 1–3 on B,
so **move 8** is **disk 4 from A to C**. (Checked with the Hanoi program for n = 4.)

**Q28.**
(a) Depth = `⌊log₂ 20⌋ + 1` = `4 + 1` = **5** levels. (4 full levels hold only 15 nodes, so a 5th
level is needed.)
(b) `N_E = N_I + 1` = `6 + 1` = **7** external nodes.
(c) Maximum nodes at level 4 = `2⁴` = **16**. Maximum nodes in a tree of depth 4 = `2⁴ - 1` =
**15** (levels 0 to 3: 1 + 2 + 4 + 8).

**Q29.**
(a) Left child at `2 × 6` = **12**, right child at `2 × 6 + 1` = **13**.
(b) Parent at `11 / 2` = **5** (integer division).
(c) A tree of depth 4 can have up to `2⁴ - 1` = **15** nodes, so we need **15** boxes (indexes 1
to 15), even if many of them stay empty.

**Q30.** The first item of pre-order (`A`) is the root. In the in-order, `D G B` is on the left of
`A` (left subtree) and `H E I C F` is on the right (right subtree). Repeating this for every
subtree gives:

```
            A
          /   \
         B     C
        /     / \
       D     E   F
        \   / \
         G H   I
```

Post-order (L R N) = **`G D B H I E F C A`**. (Checked by a program that rebuilds the tree.)

**Q31.**
(a)
```
            45
          /    \
        25      65
       /  \    /  \
      15  35  55  75
```
(b) Search 35: **45 → 25 → 35** (found, 3 comparisons).
Search 60: **45 → 65 → 55 → NULL** (60 > 45 go right, 60 < 65 go left, 60 > 55 go right, which is
empty) → **not found**.
(c) Minimum = **15** (keep going left from the root), maximum = **75** (keep going right).

**Q32.**
```
            15
          /    \
        10      20
       /  \    /  \
      8   12  17  25
     /   /
    6   11
```

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node *left;
    Node *right;
};

Node* newNode(int val) {
    Node *n = new Node;
    n->data = val;
    n->left = nullptr;
    n->right = nullptr;
    return n;
}

Node* insert(Node *root, int val) {
    if (root == nullptr) return newNode(val);
    if (val < root->data)      root->left  = insert(root->left, val);
    else if (val > root->data) root->right = insert(root->right, val);
    return root;
}

void inorder(Node *root) {
    if (root == nullptr) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

void preorder(Node *root) {
    if (root == nullptr) return;
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

void postorder(Node *root) {
    if (root == nullptr) return;
    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

int main() {
    int values[] = {15, 10, 20, 8, 12, 17, 25, 6, 11};
    Node *root = nullptr;
    for (int i = 0; i < 9; i++)
        root = insert(root, values[i]);

    cout << "In-order   : "; inorder(root);   cout << endl;
    cout << "Pre-order  : "; preorder(root);  cout << endl;
    cout << "Post-order : "; postorder(root); cout << endl;
    return 0;
}
```

**Output**
```
In-order   : 6 8 10 11 12 15 17 20 25
Pre-order  : 15 10 8 6 12 11 20 17 25
Post-order : 6 8 11 12 10 17 25 20 15
```

**Q33.** (Checked with the deletion program.)

(a) Delete **8** — **case 2** (one child, 6). 6 takes the place of 8.
```
            15
          /    \
        10      20
       /  \    /  \
      6   12  17  25
         /
        11
```
(b) Delete **10** — **case 3** (two children). In-order successor = smallest in the right subtree
`{12, 11}` = **11**. Copy 11 into the node, then delete the old 11 (a leaf).
```
            15
          /    \
        11      20
       /  \    /  \
      6   12  17  25
```
(c) Delete **15** (the root) — **case 3**. In-order successor = smallest in the right subtree
`{20, 17, 25}` = **17**. Copy 17 into the root, then delete the old 17 (a leaf).
```
            17
          /    \
        11      20
       /  \       \
      6   12      25
```
Pre-order of the final tree: `17 11 6 12 20 25`, in-order: `6 11 12 17 20 25` (still sorted).

**Q34.**
```
                [12 11 13 5 6 7]
                /              \
         [12 11 13]          [5 6 7]
          /     \            /     \
      [12 11]  [13]       [5 6]   [7]
       /   \               /  \
    [12]  [11]           [5]  [6]
```

Merge steps (exact output of the merge sort program with this array):
```
Merge [12] and [11] -> [11 12]
Merge [11 12] and [13] -> [11 12 13]
Merge [5] and [6] -> [5 6]
Merge [5 6] and [7] -> [5 6 7]
Merge [11 12 13] and [5 6 7] -> [5 6 7 11 12 13]
```
Sorted: **`5 6 7 11 12 13`**.

**Q35.** (Exact output of the quick sort program with this array.)
```
Before: 24 9 29 14 19 27
Pivot 27 placed at index 4: 24 9 14 19 27 29
Pivot 19 placed at index 2: 9 14 19 24 27 29
Pivot 14 placed at index 1: 9 14 19 24 27 29
After : 9 14 19 24 27 29
```
First partition (pivot 27): 24, 9, 14, 19 are smaller and move to the left; 29 is bigger; then
27 is swapped into index 4. The parts `[24]` and `[29]` that have only one item are already
sorted, so no partition is printed for them.

If the array is **already sorted** and we take the last item as the pivot, the pivot is always the
**biggest** item. Every partition then gives one part with `n - 1` items and one **empty** part.
So there are `n` levels of recursion with about `n` comparisons each → **O(n²)**, the **worst
case**. (Choosing the middle item or a random item as the pivot avoids this.)

---

[Back to top](#dsa--unit-4)
