# DSA — Question Bank (Units 1 to 6)

Basic to advanced questions for practice. All coding here is in **C++**, same as class.
(Note: in the DSA MCQ exam, code snippets are given in **C** — practice that separately in the
[MCQ folder](../MCQ/).)

Short answers for the theory questions are at the [end of this file](#answers).
Coding questions have no fixed answer — check your output against what the question asks.

---

## Unit 1

### 1. Basic concepts and notations

**Basic**
1. What is an algorithm? Give one real-life example (not a computer example) of a step-by-step
   process.
2. Name the five qualities of a good algorithm.
3. What is the difference between an algorithm and a program?

**Intermediate**
4. What is "pseudocode"? Why do we write pseudocode before writing the actual program?
5. Write the algorithm (in steps) to find the largest of three numbers.

**Advanced**
6. Write a C++ program to find the largest of three numbers, based on the algorithm you wrote
   above.

### 2. Complexity analysis: time, space and trade-off

**Basic**
1. What is time complexity? What is space complexity?
2. What is meant by "space-time trade-off"?

**Intermediate**
3. Which is generally more important to optimize on a mobile phone with little memory — time or
   space? Why?
4. Write a C++ program to find the sum of first `n` natural numbers in two ways: (a) using a loop,
   (b) using the direct formula `n*(n+1)/2`. Which one has better time complexity?

**Advanced**
5. A program stores results in a table so it never repeats the same calculation twice (this is
   called memoization/caching). Does it save time or space, and what does it cost in return?

### 3. Big-O, Omega and Theta notation

**Basic**
1. What does Big-O (`O`) notation represent?
2. What does Omega (`Ω`) notation represent?
3. What does Theta (`Θ`) notation represent?

**Intermediate**
4. Give the time complexity (Big-O) of:
   (a) a single loop running `n` times
   (b) two nested loops each running `n` times
   (c) accessing one array element by index
   (d) binary search on a sorted array of `n` elements

**Advanced**
5. For linear search, what is the best case (Ω) and what is the worst case (O)? Explain when each
   happens.

### 4. Basic data structures

**Basic**
1. What is a data structure? Give three examples.
2. What is the difference between a linear and a non-linear data structure?
3. What do LIFO and FIFO stand for? Which data structure uses each?

**Intermediate**
4. Give one real-life example each for a stack and a queue.
5. Is an array linear or non-linear? Is a tree linear or non-linear?

**Advanced**
6. A browser's "back button" feature and a printer's "print queue" feature use two different data
   structures. Name each data structure and explain why it fits.

### 5. Linear arrays and memory representation

**Basic**
1. What is a linear array?
2. What does LB (lower bound) and UB (upper bound) mean for an array?
3. Write the formula to find the address of the `i`-th element of a 1-D array, given the base
   address and the size `w` of one element.

**Intermediate**
4. An array `A[10]` has base address `1000` and each element takes `4` bytes. Find the address of
   `A[6]`.
5. Write a C++ program that declares an array of 5 integers, takes input, and prints the address
   of each element using `&`.

**Advanced**
6. An array `A[1..20]` is stored with base address `2000`, and each element is `4` bytes. Find the
   address of `A[15]`, showing every step of the formula.

### 6. Array operations: traversal, insertion, deletion

**Basic**
1. What is traversal in an array?
2. What is insertion in an array? What is deletion?
3. Why does inserting or deleting the first element of an array cost more than doing so for the
   last element?

**Intermediate**
4. Write a C++ program that inserts a new element at a given position in an array (shifting
   later elements to the right).
5. Write a C++ program that deletes an element from a given position in an array (shifting later
   elements to the left).

**Advanced**
6. Write a C++ program that traverses an array and deletes **all** occurrences of a given value
   (not just the first one found).

### 7. Searching: linear search and binary search

**Basic**
1. What is linear search? What is binary search?
2. Does binary search need the array to be sorted first? Why?

**Intermediate**
3. Write a C++ program for linear search that returns the position of a given number in an array
   (or −1 if not found).
4. Write a C++ program for binary search (iterative, using `low`, `high`, `mid`) that returns the
   position of a given number.

**Advanced**
5. For an array of 1,000,000 elements, roughly how many comparisons will binary search need in
   the worst case, compared to linear search? (Use the Big-O idea, not an exact count.)

### 8. Sorting: bubble, insertion and selection sort

**Basic**
1. What is sorting? Name three sorting techniques you have studied.
2. In bubble sort, what is a "swap", and what does one full pass do?

**Intermediate**
3. Write a C++ program for bubble sort on an array of integers.
4. Write a C++ program for selection sort on an array of integers.

**Advanced**
5. Write a C++ program for insertion sort on an array of integers.
6. Which of bubble sort, insertion sort and selection sort would you call the "simplest to
   understand", and which does the least number of swaps in general? Explain in 2 lines.

### 9. Merging two arrays

**Basic**
1. What does "merging" two arrays mean?
2. Do the two arrays need to be sorted before merging into one sorted array?

**Intermediate**
3. Write a C++ program to merge two **sorted** arrays into one sorted array (without sorting the
   result afterwards — merge them directly using two pointers).

**Advanced**
4. Write a C++ program that merges two sorted arrays into one sorted array **without duplicate
   values** (if a number appears in both arrays, it should appear only once in the result).

---

## Unit 2

### 10. Linked lists — introduction and memory representation

**Basic**
1. What is a linked list? How is it different from an array?
2. What is a "node" in a linked list? What two parts does it usually have?
3. What is the "head" of a linked list?

**Intermediate**
4. Give two advantages of a linked list over an array. Give one disadvantage.
5. In an array, memory is contiguous (one block, side by side). Is memory for a linked list also
   contiguous? Explain.

**Advanced**
6. Write a C++ `struct Node` with an `int data` and a `Node* next`. Create three nodes by hand
   (without a loop) and link them together to form a list of 3 nodes.

### 11. Allocation and traversal

**Basic**
1. Which C++ operator is used to create (allocate) a new node dynamically?
2. What does it mean to "traverse" a linked list?
3. How do you know you have reached the end of a singly linked list?

**Intermediate**
4. Write a C++ program that creates a linked list of `n` integers entered by the user (using
   `new` for each node) and then prints all the values.

**Advanced**
5. Write a C++ function `countNodes()` that traverses a linked list and returns how many nodes it
   has.

### 12. Insertion in a linked list

**Basic**
1. Name the three places where a new node can be inserted in a linked list.
2. What must be updated first when inserting a node at the **beginning** of the list — the new
   node's `next`, or the `head`?

**Intermediate**
3. Write a C++ function to insert a new node **at the beginning** of a linked list.
4. Write a C++ function to insert a new node **at the end** of a linked list.

**Advanced**
5. Write a C++ function to insert a new node **after a given position** (e.g. after the 3rd node)
   in a linked list.

### 13. Deletion in a linked list

**Basic**
1. Name the three places from where a node can be deleted in a linked list.
2. Which C++ keyword is used to free the memory of a deleted node?

**Intermediate**
3. Write a C++ function to delete the **first** node of a linked list.
4. Write a C++ function to delete the **last** node of a linked list.

**Advanced**
5. Write a C++ function to delete a node **with a given value** anywhere in the linked list
   (handle the case where the value is not found, and the case where it is the first node).

### 14. Header linked lists: grounded and circular

**Basic**
1. What is a "header linked list"? What extra node does it have compared to a normal linked
   list?
2. What is a "grounded" header linked list?
3. What is a "circular" header linked list?

**Intermediate**
4. In a circular linked list, what does the `next` pointer of the **last** node point to (instead
   of `NULL`)?
5. Give one advantage of a circular linked list over a normal (grounded) singly linked list.

**Advanced**
6. Write a C++ program that creates a small circular linked list (3 nodes) and traverses it
   exactly once, printing each node's data (careful: the loop condition cannot be `while (p != NULL)`
   here — explain why, in a comment).

### 15. Two-way (doubly) linked lists

**Basic**
1. What is a two-way (doubly) linked list? What extra pointer does each node have, compared to a
   singly linked list?
2. Can you traverse a doubly linked list backwards (from the last node to the first)? Can you do
   this with a singly linked list?

**Intermediate**
3. Write a C++ `struct Node` for a doubly linked list, with `data`, `prev` and `next`.
4. Write a C++ function to insert a new node **at the beginning** of a doubly linked list
   (remember to update both `prev` and `next` links).

**Advanced**
5. Write a C++ function to delete a given node from a doubly linked list, updating the links of
   its previous and next nodes so the list stays connected.
6. Give one advantage of a doubly linked list over a singly linked list, and one disadvantage
   (in terms of memory).

---

## Unit 3

### 16. Stack — introduction and array representation

**Basic**
1. What is a stack? What does LIFO mean?
2. What do `push`, `pop` and `peek` do?
3. What is stack overflow? What is stack underflow?

**Intermediate**
4. In an array stack where `top` starts at `-1`, write the condition for (a) stack full,
   (b) stack empty.
5. Write a C++ program for a stack using an array, with `push()`, `pop()`, `peek()` and
   `display()` functions. Show overflow and underflow messages.

**Advanced**
6. Write a C++ program that uses a stack to reverse a string entered by the user.

### 17. Stack — linked list representation

**Basic**
1. In a linked list stack, which node is the `top`?
2. Can a linked list stack overflow like an array stack? Explain.

**Intermediate**
3. Write a C++ program for a stack using a linked list, with `push()`, `pop()` and `display()`.

**Advanced**
4. Write a C++ program that uses a stack to check whether the brackets in an expression are
   balanced, e.g. `(A+B)*(C-D)` is balanced but `((A+B)` is not.

### 18. Arithmetic expressions and Polish notation

**Basic**
1. What are infix, prefix and postfix notations? Give one example of each.
2. What is Polish notation? What is Reverse Polish notation?
3. Write the precedence of `^`, `*`, `/`, `+`, `-`. Which of them is right-to-left?

**Intermediate**
4. Why do computers prefer postfix (or prefix) expressions over infix expressions?
5. Convert by hand to postfix and prefix: (a) `A * (B + C)` (b) `A + B - C * D`.

**Advanced**
6. Convert by hand to postfix and prefix: `(A + B) * (C - D) / E ^ F`.

### 19. Evaluation of postfix and prefix expressions

**Basic**
1. Which data structure is used to evaluate a postfix expression?
2. In postfix evaluation, when an operator comes, we pop two items. Which popped item is the
   **left** operand?

**Intermediate**
3. Evaluate the postfix expression `4 5 + 7 2 - *` step by step, showing the stack.
4. Evaluate the prefix expression `+ * 2 3 / 8 4` step by step, showing the stack.

**Advanced**
5. Write a C++ program to evaluate a postfix expression of single-digit numbers using a stack.

### 20. Transformation: infix to postfix and prefix

**Basic**
1. In infix-to-postfix conversion, what do we do when we see (a) an operand, (b) `(`, (c) `)`?

**Intermediate**
2. Convert `A * (B + C) - D / E` to postfix using a stack. Show the stack and output after
   each symbol.
3. Write the steps to convert an infix expression to prefix using the "reverse" method.

**Advanced**
4. Write a C++ program to convert an infix expression to postfix using a stack (handle `(`, `)`,
   and the operators `+ - * / ^`).

### 21. Queue — introduction and array representation

**Basic**
1. What is a queue? What does FIFO mean?
2. What are `front` and `rear` in a queue? At which end do we insert, and at which end do we
   delete?

**Intermediate**
3. Give two differences between a stack and a queue.
4. Write a C++ program for a queue using an array, with `enqueue()`, `dequeue()` and `display()`.

**Advanced**
5. Explain, with a small diagram, why a simple (linear) array queue can say "full" even when
   there are free boxes in the array.

### 22. Circular queue

**Basic**
1. What is a circular queue? Why do we need it?
2. Write the formula used to move `rear` forward in a circular queue.

**Intermediate**
3. Write the conditions for a circular queue to be (a) full, (b) empty.
4. A circular queue has `MAX = 6`, `front = 4` and `rear = 1`. How many items does it hold?

**Advanced**
5. Write a C++ program for a circular queue using an array, with `enqueue()`, `dequeue()` and
   `display()`.

### 23. Queue — linked list representation

**Basic**
1. In a linked list queue, which pointer is used for insertion and which for deletion?
2. Why do we keep a separate `rear` pointer in a linked list queue?

**Intermediate**
3. Write a C++ program for a queue using a linked list, with `enqueue()`, `dequeue()` and
   `display()`.

**Advanced**
4. In `dequeue()`, when the last node is deleted, what must happen to `rear`? What bug appears if
   we forget it?

### 24. Priority queues

**Basic**
1. What is a priority queue? Give one real-life example.
2. In a priority queue, if two items have the same priority, which one is deleted first?

**Intermediate**
3. Name two ways to represent a priority queue in memory.
4. Items `X(3), Y(1), Z(2), W(1)` are inserted (smaller number = higher priority). Write the order
   in which they are deleted.

**Advanced**
5. Write a C++ program for a priority queue using a linked list that is kept sorted by priority.

### 25. Deques

**Basic**
1. What is a deque? Name its four operations.
2. What is an input-restricted deque? What is an output-restricted deque?

**Intermediate**
3. In a circular array deque, write the formula to move `front` one step back in `insertFront()`.
   Why do we add `MAX` before taking `%`?

**Advanced**
4. Write a C++ program for a deque using a circular array, with `insertFront()`, `insertRear()`,
   `deleteFront()`, `deleteRear()` and `display()`.
5. Explain how a deque can be used as a stack and also as a queue.

---

## Unit 4

### 26. Introduction to recursion

**Basic**
1. What is recursion? What is a recursive function?
2. What are the base case and the recursive case? What happens if there is no base case?

**Intermediate**
3. Which data structure is used by the computer to handle recursive calls? Show the calls made
   for `fact(3)` and how the answers come back.
4. Write a recursive C++ function to find the sum of the digits of a number (e.g. `1234 → 10`).

**Advanced**
5. Give three differences between recursion and iteration.
6. Write a recursive C++ function for the n-th Fibonacci number. Draw the call tree for `fib(4)`
   and count the calls. Why is this method slow?

### 27. Towers of Hanoi

**Basic**
1. State the three rules of the Towers of Hanoi puzzle.
2. How many moves are needed for `n` disks? Find the moves for `n = 3` and `n = 5`.

**Intermediate**
3. Write the three recursive steps to move `n` disks from peg A to peg C using peg B.
4. Write all the moves for `n = 3` disks (A to C using B).

**Advanced**
5. Write a C++ program for Towers of Hanoi using recursion that prints every move and the total
   number of moves.
6. Show that the number of moves `T(n)` follows `T(n) = 2T(n-1) + 1`, and that this gives
   `T(n) = 2ⁿ - 1`.

### 28. Binary trees — introduction, complete and extended binary trees

**Basic**
1. What is a binary tree? Why is a tree called a non-linear data structure?
2. Define: root, leaf, sibling, level, and depth of a tree.

**Intermediate**
3. What is a complete binary tree? Draw one complete and one non-complete binary tree with 6
   nodes.
4. What is the maximum number of nodes at level `L`, and in a tree of depth `d`?

**Advanced**
5. What is an extended binary tree (2-tree)? What are internal and external nodes? Convert a
   small binary tree of your choice into a 2-tree and check that `N_E = N_I + 1`.
6. Write a C++ program that builds a binary tree using linked nodes and prints the total number
   of nodes, the number of leaves, and the depth using recursion.

### 29. Memory representation of binary trees

**Basic**
1. Name the two ways to represent a binary tree in memory.
2. What three parts does a node have in the linked representation?

**Intermediate**
3. In the sequential (array) representation with the root at index 1, write the index of the
   left child, right child and parent of the node at index `k`. Also write them for an array that
   starts at index 0.
4. Why is the array representation bad for a skewed tree? Show with a small example.

**Advanced**
5. Give four differences between the linked and the sequential representation.
6. Write a C++ program that stores a binary tree in an array (root at index 1) and prints the
   children and parent of every node.

### 30. Tree traversals — in-order, pre-order, post-order

**Basic**
1. What is tree traversal? Write the order of visiting nodes in pre-order, in-order and
   post-order.

**Intermediate**
2. Draw the expression tree for `(A + B) * (C - D)` and write its pre-order, in-order and
   post-order traversals. How are they related to prefix, infix and postfix?
3. Write recursive C++ functions for pre-order, in-order and post-order traversal.

**Advanced**
4. The in-order traversal is `D B E A F C G` and the pre-order traversal is `A B D E C F G`.
   Draw the tree and write its post-order traversal.
5. Can we build a unique tree from only the pre-order and post-order traversals? Explain.

### 31. Binary search tree — introduction and searching

**Basic**
1. What is a binary search tree? Write its rules.
2. Which traversal of a BST gives the values in sorted order?

**Intermediate**
3. Write the steps to search for a key in a BST. Show the path followed when searching for 40 in
   the BST made from `50, 30, 70, 20, 40, 60, 80`.
4. How do you find the smallest and the largest value in a BST?

**Advanced**
5. What is the best-case and worst-case time for searching in a BST? When does the worst case
   happen?
6. Write a C++ program to search for a key in a BST, both recursively and using a loop.

### 32. BST — insertion

**Basic**
1. Where is a new node always added in a BST — as a leaf or as an internal node?

**Intermediate**
2. Insert `40, 20, 60, 10, 30, 50, 70, 35` into an empty BST. Draw the tree and write its
   in-order traversal.
3. What happens if the values are inserted in sorted order (e.g. `10, 20, 30, 40`)? Draw the tree.

**Advanced**
4. Write a recursive C++ function to insert a value into a BST (do not insert duplicates). Use it
   to build a BST and print its in-order traversal.

### 33. BST — deletion

**Basic**
1. What are the three cases of deleting a node from a BST?

**Intermediate**
2. What is the in-order successor of a node? How do we find it?
3. In the BST made from `50, 30, 70, 20, 40, 60, 80`, delete 30 and then 50. Draw the tree after
   each deletion.

**Advanced**
4. Write a recursive C++ function to delete a node from a BST, handling all three cases.
5. Why does using the in-order successor (or predecessor) keep the BST property correct?

### 34. Merge sort

**Basic**
1. What is the divide and conquer method? Name its three steps.
2. What is the base case of merge sort?

**Intermediate**
3. Sort `[8 3 5 1 9 2]` using merge sort. Show every divide and merge step.
4. Write the time complexity of merge sort in the best, average and worst case. How much extra
   memory does it need?

**Advanced**
5. Write a C++ program for merge sort using recursion.
6. Is merge sort stable? Why does using `<=` (and not `<`) while merging matter?

### 35. Quick sort

**Basic**
1. What is a pivot in quick sort? What does the partition step do?

**Intermediate**
2. Do one partition of `[50 20 80 10 40 30]` using the last item as the pivot. Show the array
   after each swap.
3. Write the best, average and worst case time of quick sort. When does the worst case happen?

**Advanced**
4. Write a C++ program for quick sort using recursion (last item as pivot).
5. Give four differences between merge sort and quick sort.

---

## Unit 5

### 36. Heaps — introduction

**Basic**
1. What is a heap? Which two rules must every heap follow?
2. What is a complete binary tree? Draw one complete and one not complete binary tree.
3. What is the difference between a max-heap and a min-heap? Where is the largest item in a
   max-heap?

**Intermediate**
4. A heap is stored in an array with index starting from `0`. Write the formulas for the parent,
   left child and right child of the node at index `i`.
5. Is the array `[100, 80, 90, 85, 70]` a max-heap? Explain using the index formulas.

**Advanced**
6. Write a C++ function `bool isMaxHeap(int arr[], int n)` that checks whether an array is a
   max-heap. Test it on two arrays: one that is a max-heap and one that is not.

### 37. Heap insertion

**Basic**
1. When a new item is inserted into a heap, where is it placed first?
2. What is "reheap up" (bubble up)?

**Intermediate**
3. Insert the keys `5, 3, 17, 10, 84, 19, 6, 22, 9` one by one into an empty max-heap. Write the
   final array.
4. What is the time complexity of inserting one item into a heap of `n` items? Why?

**Advanced**
5. Write a C++ program to insert items into a **min-heap** stored in an array. Print the array
   after every insertion.

### 38. Heap deletion

**Basic**
1. Which item is always deleted from a heap?
2. After removing the root, which item is moved to the root's place?

**Intermediate**
3. In "reheap down" for a max-heap, why do we swap with the **bigger** child and not the smaller
   one?
4. Delete the root from the max-heap `[90, 60, 80, 20, 50, 70]`. Show the array after deletion.

**Advanced**
5. Write a C++ program for a **priority queue** using a max-heap, with `insert()`, `deleteMax()`
   and `display()` functions.

### 39. Heap sort

**Basic**
1. Name the two phases of heap sort.
2. What is the time complexity of heap sort in the best, average and worst case?

**Intermediate**
3. In phase 1 (build heap), why do we start heapify from index `n/2 - 1` and not from `n - 1`?
4. Build a max-heap from the array `[4, 10, 3, 5, 1]` using heapify (bottom-up). Write the
   array after the heap is built.

**Advanced**
5. Write a C++ program for heap sort that sorts an array in **descending** order (hint: use a
   min-heap).
6. Is heap sort stable? Does it need extra memory? Compare it with merge sort on these two
   points.

### 40. Hashing — hash table, hash functions and collisions

**Basic**
1. What is hashing? What are a hash table and a hash function?
2. What is a collision in hashing?
3. What is the load factor? Write its formula.

**Intermediate**
4. Find the hash value of the keys `4321` and `9876` (2-digit addresses) using (a) the division
   method with `m = 97`, (b) the mid-square method, (c) the folding method.
5. In the division method, why is the table size `m` usually chosen as a prime number?

**Advanced**
6. Write a C++ program that reads `n` keys, finds the slot of each key using `h(k) = k mod m`,
   and counts how many collisions happen.

### 41. Open hashing (separate chaining)

**Basic**
1. What is separate chaining? Why is it called "open hashing"?
2. In separate chaining, can the load factor be more than 1? Why?

**Intermediate**
3. Insert the keys `23, 43, 13, 27, 33, 19, 9` into a hash table of size `10` using
   `h(k) = k mod 10` and separate chaining (add at the end of the list). Draw the table.
4. Give two advantages and two disadvantages of separate chaining.

**Advanced**
5. Write a C++ program for a hash table using separate chaining, with `insert()`, `search()`,
   `remove()` and `display()` functions.

### 42. Closed hashing — linear probing

**Basic**
1. What is closed hashing (open addressing)? How is it different from separate chaining?
2. Write the formula for linear probing.

**Intermediate**
3. Insert the keys `7, 36, 18, 62, 25, 47` into a hash table of size `11` using
   `h(k) = k mod 11` and linear probing. Show the final table.
4. What is primary clustering? Why does it make search slower?
5. In linear probing, why can't we simply make a slot empty when we delete a key?

**Advanced**
6. Write a C++ program for a hash table using linear probing, with `insert()`, `search()` and
   `remove()` (use a special `DELETED` mark for deleted slots).

### 43. Quadratic probing and double hashing

**Basic**
1. Write the formula for quadratic probing and for double hashing.
2. In double hashing, why must `h2(k)` never be `0`?

**Intermediate**
3. Insert the keys `7, 36, 18, 62, 25, 47` into a hash table of size `11` using
   `h(k) = k mod 11` and **quadratic probing**. Show the final table.
4. Insert the same keys into a table of size `11` using **double hashing** with
   `h1(k) = k mod 11` and `h2(k) = 5 - (k mod 5)`. Show the final table.
5. What is secondary clustering? Which collision method removes both primary and secondary
   clustering?

**Advanced**
6. Write a C++ program that inserts the same keys into three tables using linear probing,
   quadratic probing and double hashing, and prints the total number of probes (slots tried)
   for each method.

---

## Unit 6

### 44. Graphs — introduction, terminology and representation

**Basic**
1. What is a graph? What are vertices and edges?
2. What is the difference between a directed and an undirected graph? What is a weighted graph?
3. Define degree, path and cycle with a small example.

**Intermediate**
4. An undirected graph has 6 vertices and 8 edges. What is the sum of the degrees of all
   vertices? What is the maximum number of edges an undirected graph with `n` vertices can have?
5. Draw the adjacency matrix and the adjacency list of the undirected graph with edges
   `A-B, A-C, B-D, C-D`.
6. Compare the adjacency matrix and the adjacency list (memory, checking an edge, best use).

**Advanced**
7. Write a C++ program that stores a directed graph in an adjacency matrix and prints the
   in-degree and out-degree of every vertex.

### 45. Breadth First Search (BFS)

**Basic**
1. What is BFS? Which data structure does it use?
2. Why do we keep a `visited[]` array in BFS?

**Intermediate**
3. An undirected graph has the edges `A-B, A-D, B-C, B-E, D-E, E-F, C-F`. Write the BFS order
   starting from `A` (take neighbours in alphabetical order). Show the queue after each step.
4. What is the time complexity of BFS with (a) an adjacency list, (b) an adjacency matrix?

**Advanced**
5. Write a C++ program that uses BFS to find the smallest number of edges from a source vertex to
   every other vertex of an unweighted graph.

### 46. Depth First Search (DFS)

**Basic**
1. What is DFS? Which data structure does it use?
2. Give three differences between BFS and DFS.

**Intermediate**
3. For the graph of topic 45, question 3, write the DFS order starting from `A` (take neighbours
   in alphabetical order).
4. Write a recursive C++ function for DFS using an adjacency list.

**Advanced**
5. Write a C++ program that uses DFS to count the number of connected components in an undirected
   graph.
6. Write a C++ program for DFS using your own stack (no recursion). In which order must the
   neighbours be pushed to get the same order as recursive DFS?

### 47. Shortest path — Dijkstra's algorithm

**Basic**
1. What problem does Dijkstra's algorithm solve? Is it greedy?
2. What does "relaxing an edge" mean? Write the relaxation condition.

**Intermediate**
3. An undirected graph has the edges `A-B 7, A-C 9, A-F 14, B-C 10, B-D 15, C-D 11, C-F 2,
   D-E 6, E-F 9`. Find the shortest distance from `A` to every vertex using Dijkstra's algorithm.
   Show the `dist[]` table after each step.
4. Why does Dijkstra's algorithm not work when the graph has negative edge weights? Give a small
   example.

**Advanced**
5. Write a C++ program for Dijkstra's algorithm that also prints the shortest **path** (not just
   the distance) to every vertex. What is its time complexity?

### 48. Bellman-Ford algorithm

**Basic**
1. When should we use Bellman-Ford instead of Dijkstra?
2. How many times does Bellman-Ford relax all the edges? Why that many?

**Intermediate**
3. A directed graph has vertices `A, B, C, D, E` and these edges, checked in this order:
   `A→B -1, A→C 4, B→C 3, B→D 2, B→E 2, D→B 1, D→C 5, E→D -3`. Run Bellman-Ford from `A` and
   find the shortest distances.
4. What is a negative cycle? How does Bellman-Ford detect it?

**Advanced**
5. Write a C++ program for Bellman-Ford using an array of edges (`struct Edge {u, v, w}`). It
   should print the distances, or print a message if a negative cycle is found.

### 49. Floyd-Warshall algorithm

**Basic**
1. What is the all-pairs shortest path problem? Which algorithm solves it?
2. Write the main formula of Floyd-Warshall.

**Intermediate**
3. Find the final shortest distance matrix using Floyd-Warshall for the directed graph whose
   weight matrix is (vertices 1 to 4):
   ```
        1    2    3    4
   1    0    5    ∞   10
   2    ∞    0    3    ∞
   3    ∞    ∞    0    1
   4    ∞    ∞    ∞    0
   ```
4. What is the time and space complexity of Floyd-Warshall? How can it detect a negative cycle?

**Advanced**
5. Write a C++ program for Floyd-Warshall that prints the matrix after every value of `k`.
6. Make a table comparing Dijkstra, Bellman-Ford and Floyd-Warshall (problem solved, negative
   edges, negative cycle detection, time complexity).

---

# Answers

## Unit 1

1. Algorithm = a finite set of clear steps to solve a problem (e.g. a cooking recipe). Five
   qualities: Input, Output, Definiteness, Finiteness, Effectiveness. Algorithm is the idea/plan
   (language independent); a program is that idea written in a specific programming language.
2. Pseudocode = a plain-English, step-by-step description of an algorithm that is not tied to any
   programming language's exact syntax. It helps plan the logic first without worrying about
   compiler errors.
3. Time complexity = how the running time grows as input size grows. Space complexity = how the
   memory used grows as input size grows. Trade-off = you can often use more memory to make a
   program faster, or less memory but make it slower — you balance the two based on what the
   situation needs.
4. On a mobile phone with little memory, **space** usually matters more, because running out of
   memory can crash the app, while being a little slower is usually tolerable. The formula
   `n*(n+1)/2` is `O(1)` — better time complexity than the loop, which is `O(n)`.
5. Memoization saves **time** (avoids repeating the same work) at the cost of extra **space**
   (the table that stores past results).
6. Big-O = worst-case (maximum) time/space an algorithm needs. Omega = best-case (minimum).
   Theta = the case when best and worst are the same (a tight, exact bound).
7. (a) `O(n)`  (b) `O(n²)`  (c) `O(1)`  (d) `O(log n)`.
8. Linear search: best case `Ω(1)` (the item is the very first element checked); worst case
   `O(n)` (the item is last, or not present, so every element is checked).
9. Data structure = a way of organizing and storing data so it can be used efficiently, e.g.
   array, stack, queue. Linear: elements are arranged one after another (array, stack, queue,
   linked list). Non-linear: elements branch out (tree, graph). LIFO = Last In First Out (stack).
   FIFO = First In First Out (queue).
10. Stack real-life example: a stack of plates (last plate placed is the first one removed).
    Queue real-life example: a ticket counter line (first person in line is served first). Array
    is linear; a tree is non-linear.
11. Browser back button → **stack** (the most recently visited page is undone first — LIFO).
    Printer queue → **queue** (the first document sent is the first one printed — FIFO).
12. Linear array = a set of elements of the same type stored in consecutive memory locations, all
    accessed using one variable name and an index. LB/UB = the smallest and largest valid index of
    the array. Address formula: `Address(A[i]) = Base + w × (i − LB)`.
13. `Address(A[6]) = 1000 + 4 × (6 − 0) = 1000 + 24 = 1024` (assuming lower bound 0; if the array
    is 1-indexed, use `(6 − 1)` instead).
14. Traversal = visiting every element of the array once, usually to print or process it.
    Insertion = adding a new element into the array (existing elements after that position shift
    right to make room). Deletion = removing an element from the array (elements after it shift
    left to fill the gap). Inserting/deleting near the **beginning** costs more because more
    elements must shift, compared to the end where nothing (or very little) needs to shift.
15. Binary search needs a **sorted** array because it works by comparing the middle element and
    deciding to search the left half or the right half — this logic is only correct if the array
    is in order.
16. Binary search on 1,000,000 elements needs about `log₂(1,000,000) ≈ 20` comparisons in the
    worst case; linear search could need up to 1,000,000 comparisons. Binary search is dramatically
    faster on large sorted arrays.
17. Sorting = arranging elements in increasing or decreasing order. Three techniques: bubble sort,
    insertion sort, selection sort. In bubble sort, a "swap" exchanges two adjacent elements that
    are in the wrong order; one full pass compares and swaps adjacent elements across the whole
    array, pushing the largest remaining element to its correct position at the end.
18. Selection sort generally does the **fewest swaps** (at most `n−1` swaps, since it swaps only
    once per pass after finding the minimum). Bubble sort is usually considered the **simplest to
    understand** since it is just "compare neighbours and swap".
19. Merging = combining two arrays into one single array. If the goal is a sorted result without
    re-sorting afterwards, then yes — both input arrays must already be sorted so the two-pointer
    merge technique works correctly.

## Unit 2

20. Linked list = a linear data structure where elements (nodes) are linked using pointers,
    instead of being stored in contiguous memory like an array. A node usually has two parts:
    `data` (the value) and `next` (a pointer to the next node). The `head` is a pointer that
    stores the address of the first node of the list.
21. Advantages of a linked list over an array: its size can grow or shrink at runtime (no fixed
    size), and inserting/deleting at the beginning is fast (no shifting needed). Disadvantage: no
    direct/random access — to reach the 5th node you must traverse from the head, one node at a
    time. Linked list memory is **not** contiguous — each node can be anywhere in memory; only the
    `next` pointers connect them logically.
22. `new` is used to dynamically allocate a new node in C++. Traversal = starting at `head` and
    following `next` pointers one by one until the end. You know you've reached the end of a
    singly linked list when the current pointer becomes `NULL`.
23. Three places to insert: at the beginning, at the end, or at a given position (after a specific
    node). When inserting at the beginning, you must first set the **new node's `next`** to point
    to the current `head`, and only then update `head` to point to the new node (doing it in the
    other order would lose the rest of the list).
24. Three places to delete from: the beginning, the end, or a node with a given value/position.
    `delete` is used in C++ to free the memory of a removed node.
25. Header linked list = a linked list that has one extra special "header" node at the front
    (which does not store real data, just acts as a starting anchor). Grounded header linked
    list = the last node's `next` still points to `NULL` as usual. Circular header linked list =
    the last node's `next` points back to the header node instead of `NULL`, forming a circle.
26. In a circular linked list, the **last node's `next`** points back to the **first node** (or the
    header, in a circular header list) instead of `NULL`. Advantage: from any node you can reach
    every other node, and you can keep going around the list endlessly (useful, e.g., for a
    round-robin turn order).
27. Doubly linked list = a linked list where each node has **two** pointers: `prev` (to the
    previous node) and `next` (to the next node), in addition to `data`. This lets you traverse
    both forward and backward, which a singly linked list cannot do (it only has `next`).
    Advantage of doubly linked list: easy backward traversal and easier deletion of a node when you
    already have a pointer to it. Disadvantage: extra memory is used for the additional `prev`
    pointer in every node.

## Unit 3

28. Stack = a linear data structure where items are added and removed from **one end only**,
    called the **top**. LIFO = Last In, First Out (the last item pushed is the first one popped,
    like a pile of plates). `push` adds an item on the top, `pop` removes the top item, and `peek`
    only reads the top item without removing it. Overflow = trying to push into a **full** stack.
    Underflow = trying to pop from an **empty** stack.
29. With `top` starting at `-1`: (a) stack full → `top == MAX - 1`; (b) stack empty →
    `top == -1`. To reverse a string, push every character, then pop them all — the last
    character comes out first, so the string is reversed.
30. In a linked list stack, the **first node** is the `top` (push = insert at beginning, pop =
    delete first node, both fast). It does **not** overflow like an array stack, because there is
    no fixed size — a new node is created with `new` for every push. It can fail only if the
    computer's whole memory runs out. Bracket checking: push every `(`, and for every `)` pop one
    `(`; the brackets are balanced only if we never pop from an empty stack and the stack is empty
    at the end.
31. Infix = operator **between** operands (`A+B`). Prefix = operator **before** operands (`+AB`).
    Postfix = operator **after** operands (`AB+`). Prefix is called **Polish notation**, and
    postfix is called **Reverse Polish notation**. Precedence: `^` (highest), then `*` `/`, then
    `+` `-` (lowest). `^` is **right to left**; the others are left to right.
32. Computers prefer postfix/prefix because they need **no brackets** and **no precedence rules**
    — the order of symbols already shows what to do first, so they can be evaluated in one scan
    using a stack. Conversions: (a) `A*(B+C)` → postfix `ABC+*`, prefix `*A+BC`.
    (b) `A+B-C*D` → postfix `AB+CD*-`, prefix `-+AB*CD`.
33. `(A+B)*(C-D)/E^F` → postfix `AB+CD-*EF^/`, prefix `/*+AB-CD^EF`. (`^` is done first, then `*`
    and `/` from left to right.)
34. A **stack** is used to evaluate postfix. When an operator comes, the **first** popped item is
    the **right** operand and the **second** popped item is the **left** operand.
    `4 5 + 7 2 - *`: push 4, push 5, `+` → 9; push 7, push 2, `-` → 5 (stack: 9 5); `*` → 9 × 5 =
    **45**.
35. Prefix `+ * 2 3 / 8 4` (scan right to left): push 4, push 8, `/` → 8 / 4 = 2; push 3, push 2,
    `*` → 2 × 3 = 6 (stack: 2 6); `+` → 6 + 2 = **8**.
36. Infix to postfix: (a) operand → write it to the output; (b) `(` → push it; (c) `)` → pop
    operators to the output until `(`, then remove the `(`. `A*(B+C)-D/E`:
    `A` → out `A`; `*` → stack `*`; `(` → stack `*(`; `B` → out `AB`; `+` → stack `*(+`;
    `C` → out `ABC`; `)` → out `ABC+`, stack `*`; `-` → pop `*` (higher), out `ABC+*`, stack `-`;
    `D` → out `ABC+*D`; `/` → stack `-/`; `E` → out `ABC+*DE`; end → pop all.
    Postfix = **`ABC+*DE/-`**.
    Infix to prefix (reverse method): (1) reverse the infix and swap `(` with `)`, (2) find the
    postfix of that, (3) reverse the result.
37. Queue = a linear data structure where items are inserted at the **rear** and deleted from the
    **front**. FIFO = First In, First Out (like a ticket line). Differences from a stack: a stack
    is LIFO, a queue is FIFO; a stack uses one end (`top`), a queue uses two ends (`front` and
    `rear`).
38. In a simple (linear) array queue, `rear` only moves forward. After some deletions, `front`
    moves forward and the boxes before it become free, but once `rear == MAX - 1` the queue says
    "full" and those free boxes can never be used again. A **circular queue** fixes this.
39. Circular queue = the last box of the array is joined back to the first box, so `rear` can
    wrap around and reuse free boxes. Move rear: `rear = (rear + 1) % MAX`. Full:
    `(rear + 1) % MAX == front`. Empty: `front == -1`. For `MAX = 6`, `front = 4`, `rear = 1`:
    count = `(1 - 4 + 6) % 6 + 1` = **4** items (indexes 4, 5, 0, 1).
40. In a linked list queue, insertion uses `rear` (add after the last node) and deletion uses
    `front` (remove the first node). We keep `rear` so that insertion does not need to walk
    through the whole list. When the last node is deleted, `rear` must also be set to `NULL`;
    otherwise it points to a deleted node and the next `enqueue()` writes into freed memory, and
    `front` stays `NULL`, so the new item is lost.
41. Priority queue = a queue where each item has a priority, and the item with the **highest
    priority** is deleted first (e.g. a hospital emergency room, CPU job scheduling). Items with
    the **same** priority are deleted in the order they came (FIFO). Two representations: a
    one-way linked list kept sorted by priority, and an array of queues (one queue per priority
    level). (A heap is also used.) For `X(3), Y(1), Z(2), W(1)` the deletion order is
    **Y W Z X**.
42. Deque = double-ended queue: insertion and deletion are allowed at **both** ends. Four
    operations: `insertFront`, `insertRear`, `deleteFront`, `deleteRear`. Input-restricted deque =
    insertion at only one end, deletion at both ends. Output-restricted deque = deletion at only
    one end, insertion at both ends.
43. In `insertFront()`: `front = (front - 1 + MAX) % MAX`. We add `MAX` so that when `front` is
    `0`, it goes back to `MAX - 1` instead of becoming `-1` (an invalid index). A deque works as a
    **stack** if we insert and delete at the **same** end (e.g. `insertRear` + `deleteRear`), and
    as a **queue** if we insert at one end and delete at the other (e.g. `insertRear` +
    `deleteFront`).

## Unit 4

44. Recursion = a function **calls itself** to solve a smaller problem of the same type. Such a
   function is called a **recursive function**. Base case = the stopping condition that gives an
   answer directly with no more calls (e.g. `fact(1) = 1`). Recursive case = the part where the
   function calls itself with a **smaller** input (e.g. `n * fact(n - 1)`). With **no base case**,
   the function calls itself forever, the call memory runs out and the program crashes
   (**stack overflow**).
45. The computer uses a **stack** (the call stack). `fact(3)` calls `fact(2)`, which calls
   `fact(1)`; these are pushed in that order. `fact(1)` returns 1 first (it is on top), then
   `fact(2)` returns `2 × 1 = 2`, then `fact(3)` returns `3 × 2 = 6` (LIFO). Sum of digits:
   base case `n == 0 → 0`; recursive case `n % 10 + sumDigits(n / 10)`. For 1234:
   `4 + 3 + 2 + 1 + 0` = **10**.
46. Recursion vs iteration: (1) recursion = a function calls itself; iteration = a loop repeats
   statements. (2) recursion stops at the base case; iteration stops when the loop condition
   becomes false. (3) recursion uses extra stack memory for every call and is usually slower;
   iteration needs no extra memory for calls. (4) a missing base case gives stack overflow; a wrong
   loop condition gives an infinite loop.
47. Fibonacci: `fib(0) = 0`, `fib(1) = 1`, `fib(n) = fib(n-1) + fib(n-2)`. `fib(4)` makes **9**
   calls: fib(4), fib(3), fib(2), fib(1), fib(0), fib(1), fib(2), fib(1), fib(0). It is slow
   (about `O(2ⁿ)`) because the same values (like `fib(2)`) are found again and again.
48. Rules of Towers of Hanoi: (1) move only one disk at a time; (2) only the top disk of a peg can
   be moved; (3) a bigger disk can never be placed on a smaller disk. Moves needed = `2ⁿ - 1`:
   `n = 3` → **7**, `n = 5` → **31**.
49. To move `n` disks from A to C using B: (1) move the top `n - 1` disks from A to B (using C);
   (2) move the biggest disk from A to C; (3) move the `n - 1` disks from B to C (using A).
   Base case: `n = 1` → move the disk directly. Moves for `n = 3`: A→C, A→B, C→B, A→C, B→A, B→C,
   A→C (7 moves; disk 3 moves in move 4).
50. Steps (1) and (3) each need `T(n-1)` moves and step (2) needs 1 move, so
   `T(n) = 2T(n-1) + 1` with `T(1) = 1`. This gives `T(1) = 1, T(2) = 3, T(3) = 7, T(4) = 15`, ...
   each value is one less than a power of 2, so `T(n) = 2ⁿ - 1`.
51. Binary tree = a tree in which every node has **at most two** children (left and right). It is
   either empty, or a root with a left subtree and a right subtree. A tree is **non-linear**
   because its items are stored in levels (a hierarchy), not in a single line. Root = the top
   node, with no parent. Leaf = a node with no children. Siblings = nodes with the same parent.
   Level = distance from the root (root is level 0). Depth = number of levels in the tree (the
   number of nodes on the longest path from the root).
52. Complete binary tree = every level is completely full **except maybe the last**, and the nodes
   of the last level are **as far left as possible**. Example with 6 nodes: `A(B(D, E), C(F, -))`
   is complete; `A(B(D, E), C(-, F))` is **not** complete (gap on the left of F). Maximum nodes
   at level `L` = `2^L`; maximum nodes in a tree of depth `d` = `2^d - 1`.
53. Extended binary tree (2-tree) = a binary tree in which every node has **either 0 or 2**
    children. Nodes with 2 children are **internal nodes**; nodes with 0 children are **external
    nodes**. To convert a binary tree, add a new external node wherever a child is missing. Always
    `N_E = N_I + 1`. Example: `A(B, C)` has 3 nodes; adding two external nodes under B and two
    under C gives `N_I = 3`, `N_E = 4` = 3 + 1.
54. Two ways: **linked** representation and **sequential (array)** representation. In the linked
    representation every node has three parts: `INFO` (data), `LEFT` (address of the left child)
    and `RIGHT` (address of the right child). A pointer `ROOT` points to the root.
55. Root at index 1: left child = `2k`, right child = `2k + 1`, parent = `⌊k/2⌋`. Root at
    index 0: left child = `2k + 1`, right child = `2k + 2`, parent = `(k - 1) / 2`. The array
    method is bad for a **skewed** tree because empty boxes are kept for every missing node: a
    right-skewed tree A → B → C (3 nodes) uses indexes 1, 3 and 7, so it needs 7 boxes and 4 are
    wasted.
56. Linked vs sequential: (1) linked uses pointers, sequential uses index formulas; (2) linked
    wastes no space for missing nodes, sequential does; (3) linked needs extra memory for two
    pointers per node, sequential does not; (4) insertion/deletion is easy in linked, while the
    array size is fixed; (5) finding the parent is easy in sequential (`k/2`) but hard in linked.
    Sequential is best for complete binary trees.
57. Traversal = visiting every node of the tree exactly once. Pre-order = Root, Left, Right.
    In-order = Left, Root, Right. Post-order = Left, Right, Root.
58. Expression tree of `(A + B) * (C - D)`: root `*`, left child `+` (with A, B), right child `-`
    (with C, D). Pre-order = `* + A B - C D` (**prefix**), in-order = `A + B * C - D` (**infix**,
    without brackets), post-order = `A B + C D - *` (**postfix**).
59. Root = `A` (first in pre-order). In-order `D B E | A | F C G` → left subtree `{D, B, E}`, right
    subtree `{F, C, G}`. Left root = `B` with children D, E; right root = `C` with children F, G.
    Post-order = **`D E B F G C A`**.
60. **No** (not in general). Pre-order and post-order do not tell us whether a single child is a
    left or a right child. Example: `A` with left child `B`, and `A` with right child `B`, both
    have pre-order `A B` and post-order `B A`. We need the **in-order** with one of them.
61. BST = a binary tree where for every node, all values in the left subtree are **smaller**, all
    values in the right subtree are **bigger**, and both subtrees are also BSTs. The **in-order**
    traversal of a BST gives the values in sorted (ascending) order.
62. Search: start at the root; if the node is NULL → not found; if key equals the node → found;
    if key is smaller → go left; if bigger → go right; repeat. Searching 40 in the BST of
    `50, 30, 70, 20, 40, 60, 80`: **50 → 30 → 40** (found). Smallest value = keep going **left**
    from the root (20); largest = keep going **right** (80).
63. Search time = `O(h)` where `h` is the depth. Best/average case (balanced tree) =
    **O(log n)**. Worst case = **O(n)**, when the tree is **skewed** (for example, the values were
    inserted in sorted order), so it behaves like a linked list.
64. A new node is always added as a **leaf**. BST of `40, 20, 60, 10, 30, 50, 70, 35`: root 40;
    20 (left) with children 10 and 30; 60 (right) with children 50 and 70; 35 becomes the right
    child of 30. In-order = `10 20 30 35 40 50 60 70`.
65. If values are inserted in sorted order (`10, 20, 30, 40`), every new value goes to the right,
    so the tree becomes a **right-skewed** tree (10 → 20 → 30 → 40, one long chain). Searching
    then takes `O(n)` time.
66. Three cases of deletion: (1) **leaf** node → just remove it; (2) node with **one child** →
    replace the node by its child; (3) node with **two children** → copy the in-order successor's
    value into the node, then delete the successor. In-order successor = the **smallest value in
    the right subtree** (go right once, then keep going left).
67. BST of `50, 30, 70, 20, 40, 60, 80`. Delete **30** (two children): successor = 40; copy 40
    into the node and delete the old 40 → tree: 50 (left 40 with left child 20; right 70 with 60,
    80). Delete **50** (two children): successor = 60; copy 60 into the root and delete the old 60
    → tree: 60 (left 40 with left child 20; right 70 with right child 80). In-order:
    `20 40 60 70 80`.
68. The in-order successor is the **next bigger** value after the deleted value. It is bigger than
    every value in the left subtree and smaller than every other value in the right subtree, so
    putting it in the deleted node's place keeps the BST rule. The
    in-order predecessor (largest in the left subtree) works in the same way from the other side.
69. Divide and conquer = solve a problem by (1) **divide**: break it into smaller parts,
    (2) **conquer**: solve each part (recursively), (3) **combine**: join the answers. Merge sort's
    base case: a part with **0 or 1** item is already sorted (`low >= high`).
70. `[8 3 5 1 9 2]` → divide into `[8 3 5]` and `[1 9 2]` → `[8 3] [5]` and `[1 9] [2]`.
    Merges: `[8]+[3] → [3 8]`; `[3 8]+[5] → [3 5 8]`; `[1]+[9] → [1 9]`; `[1 9]+[2] → [1 2 9]`;
    `[3 5 8]+[1 2 9] → [1 2 3 5 8 9]`. Merge sort takes **O(n log n)** in the best, average and
    worst case, and needs **O(n)** extra memory for the temporary array.
71. Merge sort is **stable** (equal items keep their original order). When the front items of the
    left and right parts are equal, `<=` takes the item from the **left** part first, so the item
    that came first stays first. With `<`, the right item would be taken first and the order of
    equal items could change.
72. Pivot = the item chosen to divide the array (here, the last item). Partition rearranges the
    array so that items smaller than the pivot are on its left and bigger items are on its right;
    the pivot ends at its **final sorted position**. Partition of `[50 20 80 10 40 30]`, pivot 30:
    20 < 30 → swap a[0], a[1] → `20 50 80 10 40 30`; 10 < 30 → swap a[1], a[3] →
    `20 10 80 50 40 30`; at the end swap a[2] with the pivot → `20 10 30 50 40 80` (pivot at
    index 2).
73. Quick sort: best and average **O(n log n)**, worst **O(n²)**. The worst case happens when the
    pivot is always the smallest or biggest item, e.g. an **already sorted** array with the last
    (or first) item as pivot — every partition leaves one part empty.
74. Merge sort vs quick sort: (1) merge sort divides into equal halves; quick sort divides around
    a pivot. (2) merge sort does its work in the merge step; quick sort in the partition step.
    (3) merge sort is `O(n log n)` always; quick sort is `O(n²)` in the worst case. (4) merge sort
    needs `O(n)` extra memory; quick sort sorts in place. (5) merge sort is stable; quick sort is
    not.

## Unit 5

75. Heap = a special binary tree that follows two rules: (1) **shape rule** — it is a complete
   binary tree; (2) **order rule** (heap property) — every parent is compared with its children
   in a fixed way. Complete binary tree = every level is full except maybe the last, and the last
   level is filled from left to right with no gaps. Max-heap = every parent `>=` its children, so
   the **largest** item is at the **root**. Min-heap = every parent `<=` its children, so the
   **smallest** item is at the root.
76. Index from 0: parent = `(i - 1) / 2`, left child = `2*i + 1`, right child = `2*i + 2`.
   `[100, 80, 90, 85, 70]` is **not** a max-heap: `85` is at index 3, its parent is at
   `(3 - 1) / 2 = 1`, which is `80`, and `80 < 85`.
77. A new item is first placed at the **end** of the array (the next free place on the last
   level), so the tree stays complete. Reheap up = compare the new item with its parent and swap
   if it is bigger (in a max-heap); repeat until the parent is bigger or the item reaches the
   root.
78. Inserting `5, 3, 17, 10, 84, 19, 6, 22, 9` gives the max-heap **`84 22 19 17 10 5 6 3 9`**.
   Insertion is **O(log n)**, because the new item moves up at most the height of the tree, and
   the height of a complete tree is about `log2(n)`.
79. Deletion always removes the **root** (largest item in a max-heap). The **last** item of the
   array is moved to the root, and the size becomes one less; then reheap down is done. We swap
   with the **bigger** child because that child becomes the parent of the other child — since it
   is the bigger one, it is still `>=` the other child, so the heap property stays correct. If we
   swapped with the smaller child, the new parent would be smaller than the other child.
80. Deleting the root from `[90, 60, 80, 20, 50, 70]`: move `70` to the root → children `60, 80`,
   bigger is `80` → swap → `70` has no children now → stop. Result: **`80 60 70 20 50`**.
81. Phase 1: **build a max-heap** from the array. Phase 2: **repeatedly swap the root with the
   last item**, make the heap one smaller, and heapify the root. Heap sort is **O(n log n)** in
   the best, average and worst case. We start from `n/2 - 1` because it is the **last parent**;
   all items after it are leaves, and a leaf is already a heap (it has no children), so there is
   nothing to do for them.
82. Building a max-heap from `[4, 10, 3, 5, 1]`: index 1 (`10`) is bigger than its children
   `5, 1` → no swap; index 0 (`4`) → bigger child is `10` → swap → `10 4 3 5 1`; then `4` →
   bigger child is `5` → swap. Result: **`10 5 3 4 1`**. Heap sort is **not stable** and is
   **in place** (O(1) extra memory). Merge sort is **stable** but needs **O(n)** extra memory
   for merging.
83. Hashing = finding the storage place of a key directly by using a formula on the key, so that
   search takes about O(1) time. Hash table = the array where keys are stored (each box is a
   slot). Hash function = the formula `h(k)` that changes a key into a slot number. Collision =
   two **different** keys get the **same** slot. Load factor `α = n / m` (number of keys stored
   / number of slots).
84. `4321`: division `4321 mod 97` = **53**; mid-square `4321² = 18671041` → **71**; folding
    `43 + 21` = **64**. `9876`: division `9876 mod 97` = **79**; mid-square `9876² = 97535376`
    → **35**; folding `98 + 76 = 174` → ignore carry → **74**. (Mid-square: 4th and 5th digits
    from the right.) A **prime** `m` spreads the keys more evenly over the slots. If `m` is like
    10 or 100, `k mod m` depends only on the last digits of the key, so many keys collide.
85. Separate chaining = every slot of the table is the head of a **linked list**, and all keys
    with the same slot are stored in that list. It is called **open hashing** because keys are
    stored **outside** the table (in the lists). The load factor **can be more than 1**, because
    each list can grow without limit, so the table never becomes full.
86. `h(k) = k mod 10` for `23, 43, 13, 27, 33, 19, 9`:
    slot 3 → `23 → 43 → 13 → 33`, slot 7 → `27`, slot 9 → `19 → 9`, all other slots empty.
    Advantages: the table never becomes full; delete is easy. Disadvantages: extra memory for
    pointers; if many keys go to one slot, that list becomes long and search becomes slow
    (worst case O(n)).
87. Closed hashing (open addressing) = all keys are stored **inside the table itself**; on a
    collision we probe other slots until an empty one is found. In separate chaining, keys are
    kept in linked lists outside the table. Linear probing: `h(k, i) = (h(k) + i) mod m`,
    `i = 0, 1, 2, ...`.
88. Linear probing, `m = 11`, keys `7, 36, 18, 62, 25, 47`: `7 → 7`, `36 → 3`, `18 → 7, 8` →
    8, `62 → 7, 8, 9` → 9, `25 → 3, 4` → 4, `47 → 3, 4, 5` → 5. Final table: slot 3 = 36,
    4 = 25, 5 = 47, 7 = 7, 8 = 18, 9 = 62; all others empty.
89. Primary clustering = in linear probing, full slots join into long blocks. Any key that
    lands anywhere in a block must walk to its end, so the block grows even more and search
    needs many probes. We cannot simply empty a slot on delete, because search stops at an
    empty slot — a key placed **after** that slot (because of an earlier collision) would then
    never be found. So we put a **DELETED** mark instead: search skips it, insert can reuse it.
90. Quadratic probing: `h(k, i) = (h(k) + i²) mod m`. Double hashing:
    `h(k, i) = (h1(k) + i * h2(k)) mod m`. `h2(k)` must never be `0`, otherwise
    `h1(k) + i * 0` is the same slot every time, and we would check the same full slot forever.
91. Quadratic probing, `m = 11`, keys `7, 36, 18, 62, 25, 47`: `7 → 7`, `36 → 3`, `18 → 7, 8`
    → 8, `62 → 7, 8, (7+4)%11 = 0` → 0, `25 → 3, 4` → 4, `47 → 3, 4, (3+4) = 7, (3+9)%11 = 1`
    → 1. Final table: slot 0 = 62, 1 = 47, 3 = 36, 4 = 25, 7 = 7, 8 = 18; all others empty.
92. Double hashing with `h2(k) = 5 - (k mod 5)`: `7 → 7`, `36 → 3`, `18`: `h1 = 7` (full),
    `h2 = 2` → 9; `62`: `h1 = 7` (full), `h2 = 3` → 10; `25`: `h1 = 3` (full), `h2 = 5` → 8;
    `47`: `h1 = 3` (full), `h2 = 3` → 6. Final table: slot 3 = 36, 6 = 47, 7 = 7, 8 = 25,
    9 = 18, 10 = 62; all others empty.
93. Secondary clustering = keys that get the **same** starting slot always follow the **same**
    probe sequence (this happens in linear and quadratic probing). **Double hashing** removes both
    primary and secondary clustering, because the jump size `h2(k)` depends on the key, so two
    keys with the same start usually follow different paths.

## Unit 6

94. Graph = a non-linear data structure `G = (V, E)` made of **vertices** (nodes, the points) and
   **edges** (the lines joining two vertices). In an **undirected** graph an edge `u–v` can be
   used both ways; in a **directed** graph every edge has a direction (`u → v` does not mean
   `v → u`). In a **weighted** graph every edge has a number (cost, distance, time). **Degree** =
   number of edges touching a vertex (for directed graphs: in-degree and out-degree). **Path** = a
   sequence of vertices where each one is joined to the next, e.g. `A → B → D`. **Cycle** = a path
   that starts and ends at the same vertex, e.g. `A → B → D → C → A`.
95. Sum of degrees = 2 × number of edges = 2 × 8 = **16** (each edge is counted at both its ends).
   Maximum edges in an undirected graph with `n` vertices = **`n(n-1)/2`** (for a directed graph,
   `n(n-1)`). For edges `A-B, A-C, B-D, C-D`:
   adjacency matrix (order A, B, C, D) — row A: `0 1 1 0`, row B: `1 0 0 1`, row C: `1 0 0 1`,
   row D: `0 1 1 0`; adjacency list — `A: B C`, `B: A D`, `C: A D`, `D: B C`.
96. Adjacency matrix: memory `O(V²)`, checking an edge `u–v` is `O(1)`, best for **dense** graphs.
   Adjacency list: memory `O(V + E)`, checking an edge needs a search of the list, best for
   **sparse** graphs (most real graphs). For in/out-degree in a directed graph using a matrix:
   out-degree of `i` = sum of **row** `i`, in-degree of `i` = sum of **column** `i`.
97. BFS (Breadth First Search) visits the graph **level by level** — first the start vertex, then
   all its neighbours, then their neighbours, and so on. It uses a **queue**. The `visited[]`
   array is needed because a graph can have cycles; without it the same vertex would be added
   again and again and BFS would never stop.
98. Edges `A-B, A-D, B-C, B-E, D-E, E-F, C-F`, BFS from A: dequeue A → add B, D (queue `B D`);
   dequeue B → add C, E (queue `D C E`); dequeue D → nothing new (queue `C E`); dequeue C → add F
   (queue `E F`); dequeue E → nothing new (queue `F`); dequeue F → queue empty.
   BFS order = **A B D C E F**. Time: (a) adjacency list **O(V + E)**, (b) adjacency matrix
   **O(V²)**. In an unweighted graph, the BFS level of a vertex = smallest number of edges from
   the source.
99. DFS (Depth First Search) goes **as deep as possible** along one path and then **backtracks**.
   It uses a **stack** (or recursion, which uses the call stack). Differences: BFS uses a queue,
   DFS uses a stack; BFS goes level by level, DFS goes deep first; BFS gives the shortest path
   (fewest edges) in an unweighted graph, DFS does not. Uses of DFS: cycle detection, connected
   components, maze solving, topological sort.
100. For the same graph, DFS from A: A → B (first neighbour) → C (B's first unvisited neighbour) →
   F → E → D. DFS order = **A B C F E D**. In the stack (non-recursive) version, the neighbours must
   be pushed in **reverse** order (largest first), so that the smallest neighbour is on the top
   and is visited first — then the order is the same as recursive DFS. To count connected
   components, call DFS from every vertex that is still unvisited; the number of such calls is
   the number of components.
101. Dijkstra's algorithm solves the **single-source shortest path** problem (shortest distance
   from one source to all other vertices) when all edge weights are **non-negative**. It is a
   **greedy** algorithm: each time it picks the not-yet-done vertex with the smallest distance.
   **Relaxing** an edge `u → v` (weight `w`) means checking if going through `u` is shorter:
   `if (dist[u] + w < dist[v]) dist[v] = dist[u] + w;`
102. For the graph `A-B 7, A-C 9, A-F 14, B-C 10, B-D 15, C-D 11, C-F 2, D-E 6, E-F 9` from A:

   | Pick | A | B | C | D | E | F |
   |---|---|---|---|---|---|---|
   | start | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
   | A | 0 | 7 | 9 | ∞ | ∞ | 14 |
   | B | 0 | 7 | 9 | 22 | ∞ | 14 |
   | C | 0 | 7 | 9 | 20 | ∞ | 11 |
   | F | 0 | 7 | 9 | 20 | 20 | 11 |
   | D | 0 | 7 | 9 | 20 | 20 | 11 |
   | E | 0 | 7 | 9 | 20 | 20 | 11 |

   Shortest distances: **A = 0, B = 7, C = 9, D = 20, E = 20, F = 11**.
103. Dijkstra **never changes** a vertex after it is marked done. With a negative edge, a path
    found later can be shorter, but it is ignored. Example (directed): `A→B 2, A→C 5, C→B -4`.
    Dijkstra marks B done with distance 2, then later finds `A→C→B` = 5 − 4 = 1, but B is already
    done, so it wrongly keeps 2. Time complexity: **O(V²)** with an array (simple loop),
    **O((V + E) log V)** with a min-heap (priority queue). To print the path, store `parent[v]`
    whenever `dist[v]` is improved, and walk back from `v` to the source.
104. Use **Bellman-Ford** when the graph has **negative edge weights**, or when we must check for a
    negative cycle (Dijkstra can do neither). It relaxes **all** edges **`V - 1` times**, because a
    shortest path can have at most `V - 1` edges, and after pass `i` every shortest path with up to
    `i` edges is correct. Time complexity: **O(V × E)**.
105. Edges `A→B -1, A→C 4, B→C 3, B→D 2, B→E 2, D→B 1, D→C 5, E→D -3`, from A. Pass 1: B = -1,
    C = 4, then B→C = -1 + 3 = 2, B→D = 1, B→E = 1, D→B no change, D→C no change, E→D = 1 − 3 =
    -2. Passes 2, 3 and 4 make no more changes. Shortest distances: **A = 0, B = -1, C = 2,
    D = -2, E = 1**, and there is **no negative cycle**.
106. A **negative cycle** is a cycle whose total weight is less than 0; going around it again and
    again makes the path cheaper every time, so shortest paths are not defined. Bellman-Ford
    detects it with **one extra pass** after the `V - 1` passes: if any edge can **still** make a
    distance smaller, there is a negative cycle.
107. **All-pairs shortest path** = find the shortest distance between **every** pair of vertices.
    **Floyd-Warshall** solves it (dynamic programming). Formula, for `k = 1 to n` (outer loop),
    then all `i`, `j`: **`D[i][j] = min(D[i][j], D[i][k] + D[k][j])`** — "is it shorter to go
    from `i` to `j` through `k`?"
108. For the given matrix: D1 = D0 (nothing comes into vertex 1, so no change). D2 (through 2):
    `1→3` = 5 + 3 = 8. D3 (through 3): `1→4` = 8 + 1 = 9 < 10, and `2→4` = 3 + 1 = 4. D4: no
    change. Final matrix:
    ```
         1    2    3    4
    1    0    5    8    9
    2    ∞    0    3    4
    3    ∞    ∞    0    1
    4    ∞    ∞    ∞    0
    ```
109. Floyd-Warshall: time **O(V³)** (three nested loops), space **O(V²)** (the matrix). It works
    with negative edges but not with negative cycles. A negative cycle is detected if any
    **diagonal** value `D[i][i]` becomes **negative** at the end.
110. Comparison:

    | | Dijkstra | Bellman-Ford | Floyd-Warshall |
    |---|---|---|---|
    | Problem | Single source | Single source | All pairs |
    | Negative edges | No | Yes | Yes |
    | Detects negative cycle | No | Yes (extra pass) | Yes (negative diagonal) |
    | Method | Greedy | Relax all edges `V - 1` times | Dynamic programming |
    | Time | `O(V²)` / `O((V + E) log V)` | `O(V × E)` | `O(V³)` |
