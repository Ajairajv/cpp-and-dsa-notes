# DSA MCQs — Unit 5

**Important:** in the real exam, DSA MCQ code snippets are given in **C**, so all code-output
questions here use **C** (with `malloc`, `struct`, `->`), not C++. (You still write DSA programs
in C++ for practice and assignments — see the [DSA Question Bank](../../DSA/Question-Bank.md).)

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run in C to confirm the answer, and every heap array and hash table slot was checked by a
program — nothing here is guessed.

---

**Q1.** In a **max-heap**:
(a) Every parent is smaller than or equal to its children
(b) The root holds the smallest item
(c) Every parent is greater than or equal to its children
(d) The left child is always smaller than the right child

**Q2.** A heap is stored in an array with index starting from **0**. The children of the node
at index `i` are at:
(a) `2*i` and `2*i + 1`
(b) `2*i + 1` and `2*i + 2`
(c) `i + 1` and `i + 2`
(d) `(i - 1) / 2` and `i / 2`

**Q3.** Which of these arrays (index from 0) is a **max-heap**?
(a) `50 40 45 42 30`
(b) `50 45 40 30 46`
(c) `10 20 30 40`
(d) `60 50 55 20 45 30`

**Q4.** What is the output of this program (insertion into a max-heap)?
```c
#include <stdio.h>
int heap[10], n = 0;
void insert(int x) {
    int i = n, temp;
    heap[n++] = x;
    while (i > 0 && heap[(i - 1) / 2] < heap[i]) {
        temp = heap[i];
        heap[i] = heap[(i - 1) / 2];
        heap[(i - 1) / 2] = temp;
        i = (i - 1) / 2;
    }
}
int main() {
    int i;
    insert(5);
    insert(15);
    insert(10);
    insert(20);
    for (i = 0; i < n; i++)
        printf("%d ", heap[i]);
    return 0;
}
```
(a) `20 15 10 5`
(b) `5 10 15 20`
(c) `20 10 15 5`
(d) `15 20 10 5`

**Q5.** The height of a heap with `n` items is about:
(a) `n`
(b) `log2(n)`
(c) `n / 2`
(d) `n * n`

**Q6.** What is the output of this program (deleting the root of a max-heap)?
```c
#include <stdio.h>
int heap[10] = {60, 40, 50, 10, 30, 20};
int n = 6;
void heapify(int i) {
    int largest = i, l = 2 * i + 1, r = 2 * i + 2, temp;
    if (l < n && heap[l] > heap[largest]) largest = l;
    if (r < n && heap[r] > heap[largest]) largest = r;
    if (largest != i) {
        temp = heap[i];
        heap[i] = heap[largest];
        heap[largest] = temp;
        heapify(largest);
    }
}
int main() {
    int i;
    heap[0] = heap[n - 1];
    n--;
    heapify(0);
    for (i = 0; i < n; i++)
        printf("%d ", heap[i]);
    return 0;
}
```
(a) `40 50 20 10 30`
(b) `50 40 30 10 20`
(c) `50 40 20 10 30`
(d) `20 40 50 10 30`

**Q7.** In a max-heap, the **smallest** item is always found:
(a) At one of the leaf nodes
(b) At the root
(c) At index 1
(d) At the left child of the root

**Q8.** The worst-case time complexity of **heap sort** is:
(a) `O(n²)`
(b) `O(n)`
(c) `O(log n)`
(d) `O(n log n)`

**Q9.** What is the output of this program (building a max-heap)?
```c
#include <stdio.h>
void heapify(int a[], int n, int i) {
    int largest = i, l = 2 * i + 1, r = 2 * i + 2, temp;
    if (l < n && a[l] > a[largest]) largest = l;
    if (r < n && a[r] > a[largest]) largest = r;
    if (largest != i) {
        temp = a[i];
        a[i] = a[largest];
        a[largest] = temp;
        heapify(a, n, largest);
    }
}
int main() {
    int a[] = {3, 9, 2, 1, 4, 5};
    int n = 6, i;
    for (i = n / 2 - 1; i >= 0; i--)
        heapify(a, n, i);
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    return 0;
}
```
(a) `9 3 5 1 4 2`
(b) `1 2 3 4 5 9`
(c) `9 5 4 3 2 1`
(d) `9 4 5 1 3 2`

**Q10.** Using the **division method** `h(k) = k mod m` with `m = 13`, the key `100` goes to
slot:
(a) 7
(b) 9
(c) 13
(d) 0

**Q11.** In hashing, a **collision** happens when:
(a) The hash table becomes full
(b) A key is not found in the table
(c) Two different keys get the same hash value
(d) The hash function gives a negative number

**Q12.** A hash table has `20` slots and stores `15` keys. The **load factor** is:
(a) 1.33
(b) 0.25
(c) 5
(d) 0.75

**Q13.** Using the **folding method** (2-digit parts, ignore the carry), the hash value of the key
`5678` is:
(a) 34
(b) 134
(c) 56
(d) 78

**Q14.** What is the output of this program (separate chaining, insert at the beginning of the
list)?
```c
#include <stdio.h>
#include <stdlib.h>
#define M 5
struct Node { int key; struct Node *next; };
struct Node *table[M];
void insert(int key) {
    int idx = key % M;
    struct Node *n = (struct Node*)malloc(sizeof(struct Node));
    n->key = key;
    n->next = table[idx];
    table[idx] = n;
}
int main() {
    struct Node *p;
    insert(10);
    insert(3);
    insert(15);
    insert(8);
    insert(20);
    insert(13);
    for (p = table[0]; p != NULL; p = p->next)
        printf("%d ", p->key);
    return 0;
}
```
(a) `10 15 20`
(b) `20 15 10`
(c) `10`
(d) `20 15 10 13 8 3`

**Q15.** A hash table has `7` slots, `h(k) = k mod 7`, and uses **linear probing**. The keys
`14, 21, 7, 8` are inserted in this order. In which slot is `8` stored?
(a) 1
(b) 2
(c) 3
(d) 4

**Q16.** **Primary clustering** (long blocks of full slots next to each other) is a problem in:
(a) Linear probing
(b) Separate chaining
(c) Double hashing
(d) The division method

**Q17.** What is the output of this program (linear probing)?
```c
#include <stdio.h>
#define M 10
int table[M];
void insert(int key) {
    int idx = key % M;
    while (table[idx] != -1)
        idx = (idx + 1) % M;
    table[idx] = key;
}
int main() {
    int i;
    for (i = 0; i < M; i++)
        table[i] = -1;
    insert(23);
    insert(43);
    insert(13);
    insert(27);
    insert(33);
    for (i = 0; i < M; i++)
        if (table[i] != -1)
            printf("%d:%d ", i, table[i]);
    return 0;
}
```
(a) `3:23 4:43 5:13 6:27 7:33`
(b) `3:23 4:43 5:13 6:33 7:27`
(c) `3:33 4:43 5:13 6:23 7:27`
(d) `3:23 4:13 5:43 6:33 7:27`

**Q18.** A hash table has `10` slots and uses **quadratic probing**:
`h(k, i) = (k mod 10 + i²) mod 10`. The keys `15, 25, 35` are inserted in this order. In which
slot is `35` stored?
(a) 7
(b) 6
(c) 8
(d) 9

**Q19.** In quadratic probing, keys that have the **same** starting slot always follow the
**same** probe sequence. This problem is called:
(a) Secondary clustering
(b) Primary clustering
(c) Overflow
(d) Underflow

**Q20.** A hash table has `11` slots and uses **double hashing**:
`h(k, i) = (h1(k) + i * h2(k)) mod 11`, with `h1(k) = k mod 11` and `h2(k) = 7 - (k mod 7)`.
The keys `22, 33, 44` are inserted in this order. In which slot is `44` stored?
(a) 0
(b) 2
(c) 5
(d) 1

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | c | 11 | c |
| 2 | b | 12 | d |
| 3 | d | 13 | a |
| 4 | a | 14 | b |
| 5 | b | 15 | c |
| 6 | c | 16 | a |
| 7 | a | 17 | b |
| 8 | d | 18 | d |
| 9 | d | 19 | a |
| 10 | b | 20 | c |
