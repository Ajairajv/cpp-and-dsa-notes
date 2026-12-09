# DSA MCQs — Unit 4

**Important:** in the real exam, DSA MCQ code snippets are given in **C**, so all code-output
questions here use **C** (with `malloc`, `struct`, `->`), not C++. (You still write DSA programs
in C++ for practice and assignments — see the [DSA Question Bank](../../DSA/Question-Bank.md).)

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run in C to confirm the answer, and every traversal, Hanoi count and sorting trace was checked by
a program — nothing here is guessed.

---

**Q1.** In a recursive function, what is the job of the **base case**?
(a) It calls the function again with a bigger input
(b) It stops the recursion by giving an answer without another recursive call
(c) It makes the function run faster than a loop
(d) It frees the memory used by the function

**Q2.** What is the output of this program?
```c
#include <stdio.h>
void fun(int n) {
    if (n == 0)
        return;
    printf("%d ", n);
    fun(n - 1);
    printf("%d ", n);
}
int main() {
    fun(3);
    return 0;
}
```
(a) `3 2 1`
(b) `1 2 3 3 2 1`
(c) `3 2 1 1 2 3`
(d) `3 2 1 0 1 2 3`

**Q3.** Which data structure does the computer use to keep track of recursive function calls?
(a) Stack
(b) Queue
(c) Binary search tree
(d) Circular linked list

**Q4.** What is the output of this program?
```c
#include <stdio.h>
int f(int n) {
    if (n <= 1)
        return n;
    return f(n - 1) + f(n - 2);
}
int main() {
    printf("%d", f(7));
    return 0;
}
```
(a) 7
(b) 21
(c) 8
(d) 13

**Q5.** What is the output of this program (Towers of Hanoi)?
```c
#include <stdio.h>
int count = 0;
void hanoi(int n, char from, char to, char aux) {
    if (n == 0)
        return;
    hanoi(n - 1, from, aux, to);
    count++;
    hanoi(n - 1, aux, to, from);
}
int main() {
    hanoi(5, 'A', 'C', 'B');
    printf("%d", count);
    return 0;
}
```
(a) 32
(b) 31
(c) 25
(d) 16

**Q6.** In a binary tree, the root is at level 0. What is the **maximum** number of nodes at
level `L`?
(a) `2L`
(b) `2^L - 1`
(c) `2^L`
(d) `L + 1`

**Q7.** An extended binary tree (2-tree) has `n` internal nodes. How many external nodes does it
have?
(a) `n + 1`
(b) `n`
(c) `n - 1`
(d) `2n`

**Q8.** A binary tree is stored in an array with the root at index 1. The **parent** of the node
at index `k` is at index:
(a) `2k`
(b) `2k + 1`
(c) `k - 1`
(d) `⌊k / 2⌋`

**Q9.** Which statement correctly describes a **complete** binary tree?
(a) Every node has exactly 0 or 2 children
(b) Every level is full except maybe the last, and the last level is filled from the left
(c) Every node has only a right child
(d) Every leaf is at a different level

**Q10.** What is the output of this program?
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { char data; struct Node *left, *right; };
struct Node* newNode(char c) {
    struct Node *n = (struct Node*)malloc(sizeof(struct Node));
    n->data = c;
    n->left = n->right = NULL;
    return n;
}
void visit(struct Node *r) {
    if (r == NULL)
        return;
    visit(r->left);
    visit(r->right);
    printf("%c ", r->data);
}
int main() {
    struct Node *root = newNode('P');
    root->left = newNode('Q');
    root->right = newNode('R');
    root->left->left = newNode('S');
    root->left->right = newNode('T');
    root->right->left = newNode('U');
    visit(root);
    return 0;
}
```
(a) `P Q S T R U`
(b) `S Q T P U R`
(c) `S T Q U R P`
(d) `P R U Q T S`

**Q11.** The pre-order traversal of a binary tree is `A B D E C F` and the in-order traversal is
`D B E A F C`. What is the post-order traversal?
(a) `D E B F C A`
(b) `D E F B C A`
(c) `E D B F C A`
(d) `D B E F C A`

**Q12.** Which traversal of a **binary search tree** prints the values in sorted (ascending)
order?
(a) Pre-order
(b) Post-order
(c) Level-order
(d) In-order

**Q13.** What is the output of this program (BST)?
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *left, *right; };
struct Node* insert(struct Node *r, int x) {
    if (r == NULL) {
        r = (struct Node*)malloc(sizeof(struct Node));
        r->data = x;
        r->left = r->right = NULL;
    } else if (x < r->data)
        r->left = insert(r->left, x);
    else
        r->right = insert(r->right, x);
    return r;
}
void preorder(struct Node *r) {
    if (r == NULL)
        return;
    printf("%d ", r->data);
    preorder(r->left);
    preorder(r->right);
}
int main() {
    int a[] = {8, 3, 10, 1, 6, 14, 4};
    int i;
    struct Node *root = NULL;
    for (i = 0; i < 7; i++)
        root = insert(root, a[i]);
    preorder(root);
    return 0;
}
```
(a) `1 3 4 6 8 10 14`
(b) `8 3 1 6 4 10 14`
(c) `1 4 6 3 14 10 8`
(d) `8 3 10 1 6 14 4`

**Q14.** What is the **worst-case** time to search for a value in a binary search tree with `n`
nodes?
(a) `O(n)`, when the tree is skewed (like a linked list)
(b) `O(log n)`, always
(c) `O(1)`
(d) `O(n log n)`

**Q15.** In BST deletion, a node with **two children** is replaced by its in-order successor.
The in-order successor is:
(a) The largest value in its right subtree
(b) Its parent node
(c) The smallest value in its right subtree
(d) Its left child

**Q16.** What is the output of this program?
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *left, *right; };
struct Node* insert(struct Node *r, int x) {
    if (r == NULL) {
        r = (struct Node*)malloc(sizeof(struct Node));
        r->data = x;
        r->left = r->right = NULL;
    } else if (x < r->data)
        r->left = insert(r->left, x);
    else
        r->right = insert(r->right, x);
    return r;
}
int height(struct Node *r) {
    int l, h;
    if (r == NULL)
        return 0;
    l = height(r->left);
    h = height(r->right);
    return 1 + (l > h ? l : h);
}
int main() {
    int a[] = {40, 20, 60, 10, 30, 25, 27};
    int i;
    struct Node *root = NULL;
    for (i = 0; i < 7; i++)
        root = insert(root, a[i]);
    printf("%d", height(root));
    return 0;
}
```
(a) 3
(b) 7
(c) 4
(d) 5

**Q17.** What is the time complexity of merge sort in the **best, average and worst** case?
(a) `O(n log n)` in all three cases
(b) `O(n)`, `O(n log n)`, `O(n²)`
(c) `O(n²)` in all three cases
(d) `O(log n)` in all three cases

**Q18.** What is the output of this program (merge sort)?
```c
#include <stdio.h>
int calls = 0;
void merge(int a[], int low, int mid, int high) {
    int temp[20], i = low, j = mid + 1, k = 0;
    calls++;
    while (i <= mid && j <= high)
        temp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];
    while (i <= mid)  temp[k++] = a[i++];
    while (j <= high) temp[k++] = a[j++];
    for (i = 0; i < k; i++)
        a[low + i] = temp[i];
}
void mergeSort(int a[], int low, int high) {
    int mid;
    if (low >= high)
        return;
    mid = (low + high) / 2;
    mergeSort(a, low, mid);
    mergeSort(a, mid + 1, high);
    merge(a, low, mid, high);
}
int main() {
    int a[] = {6, 5, 4, 3, 2, 1};
    mergeSort(a, 0, 5);
    printf("%d %d %d", a[0], a[5], calls);
    return 0;
}
```
(a) `6 1 5`
(b) `1 6 5`
(c) `1 6 6`
(d) `1 6 3`

**Q19.** Quick sort (with the first or last item as the pivot) shows its **worst-case** time
`O(n²)` when:
(a) All items are different
(b) The array size is a power of 2
(c) The pivot always splits the array into two equal halves
(d) The array is already sorted

**Q20.** What is the output of this program (one partition of quick sort)?
```c
#include <stdio.h>
int partition(int a[], int low, int high) {
    int pivot = a[high], i = low - 1, j, t;
    for (j = low; j < high; j++) {
        if (a[j] < pivot) {
            i++;
            t = a[i]; a[i] = a[j]; a[j] = t;
        }
    }
    t = a[i + 1]; a[i + 1] = a[high]; a[high] = t;
    return i + 1;
}
int main() {
    int a[] = {7, 2, 9, 4, 1, 5};
    int i, p;
    p = partition(a, 0, 5);
    for (i = 0; i < 6; i++)
        printf("%d ", a[i]);
    printf("| p=%d", p);
    return 0;
}
```
(a) `1 2 4 5 7 9 | p=3`
(b) `2 4 1 5 7 9 | p=3`
(c) `2 4 1 5 9 7 | p=3`
(d) `7 2 9 4 1 5 | p=5`

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | b | 11 | a |
| 2 | c | 12 | d |
| 3 | a | 13 | b |
| 4 | d | 14 | a |
| 5 | b | 15 | c |
| 6 | c | 16 | d |
| 7 | a | 17 | a |
| 8 | d | 18 | b |
| 9 | b | 19 | d |
| 10 | c | 20 | c |
