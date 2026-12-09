# DSA MCQs — Unit 6

**Important:** in the real exam, DSA MCQ code snippets are given in **C**, so all code-output
questions here use **C** (with arrays, `struct`, `printf`), not C++. (You still write DSA programs
in C++ for practice and assignments — see the [DSA Question Bank](../../DSA/Question-Bank.md).)

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run in C to confirm the answer, and every traversal order and shortest distance was checked by a
program — nothing here is guessed.

**Rule for traversal questions:** when a vertex has many neighbours, they are visited in
**increasing order** (numbers) or **alphabetical order** (letters). In the code questions, this
happens automatically because the loop `for (v = 0; v < 5; v++)` checks neighbours from the
smallest number upwards.

---

**Q1.** In a graph written as `G = (V, E)`, `V` and `E` stand for:
(a) Values and Elements
(b) Vertices and Edges
(c) Vectors and Entries
(d) Vertices and Elements

**Q2.** The **maximum** number of edges in an undirected graph with **6** vertices (no self
loops, no repeated edges) is:
(a) 30
(b) 12
(c) 15
(d) 36

**Q3.** An undirected graph has **7** edges. The sum of the degrees of all its vertices is:
(a) 14
(b) 7
(c) 49
(d) 21

**Q4.** The memory needed by the **adjacency matrix** of a graph with `V` vertices and `E` edges
is:
(a) `O(V)`
(b) `O(E)`
(c) `O(V + E)`
(d) `O(V²)`

**Q5.** Breadth First Search (BFS) uses which data structure?
(a) Stack
(b) Queue
(c) Binary tree
(d) Hash table

**Q6.** What is the output of this program (BFS using an adjacency matrix)?
```c
#include <stdio.h>
int g[5][5] = {
    {0, 1, 0, 1, 0},
    {1, 0, 1, 0, 1},
    {0, 1, 0, 0, 0},
    {1, 0, 0, 0, 1},
    {0, 1, 0, 1, 0}
};
int main() {
    int q[5], front = 0, rear = 0, visited[5] = {0}, u, v;
    q[rear++] = 0;
    visited[0] = 1;
    while (front < rear) {
        u = q[front++];
        printf("%d ", u);
        for (v = 0; v < 5; v++) {
            if (g[u][v] == 1 && visited[v] == 0) {
                visited[v] = 1;
                q[rear++] = v;
            }
        }
    }
    return 0;
}
```
(a) `0 1 3 2 4`
(b) `0 1 2 3 4`
(c) `0 3 1 4 2`
(d) `0 1 2 4 3`

**Q7.** A **non-recursive** Depth First Search (DFS) uses which data structure?
(a) Queue
(b) Priority queue
(c) Stack
(d) Circular queue

**Q8.** What is the output of this program (recursive DFS)?
```c
#include <stdio.h>
int g[5][5] = {
    {0, 1, 1, 0, 0},
    {1, 0, 0, 1, 0},
    {1, 0, 0, 0, 1},
    {0, 1, 0, 0, 1},
    {0, 0, 1, 1, 0}
};
int visited[5];
void dfs(int u) {
    int v;
    visited[u] = 1;
    printf("%d ", u);
    for (v = 0; v < 5; v++)
        if (g[u][v] == 1 && !visited[v])
            dfs(v);
}
int main() {
    dfs(0);
    return 0;
}
```
(a) `0 1 2 3 4`
(b) `0 1 3 2 4`
(c) `0 2 4 3 1`
(d) `0 1 3 4 2`

Use this undirected graph for **Q9** and **Q10** (neighbours are taken in **alphabetical order**):

```
    A ----- B
    |       |
    C ----- D
    |       |
    E ----- F
```

**Q9.** The **BFS** order starting from vertex **C** is:
(a) `C A B D E F`
(b) `C A D E B F`
(c) `C D E A B F`
(d) `C A D B E F`

**Q10.** The **DFS** order starting from vertex **A** is:
(a) `A B D C E F`
(b) `A B C D E F`
(c) `A C E F D B`
(d) `A B D F E C`

**Q11.** The time complexity of BFS (or DFS) on a graph stored as an **adjacency list** is:
(a) `O(V)`
(b) `O(E)`
(c) `O(V²)`
(d) `O(V + E)`

**Q12.** An undirected weighted graph has the edges
`A-B 2, A-C 6, B-C 3, B-D 8, C-D 2, C-E 9, D-E 4`.
Using Dijkstra's algorithm, the shortest distance from **A** to **E** is:
(a) 15
(b) 10
(c) 11
(d) 14

**Q13.** What is the output of this program (Dijkstra, source = vertex 0)?
```c
#include <stdio.h>
#define V 4
#define INF 9999
int g[V][V] = {
    {0, 5, 2, 0},
    {5, 0, 1, 4},
    {2, 1, 0, 7},
    {0, 4, 7, 0}
};
int main() {
    int dist[V], done[V], i, k, u, v;
    for (i = 0; i < V; i++) { dist[i] = INF; done[i] = 0; }
    dist[0] = 0;
    for (k = 0; k < V; k++) {
        u = -1;
        for (i = 0; i < V; i++)
            if (!done[i] && (u == -1 || dist[i] < dist[u]))
                u = i;
        done[u] = 1;
        for (v = 0; v < V; v++)
            if (g[u][v] && !done[v] && dist[u] + g[u][v] < dist[v])
                dist[v] = dist[u] + g[u][v];
    }
    for (i = 0; i < V; i++)
        printf("%d ", dist[i]);
    return 0;
}
```
(a) `0 3 2 7`
(b) `0 5 2 9`
(c) `0 5 2 7`
(d) `0 3 2 9`

**Q14.** Dijkstra's algorithm may give a **wrong** answer when the graph:
(a) Is undirected
(b) Has edges with negative weights
(c) Has more edges than vertices
(d) Is stored as an adjacency list

**Q15.** For a graph with `V` vertices and `E` edges, Bellman-Ford relaxes **all** the edges how
many times (before the negative cycle check)?
(a) `V` times
(b) `E` times
(c) `V × E` times
(d) `V - 1` times

**Q16.** What is the output of this program (Bellman-Ford, source = vertex 0)?
```c
#include <stdio.h>
#define INF 9999
struct Edge { int u, v, w; };
int main() {
    struct Edge e[] = { {0, 1, 4}, {0, 2, 2}, {2, 1, -3}, {1, 3, 2} };
    int dist[4] = {0, INF, INF, INF};
    int i, j;
    for (i = 1; i <= 3; i++)
        for (j = 0; j < 4; j++)
            if (dist[e[j].u] != INF && dist[e[j].u] + e[j].w < dist[e[j].v])
                dist[e[j].v] = dist[e[j].u] + e[j].w;
    for (i = 0; i < 4; i++)
        printf("%d ", dist[i]);
    return 0;
}
```
(a) `0 4 2 6`
(b) `0 -1 2 6`
(c) `0 -1 2 1`
(d) `0 4 2 1`

**Q17.** Bellman-Ford finds out that the graph has a **negative cycle** when:
(a) After `V - 1` passes, some edge can **still** make a distance smaller
(b) Some edge has a negative weight
(c) A vertex has `dist = INF` at the end
(d) Two vertices have the same distance

**Q18.** What is the output of this program (Floyd-Warshall)?
```c
#include <stdio.h>
#define INF 999
int main() {
    int d[3][3] = {
        {  0,   4,  11},
        {  6,   0,   2},
        {  3, INF,   0}
    };
    int i, j, k;
    for (k = 0; k < 3; k++)
        for (i = 0; i < 3; i++)
            for (j = 0; j < 3; j++)
                if (d[i][k] + d[k][j] < d[i][j])
                    d[i][j] = d[i][k] + d[k][j];
    for (i = 0; i < 3; i++) {
        for (j = 0; j < 3; j++)
            printf("%d ", d[i][j]);
        printf("\n");
    }
    return 0;
}
```
(a)
```
0 4 11
6 0 2
3 999 0
```
(b)
```
0 4 6
5 0 2
3 7 0
```
(c)
```
0 4 6
6 0 2
3 7 0
```
(d)
```
0 4 6
5 0 2
3 999 0
```

**Q19.** The time complexity of the Floyd-Warshall algorithm for a graph with `V` vertices is:
(a) `O(V²)`
(b) `O(V × E)`
(c) `O(V³)`
(d) `O(E log V)`

**Q20.** Which algorithm finds the shortest distance between **every pair** of vertices, and also
works when some edges have **negative** weights (but no negative cycle)?
(a) Breadth First Search
(b) Dijkstra's algorithm
(c) Depth First Search
(d) Floyd-Warshall algorithm

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | b | 11 | d |
| 2 | c | 12 | c |
| 3 | a | 13 | a |
| 4 | d | 14 | b |
| 5 | b | 15 | d |
| 6 | a | 16 | c |
| 7 | c | 17 | a |
| 8 | d | 18 | b |
| 9 | b | 19 | c |
| 10 | a | 20 | d |
