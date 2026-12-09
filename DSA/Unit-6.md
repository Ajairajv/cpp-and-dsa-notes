# DSA — Unit 6

Simple notes for all Unit 6 topics. All programs are in **C++**.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**
```bash
g++ program.cpp -o program
./program
```

### Topics
44. [Graphs: introduction, terminology and representation](#44-graphs-introduction-terminology-and-representation)
45. [Breadth First Search (BFS)](#45-breadth-first-search-bfs)
46. [Depth First Search (DFS)](#46-depth-first-search-dfs)
47. [Shortest path: Dijkstra's algorithm](#47-shortest-path-dijkstras-algorithm)
48. [Bellman-Ford algorithm](#48-bellman-ford-algorithm)
49. [Floyd-Warshall algorithm](#49-floyd-warshall-algorithm)

---

## 44. Graphs: introduction, terminology and representation

**What it is**

A **graph** is a non-linear data structure made of:
- **vertices** (also called **nodes**) — the points, and
- **edges** — the lines that join two vertices.

We write a graph as **G = (V, E)**, where `V` is the set of vertices and `E` is the set of edges.

Think of a city map. The places are the **vertices**, and the roads between them are the
**edges**. Google Maps, Facebook friends and computer networks are all stored as graphs.

```
    0 ------ 1 ------ 3 ------ 4
     \      /
      \    /
        2

V = {0, 1, 2, 3, 4}
E = {(0,1), (0,2), (1,2), (1,3), (3,4)}      -> 5 vertices, 5 edges
```

A **tree** (which you will study later) is also a graph — a graph with **no cycle**. A graph is
more general: it can have cycles, and any vertex can be joined to any other vertex.

**Types of graphs**

| Type | Meaning | Example |
|---|---|---|
| **Undirected** | Edges have **no direction**. Edge `(u, v)` means you can go `u → v` **and** `v → u`. | Facebook friends (both are friends of each other) |
| **Directed** (digraph) | Every edge has a **direction** (an arrow). Edge `u → v` does **not** mean `v → u`. | Instagram "follow", one-way roads |
| **Weighted** | Every edge has a number (**weight** / cost), e.g. distance, time, price. | Road map with km on each road |
| **Unweighted** | Edges have no number (or every edge counts as 1). | Friend network |

```
 Undirected          Directed             Weighted (undirected)
                                                  4
  A ---- B           A ----> B             A ---------- B
  |      |           ^       |             |            |
  |      |           |       v            1|            |2
  C ---- D           C <---- D             C ---------- D
                                                  5
```

**Basic terms**

| Term | Meaning |
|---|---|
| **Adjacent** (neighbours) | Two vertices joined by an edge. In the first graph, `1` and `3` are adjacent. |
| **Degree** of a vertex | Number of edges touching it (undirected graph). `deg(1) = 3`. |
| **In-degree / Out-degree** | For a directed graph: number of edges coming **in** / going **out** of a vertex. |
| **Path** | A sequence of vertices where each next vertex is joined to the previous one, e.g. `0 → 1 → 3 → 4`. |
| **Path length** | Number of edges on the path (or the total weight in a weighted graph). |
| **Cycle** | A path that **starts and ends at the same vertex**, e.g. `0 → 1 → 2 → 0`. |
| **Connected graph** | There is a path between **every** pair of vertices. |
| **Self loop** | An edge from a vertex to **itself**. |
| **Complete graph** | Every vertex is joined to **every other** vertex. It has `n(n-1)/2` edges. |

**Two useful facts**
- In any undirected graph: **sum of all degrees = 2 × number of edges** (each edge touches 2
  vertices, so it is counted twice).
- An undirected graph with `n` vertices can have at most **`n(n-1)/2`** edges. A directed graph
  can have at most **`n(n-1)`** edges.

**Representation 1: Adjacency matrix**

A 2-D array `adj[V][V]`.
- `adj[i][j] = 1` if there is an edge from `i` to `j`, else `0`.
- For a **weighted** graph, store the **weight** instead of `1`.
- For an **undirected** graph the matrix is **symmetric** (`adj[i][j] == adj[j][i]`).

```
For the graph above:      0  1  2  3  4
                     0  [ 0  1  1  0  0 ]
                     1  [ 1  0  1  1  0 ]
                     2  [ 1  1  0  0  0 ]
                     3  [ 0  1  0  0  1 ]
                     4  [ 0  0  0  1  0 ]
```

**Representation 2: Adjacency list**

An array of lists. List number `i` holds all the **neighbours** of vertex `i`.

```
0 -> 1 -> 2
1 -> 0 -> 2 -> 3
2 -> 0 -> 1
3 -> 1 -> 4
4 -> 3
```

**Matrix vs List**

| | Adjacency matrix | Adjacency list |
|---|---|---|
| Memory | `O(V²)` — always, even if few edges | `O(V + E)` — only real edges are stored |
| Is there an edge `u–v`? | `O(1)` — just check `adj[u][v]` | `O(degree of u)` — search the list |
| Find all neighbours of `u` | `O(V)` — scan the whole row | `O(degree of u)` |
| Best for | **Dense** graphs (many edges) | **Sparse** graphs (few edges) — most real graphs |

**Program**

```cpp
#include <iostream>
#include <vector>
using namespace std;

#define V 5                    // number of vertices: 0, 1, 2, 3, 4

int adjMatrix[V][V];           // adjacency matrix (all 0 at the start)
vector<int> adjList[V];        // adjacency list: one list for each vertex

// add an UNDIRECTED edge u - v
void addEdge(int u, int v) {
    adjMatrix[u][v] = 1;       // u is joined to v
    adjMatrix[v][u] = 1;       // and v is joined to u (undirected)
    adjList[u].push_back(v);
    adjList[v].push_back(u);
}

int main() {
    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(1, 2);
    addEdge(1, 3);
    addEdge(3, 4);

    cout << "Adjacency matrix:" << endl;
    cout << "   ";
    for (int j = 0; j < V; j++) cout << j << " ";
    cout << endl;
    for (int i = 0; i < V; i++) {
        cout << i << ": ";
        for (int j = 0; j < V; j++)
            cout << adjMatrix[i][j] << " ";
        cout << endl;
    }

    cout << endl << "Adjacency list:" << endl;
    for (int i = 0; i < V; i++) {
        cout << i << " -> ";
        for (int j = 0; j < (int)adjList[i].size(); j++)
            cout << adjList[i][j] << " ";
        cout << endl;
    }

    cout << endl << "Degree of each vertex:" << endl;
    int total = 0;
    for (int i = 0; i < V; i++) {
        cout << "deg(" << i << ") = " << adjList[i].size() << endl;
        total += adjList[i].size();
    }
    cout << "Sum of degrees = " << total << " = 2 x (number of edges)" << endl;
    return 0;
}
```

**Output**
```
Adjacency matrix:
   0 1 2 3 4
0: 0 1 1 0 0
1: 1 0 1 1 0
2: 1 1 0 0 0
3: 0 1 0 0 1
4: 0 0 0 1 0

Adjacency list:
0 -> 1 2
1 -> 0 2 3
2 -> 0 1
3 -> 1 4
4 -> 3

Degree of each vertex:
deg(0) = 2
deg(1) = 3
deg(2) = 2
deg(3) = 2
deg(4) = 1
Sum of degrees = 10 = 2 x (number of edges)
```

**Practice question**

**Q44.** A **directed** graph has 4 vertices (0 to 3) and the edges `0→1, 0→2, 1→2, 2→0, 2→3`.
Write its adjacency matrix and adjacency list, and find the **in-degree** and **out-degree** of
every vertex. Write a C++ program to check your answer.

---

## 45. Breadth First Search (BFS)

**What it is**

**Traversal** of a graph means **visiting every vertex once**. There are two main ways: **BFS**
and **DFS**.

**BFS (Breadth First Search)** visits the graph **level by level**:
1. First the start vertex,
2. then **all** its neighbours (level 1),
3. then all the neighbours of those (level 2), and so on.

Think of a stone dropped in water — the ripples spread out in circles, nearest first.

BFS uses a **queue** (FIFO). The vertex that is found first is also explored first.

**Why do we need a `visited[]` array?** A graph can have cycles. Without `visited[]`, we would
reach the same vertex again and again and loop forever.

**Algorithm: BFS(start)**

1. Mark `start` as visited and **enqueue** it.
2. While the queue is not empty:
   - **dequeue** a vertex `u` and visit (print) it.
   - for every neighbour `v` of `u`: if `v` is **not visited**, mark it visited and **enqueue** it.

**Example graph** (undirected; neighbours are visited in **increasing order**)

```
          0
         / \
        1   2
       / \ /
      3   4
       \ /
        5

Adjacency list:
0 -> 1 2
1 -> 0 3 4
2 -> 0 4
3 -> 1 5
4 -> 1 2 5
5 -> 3 4
```

**Trace: BFS from vertex 0**

| Step | Dequeue (visit) | Unvisited neighbours added | Queue after (front → rear) |
|---|---|---|---|
| start | — | 0 | 0 |
| 1 | 0 | 1, 2 | 1 2 |
| 2 | 1 | 3, 4 | 2 3 4 |
| 3 | 2 | — (0 and 4 are already visited) | 3 4 |
| 4 | 3 | 5 | 4 5 |
| 5 | 4 | — | 5 |
| 6 | 5 | — | (empty) |

BFS order = **0 1 2 3 4 5**

```
Level 0:  0
Level 1:  1  2
Level 2:  3  4
Level 3:  5
```

**Important:** the level of a vertex = the **smallest number of edges** from the start vertex.
So in an **unweighted** graph, BFS finds the **shortest path** (fewest edges).

**Note:** BFS order is **not unique**. If neighbours are taken in a different order, we get a
different (but still correct) BFS order. That is why questions always say "take neighbours in
increasing / alphabetical order".

**Program**

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

#define V 6

vector<int> adj[V];                // adjacency list

void addEdge(int u, int v) {       // undirected edge
    adj[u].push_back(v);
    adj[v].push_back(u);
}

void BFS(int start) {
    bool visited[V] = {false};
    int level[V];                  // number of edges from start
    queue<int> q;

    visited[start] = true;         // mark the start vertex and put it in the queue
    level[start] = 0;
    q.push(start);

    cout << "BFS order: ";
    while (!q.empty()) {
        int u = q.front();         // 1. take out the vertex at the front
        q.pop();
        cout << u << " ";          // 2. visit (print) it

        // 3. add all its UNVISITED neighbours at the rear
        for (int i = 0; i < (int)adj[u].size(); i++) {
            int v = adj[u][i];
            if (!visited[v]) {
                visited[v] = true; // mark when we ADD it, so it is never added twice
                level[v] = level[u] + 1;
                q.push(v);
            }
        }
    }
    cout << endl;

    for (int i = 0; i < V; i++)
        cout << "Vertex " << i << " is at level " << level[i] << endl;
}

int main() {
    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(1, 3);
    addEdge(1, 4);
    addEdge(2, 4);
    addEdge(3, 5);
    addEdge(4, 5);

    BFS(0);
    return 0;
}
```

**Output**
```
BFS order: 0 1 2 3 4 5
Vertex 0 is at level 0
Vertex 1 is at level 1
Vertex 2 is at level 1
Vertex 3 is at level 2
Vertex 4 is at level 2
Vertex 5 is at level 3
```

**Complexity**

| Representation | Time | Why |
|---|---|---|
| Adjacency list | **O(V + E)** | every vertex is dequeued once, every edge is checked once (twice if undirected) |
| Adjacency matrix | **O(V²)** | for every vertex we scan a whole row of `V` boxes |

Extra space: **O(V)** for the queue and `visited[]`.

**Uses of BFS:** shortest path in an unweighted graph, finding all vertices at distance `k`,
checking if a graph is connected, "people you may know" (friends of friends) in social networks.

**Practice question**

**Q45.** For the same example graph, do a **BFS starting from vertex 2** (neighbours in
increasing order). Show the queue after each step and write the BFS order.

---

## 46. Depth First Search (DFS)

**What it is**

**DFS (Depth First Search)** goes **as deep as possible** along one path. When it reaches a vertex
with no unvisited neighbour, it **comes back (backtracks)** one step and tries another path.

Think of walking in a maze: you keep going forward; when you hit a dead end, you go back to the
last turning and try the next road.

DFS uses a **stack** (LIFO). We can use:
- **recursion** — the function call stack works as the stack for us, or
- our **own stack** — in a loop.

**Algorithm: DFS(u)** (recursive)

1. Mark `u` as visited and visit (print) it.
2. For every neighbour `v` of `u`: if `v` is **not visited**, call **DFS(v)**.

**Trace: DFS from vertex 0** (same graph as BFS, neighbours in increasing order)

```
          0
         / \
        1   2
       / \ /
      3   4
       \ /
        5
```

```
DFS(0)  visit 0   neighbours 1, 2       -> 1 is unvisited, go deeper
 DFS(1)  visit 1   neighbours 0, 3, 4   -> 0 visited, 3 unvisited, go deeper
  DFS(3)  visit 3   neighbours 1, 5     -> 5 unvisited, go deeper
   DFS(5)  visit 5   neighbours 3, 4    -> 4 unvisited, go deeper
    DFS(4)  visit 4   neighbours 1, 2, 5 -> 2 unvisited, go deeper
     DFS(2)  visit 2   neighbours 0, 4  -> both visited, go BACK
    back in DFS(4): 5 is visited       -> go BACK
   back in DFS(5): done                -> go BACK
  back in DFS(3): done                 -> go BACK
 back in DFS(1): 4 is visited          -> go BACK
back in DFS(0): 2 is visited           -> finished
```

DFS order = **0 1 3 5 4 2**

Compare with BFS order `0 1 2 3 4 5` — DFS went deep down to `5` before it ever visited `2`.

**DFS using our own stack**

1. Push `start`.
2. While the stack is not empty: **pop** `u`. If `u` is already visited, skip it. Otherwise
   visit it, and push all its unvisited neighbours **in reverse order** (so the smallest one is on
   the top and comes out first).

| Pop | Visit? | Push (reverse order) | Stack after (bottom → top) |
|---|---|---|---|
| — | — | 0 | 0 |
| 0 | yes | 2, 1 | 2 1 |
| 1 | yes | 4, 3 | 2 4 3 |
| 3 | yes | 5 | 2 4 5 |
| 5 | yes | 4 | 2 4 4 |
| 4 | yes | 2 | 2 4 2 |
| 2 | yes | — | 2 4 |
| 4 | no (already visited) | — | 2 |
| 2 | no (already visited) | — | (empty) |

DFS order = **0 1 3 5 4 2** — the same as the recursive version.

**BFS vs DFS**

| BFS | DFS |
|---|---|
| Goes **level by level** (wide first) | Goes **deep first**, then backtracks |
| Uses a **queue** (FIFO) | Uses a **stack** (LIFO) or recursion |
| Finds the **shortest path** (fewest edges) in an unweighted graph | Does **not** give the shortest path |
| Needs more memory when the graph is wide | Needs more memory when the graph is deep |
| Uses: shortest path, nearest friends, web crawling level by level | Uses: cycle detection, maze solving, connected components, topological sort |
| Time: `O(V + E)` (list), `O(V²)` (matrix) | Time: `O(V + E)` (list), `O(V²)` (matrix) |

**Program**

```cpp
#include <iostream>
#include <vector>
#include <stack>
using namespace std;

#define V 6

vector<int> adj[V];
bool visited[V];

void addEdge(int u, int v) {       // undirected edge
    adj[u].push_back(v);
    adj[v].push_back(u);
}

// 1. RECURSIVE DFS: go as deep as possible, then come back
void DFS(int u) {
    visited[u] = true;
    cout << u << " ";
    for (int i = 0; i < (int)adj[u].size(); i++) {
        int v = adj[u][i];
        if (!visited[v])
            DFS(v);                // go deeper from v
    }
}

// 2. DFS USING OUR OWN STACK
void DFSStack(int start) {
    bool seen[V] = {false};
    stack<int> st;
    st.push(start);
    while (!st.empty()) {
        int u = st.top();
        st.pop();
        if (seen[u]) continue;     // already visited, skip it
        seen[u] = true;
        cout << u << " ";
        // push neighbours in REVERSE order, so the smallest one
        // is on the top and gets visited first
        for (int i = (int)adj[u].size() - 1; i >= 0; i--) {
            int v = adj[u][i];
            if (!seen[v])
                st.push(v);
        }
    }
}

int main() {
    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(1, 3);
    addEdge(1, 4);
    addEdge(2, 4);
    addEdge(3, 5);
    addEdge(4, 5);

    cout << "DFS (recursive)  : ";
    DFS(0);
    cout << endl;

    cout << "DFS (using stack): ";
    DFSStack(0);
    cout << endl;
    return 0;
}
```

**Output**
```
DFS (recursive)  : 0 1 3 5 4 2
DFS (using stack): 0 1 3 5 4 2
```

**Complexity:** same as BFS — **O(V + E)** with an adjacency list, **O(V²)** with an adjacency
matrix. Extra space **O(V)** for `visited[]` and the stack.

**Note:** if the graph is **not connected**, one call of `DFS(0)` (or `BFS(0)`) visits only the
part that can be reached from `0`. To visit everything, run DFS again from every vertex that is
still unvisited. Each such run finds one **connected component**.

**Practice question**

**Q46.** A graph has 7 vertices (0 to 6) and the edges `0-1, 0-2, 3-4, 5-6`. Write a C++ program
that uses DFS to **count the connected components** and print the vertices of each component.

---

## 47. Shortest path: Dijkstra's algorithm

**What it is**

In a **weighted** graph, the **shortest path** between two vertices is the path with the
**smallest total weight** (not the fewest edges).

**Dijkstra's algorithm** finds the shortest distance from **one source vertex to all other
vertices**. This is called the **single-source shortest path** problem.

**Rule:** all edge weights must be **non-negative** (0 or more).

**Key idea: relaxation**

`dist[v]` = the shortest distance to `v` found **so far**. At the start, `dist[source] = 0` and
every other `dist` = **∞** (infinity).

**Relaxing** an edge `u → v` with weight `w` means checking if going **through `u`** is a better
way to reach `v`:

```
if (dist[u] + w < dist[v])
    dist[v] = dist[u] + w;        // found a shorter way to v
```

**Algorithm (greedy)**

1. `dist[source] = 0`, all others `= ∞`. No vertex is "done" yet.
2. Pick the **not-done** vertex `u` with the **smallest** `dist`. Mark it **done** — its distance
   is now final.
3. **Relax** every edge going out of `u`.
4. Repeat steps 2–3 until all vertices are done.

It is called **greedy** because at every step it picks the vertex that looks best right now
(the closest one).

**Example graph** (undirected, weighted; source = A)

```
            4
     A ----------- B
     |           / |
    1|        2/   |1
     |       /     |
     C ----------- D ----------- E
            5             3
```

Edges: `A-B 4, A-C 1, B-C 2, B-D 1, C-D 5, D-E 3`

**Trace table** (each row shows `dist[]` **after** the picked vertex is relaxed)

| Pick (done) | A | B | C | D | E | What happened |
|---|---|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ | ∞ | only the source is known |
| A | 0 | 4 | 1 | ∞ | ∞ | A→B = 4, A→C = 1 |
| C | 0 | **3** | 1 | 6 | ∞ | C has the smallest dist (1). C→B = 1+2 = 3 < 4, so B = 3. C→D = 1+5 = 6 |
| B | 0 | 3 | 1 | **4** | ∞ | B→D = 3+1 = 4 < 6, so D = 4 |
| D | 0 | 3 | 1 | 4 | 7 | D→E = 4+3 = 7 |
| E | 0 | 3 | 1 | 4 | 7 | nothing to relax |

Final shortest distances from A: **A = 0, B = 3, C = 1, D = 4, E = 7**.

Notice: the direct edge `A-B` (4) is **not** the shortest way to B. The path `A → C → B` (1 + 2
= 3) is shorter. Dijkstra finds this by relaxation.

To print the actual **path**, we also store `parent[v]` = the vertex from which `v` got its best
distance. Then we walk back from `v` to the source.

**Program**

(Array version — it searches for the smallest `dist` with a simple loop.)

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

#define V 5
#define INF 99999                   // "infinity" = no path known yet

int graph[V][V] = {                 // 0 means "no edge"
//    A  B  C  D  E
    { 0, 4, 1, 0, 0 },   // A
    { 4, 0, 2, 1, 0 },   // B
    { 1, 2, 0, 5, 0 },   // C
    { 0, 1, 5, 0, 3 },   // D
    { 0, 0, 0, 3, 0 }    // E
};
char name[V] = {'A', 'B', 'C', 'D', 'E'};

void printDist(int dist[]) {
    for (int i = 0; i < V; i++) {
        if (dist[i] == INF) cout << setw(5) << "INF";
        else                cout << setw(5) << dist[i];
    }
    cout << endl;
}

void dijkstra(int src) {
    int dist[V];            // shortest distance found so far
    bool done[V];           // true = distance is final
    int parent[V];          // previous vertex on the shortest path

    for (int i = 0; i < V; i++) {
        dist[i] = INF;
        done[i] = false;
        parent[i] = -1;
    }
    dist[src] = 0;

    cout << "Pick     A    B    C    D    E" << endl;
    cout << "start";
    printDist(dist);

    for (int count = 0; count < V; count++) {
        // 1. pick the NOT-done vertex with the smallest distance
        int u = -1;
        for (int i = 0; i < V; i++)
            if (!done[i] && (u == -1 || dist[i] < dist[u]))
                u = i;
        done[u] = true;

        // 2. relax all edges going out of u
        for (int v = 0; v < V; v++) {
            if (graph[u][v] != 0 && !done[v] &&
                dist[u] + graph[u][v] < dist[v]) {
                dist[v] = dist[u] + graph[u][v];
                parent[v] = u;
            }
        }
        cout << "  " << name[u] << "  ";
        printDist(dist);
    }

    cout << endl << "Shortest paths from " << name[src] << ":" << endl;
    for (int i = 0; i < V; i++) {
        // build the path backwards using parent[]
        char path[V];
        int len = 0;
        for (int x = i; x != -1; x = parent[x])
            path[len++] = name[x];
        cout << name[i] << ": distance " << dist[i] << ", path ";
        for (int k = len - 1; k >= 0; k--) {
            cout << path[k];
            if (k > 0) cout << "->";
        }
        cout << endl;
    }
}

int main() {
    dijkstra(0);            // source = A
    return 0;
}
```

**Output**
```
Pick     A    B    C    D    E
start    0  INF  INF  INF  INF
  A      0    4    1  INF  INF
  C      0    3    1    6  INF
  B      0    3    1    4  INF
  D      0    3    1    4    7
  E      0    3    1    4    7

Shortest paths from A:
A: distance 0, path A
B: distance 3, path A->C->B
C: distance 1, path A->C
D: distance 4, path A->C->B->D
E: distance 7, path A->C->B->D->E
```

**Complexity**

| Version | Time |
|---|---|
| Array (simple loop to find the smallest, like above) | **O(V²)** |
| Min-heap / priority queue with adjacency list | **O((V + E) log V)** |

**Why Dijkstra fails with negative weights**

Once a vertex is marked **done**, Dijkstra **never changes** its distance again. This is safe only
if all weights are ≥ 0 — then no later path can become shorter. A **negative** edge can make a
later path shorter, but Dijkstra has already "closed" that vertex.

Example (directed): `A→B 2, A→C 5, C→B -4, B→D 1`, source = A.

```
        2          1
   A ------> B ------> D
   |         ^
  5|         | -4
   v         |
   C --------+
```

| Pick (done) | A | B | C | D |
|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ |
| A | 0 | 2 | 5 | ∞ |
| B | 0 | 2 | 5 | 3 |
| D | 0 | 2 | 5 | 3 |
| C | 0 | 2 | 5 | 3 ← C→B gives 5 + (-4) = 1, but B is already **done**, so it is ignored |

Dijkstra says `B = 2, D = 3`. The correct answer is `B = 1` (path A→C→B) and `D = 2`
(A→C→B→D). So Dijkstra gives a **wrong** answer. For negative weights, use **Bellman-Ford**
(next topic).

**Practice question**

**Q47.** A directed graph has the edges `S→A 10, S→B 3, B→A 4, A→C 2, B→C 8, B→D 2, D→C 5`.
Use Dijkstra's algorithm to find the shortest distance from `S` to every vertex. Show the
`dist[]` table after each step.

---

## 48. Bellman-Ford algorithm

**What it is**

**Bellman-Ford** also solves the **single-source shortest path** problem, like Dijkstra. But:
- it **works with negative edge weights**, and
- it can **detect a negative cycle**.

It is slower than Dijkstra, so we use it only when the graph has negative weights.

**What is a negative cycle?**

A cycle whose total weight is **less than 0**. Example: `1 → 2 → 3 → 1` with weights
`2, -4, 1` → total = `-1`. Each time you go around it, the path becomes 1 cheaper — so the
"shortest path" can become −∞. Shortest paths are **not defined** if a negative cycle can be
reached from the source.

**Key idea**

A shortest path in a graph with `V` vertices has at most **`V - 1` edges** (it never needs to visit
a vertex twice). If we **relax every edge** once, all shortest paths with 1 edge become correct.
Relax every edge again, all paths with 2 edges become correct ... So after **`V - 1` rounds**,
every shortest path is correct.

**Algorithm**

1. `dist[source] = 0`, all others `= ∞`.
2. Repeat **`V - 1` times**: for **every edge** `u → v` with weight `w`:
   `if (dist[u] != ∞ && dist[u] + w < dist[v])  dist[v] = dist[u] + w;`
3. **Negative cycle check:** go through all edges **one more time**. If any `dist[v]` can still
   become smaller, the graph has a **negative cycle**.

**Example graph 1** (directed, 5 vertices, has a negative edge but no negative cycle)

```
         5            -2            3            2
   0 --------> 1 --------> 2 --------> 3 --------> 4
   |                       ^
   +-----------------------+
              4
```

Edges, in the order the program checks them:
`(3→4, 2), (2→3, 3), (1→2, -2), (0→1, 5), (0→2, 4)`

(We listed them in a "bad" order on purpose, to show why we need `V - 1` rounds.)

| Pass | 0 | 1 | 2 | 3 | 4 | What changed |
|---|---|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ | ∞ | |
| 1 | 0 | 5 | 4 | ∞ | ∞ | 0→1 = 5, 0→2 = 4 (the first three edges start at ∞, so they are skipped) |
| 2 | 0 | 5 | **3** | 7 | ∞ | 2→3 = 4+3 = 7; then 1→2 = 5-2 = 3 < 4, so dist[2] = 3 |
| 3 | 0 | 5 | 3 | **6** | 9 | 3→4 = 7+2 = 9; 2→3 = 3+3 = 6 < 7 |
| 4 | 0 | 5 | 3 | 6 | **8** | 3→4 = 6+2 = 8 < 9 |

After `V - 1 = 4` passes: **0, 5, 3, 6, 8**. One more check changes nothing, so there is no
negative cycle.

(If the edges were listed in a "good" order — from the source outwards — everything would be
correct after pass 1. We cannot know the good order in general, so we always do `V - 1` passes.)

**Program**

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

#define INF 99999

struct Edge {
    int u, v, w;            // edge u -> v with weight w
};

void printDist(int dist[], int V) {
    for (int i = 0; i < V; i++) {
        if (dist[i] == INF) cout << setw(5) << "INF";
        else                cout << setw(5) << dist[i];
    }
    cout << endl;
}

// returns false if a negative cycle is found
bool bellmanFord(Edge e[], int V, int E, int src) {
    int dist[20];           // enough for up to 20 vertices
    for (int i = 0; i < V; i++)
        dist[i] = INF;
    dist[src] = 0;

    cout << "Pass     0    1    2    3    4" << endl;
    cout << "start";
    printDist(dist, V);

    // STEP 1: relax ALL edges, (V - 1) times
    for (int pass = 1; pass <= V - 1; pass++) {
        for (int j = 0; j < E; j++) {
            int u = e[j].u, v = e[j].v, w = e[j].w;
            if (dist[u] != INF && dist[u] + w < dist[v])
                dist[v] = dist[u] + w;
        }
        cout << "  " << pass << "  ";
        printDist(dist, V);
    }

    // STEP 2: one more round. If anything still gets smaller,
    //         there is a negative cycle.
    for (int j = 0; j < E; j++) {
        int u = e[j].u, v = e[j].v, w = e[j].w;
        if (dist[u] != INF && dist[u] + w < dist[v])
            return false;
    }
    return true;
}

int main() {
    // Graph 1: has a negative edge (1 -> 2 = -2), but NO negative cycle
    // (edges are listed in a "bad" order on purpose)
    Edge g1[] = { {3, 4, 2}, {2, 3, 3}, {1, 2, -2}, {0, 1, 5}, {0, 2, 4} };
    cout << "Graph 1:" << endl;
    if (bellmanFord(g1, 5, 5, 0))
        cout << "No negative cycle. Last row = shortest distances." << endl;
    else
        cout << "Negative cycle found!" << endl;

    // Graph 2: cycle 1 -> 2 -> 3 -> 1 has total weight 2 + (-4) + 1 = -1
    Edge g2[] = { {0, 1, 1}, {1, 2, 2}, {2, 3, -4}, {3, 1, 1}, {3, 4, 2} };
    cout << endl << "Graph 2:" << endl;
    if (bellmanFord(g2, 5, 5, 0))
        cout << "No negative cycle. Last row = shortest distances." << endl;
    else
        cout << "Negative cycle found! Shortest paths are not defined." << endl;
    return 0;
}
```

**Output**
```
Graph 1:
Pass     0    1    2    3    4
start    0  INF  INF  INF  INF
  1      0    5    4  INF  INF
  2      0    5    3    7  INF
  3      0    5    3    6    9
  4      0    5    3    6    8
No negative cycle. Last row = shortest distances.

Graph 2:
Pass     0    1    2    3    4
start    0  INF  INF  INF  INF
  1      0    0    3   -1    1
  2      0   -1    2   -2    0
  3      0   -2    1   -3   -1
  4      0   -3    0   -4   -2
Negative cycle found! Shortest paths are not defined.
```

In graph 2, the distances keep going down in **every** pass (because of the negative cycle),
and they would still go down in the extra check. That is how the cycle is detected.

**Complexity:** **O(V × E)** time — `V - 1` passes, and each pass checks all `E` edges.
Space: **O(V)** for `dist[]`.

**Dijkstra vs Bellman-Ford**

| Dijkstra | Bellman-Ford |
|---|---|
| Greedy — picks the closest vertex each time | Relaxes **all** edges, `V - 1` times |
| Negative weights **not** allowed | Negative weights **allowed** |
| Cannot detect a negative cycle | **Detects** a negative cycle |
| Faster: `O(V²)` or `O((V + E) log V)` | Slower: `O(V × E)` |

**Practice question**

**Q48.** A directed graph has 4 vertices `A, B, C, D` and these edges, checked in this order:
`A→B 4, A→C 5, B→C -3, C→D 2, D→B 1`. Run Bellman-Ford from `A`. Show `dist[]` after each pass.
Is there a negative cycle?

---

## 49. Floyd-Warshall algorithm

**What it is**

Dijkstra and Bellman-Ford find shortest paths from **one** source. **Floyd-Warshall** finds the
shortest distance between **every pair** of vertices (from every vertex to every other vertex).
This is called the **all-pairs shortest path** problem.

- It works with **negative edges** too (but **not** with negative cycles).
- It uses a **matrix** and **dynamic programming** (build the answer step by step, using answers
  of smaller steps).

**Key idea**

Number the vertices `1, 2, ..., n`. Make a distance matrix `D`:
- `D0` = the weight matrix: `D[i][j]` = weight of edge `i → j`, `0` on the diagonal, `∞` if
  there is no edge.
- `Dk` = shortest distances when we are allowed to go **through** vertices `1, 2, ..., k` only.

To make `Dk` from `D(k-1)`, for every pair `(i, j)` ask: "Is it shorter to go **through k**?"

```
D[i][j] = min( D[i][j] ,  D[i][k] + D[k][j] )
               (old way)   (go i -> k, then k -> j)
```

After `k = n`, the matrix `Dn` holds the shortest distance for every pair.

**Easy trick for hand calculation:** in `Dk`, **row k and column k do not change**, and the
diagonal stays 0. For every other box, add "the box in row k (same column)" + "the box in column
k (same row)", and keep the smaller value.

**Algorithm (three nested loops — `k` must be the OUTER loop)**

```
for k = 1 to n
    for i = 1 to n
        for j = 1 to n
            if D[i][k] + D[k][j] < D[i][j]
                D[i][j] = D[i][k] + D[k][j]
```

**Example graph** (directed, 4 vertices)

```
   1 --3--> 2        1 --7--> 4
   2 --8--> 1        2 --2--> 3
   3 --5--> 1        3 --1--> 4
   4 --2--> 1
```

Edges: `1→2 3, 1→4 7, 2→1 8, 2→3 2, 3→1 5, 3→4 1, 4→1 2`

**D0** (the weight matrix)

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 3 | ∞ | 7 |
| **2** | 8 | 0 | 2 | ∞ |
| **3** | 5 | ∞ | 0 | 1 |
| **4** | 2 | ∞ | ∞ | 0 |

**D1** (allowed to go through vertex 1)
- `2→4`: `D[2][1] + D[1][4]` = 8 + 7 = **15** < ∞
- `3→2`: `D[3][1] + D[1][2]` = 5 + 3 = **8** < ∞
- `4→2`: `D[4][1] + D[1][2]` = 2 + 3 = **5** < ∞

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 3 | ∞ | 7 |
| **2** | 8 | 0 | 2 | **15** |
| **3** | 5 | **8** | 0 | 1 |
| **4** | 2 | **5** | ∞ | 0 |

**D2** (through vertices 1, 2)
- `1→3`: `D[1][2] + D[2][3]` = 3 + 2 = **5** < ∞
- `4→3`: `D[4][2] + D[2][3]` = 5 + 2 = **7** < ∞

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 3 | **5** | 7 |
| **2** | 8 | 0 | 2 | 15 |
| **3** | 5 | 8 | 0 | 1 |
| **4** | 2 | 5 | **7** | 0 |

**D3** (through vertices 1, 2, 3)
- `1→4`: `D[1][3] + D[3][4]` = 5 + 1 = **6** < 7
- `2→1`: `D[2][3] + D[3][1]` = 2 + 5 = **7** < 8
- `2→4`: `D[2][3] + D[3][4]` = 2 + 1 = **3** < 15

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 3 | 5 | **6** |
| **2** | **7** | 0 | 2 | **3** |
| **3** | 5 | 8 | 0 | 1 |
| **4** | 2 | 5 | 7 | 0 |

**D4** (through all vertices) — the final answer
- `2→1`: `D[2][4] + D[4][1]` = 3 + 2 = **5** < 7
- `3→1`: `D[3][4] + D[4][1]` = 1 + 2 = **3** < 5
- `3→2`: `D[3][4] + D[4][2]` = 1 + 5 = **6** < 8

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | 0 | 3 | 5 | 6 |
| **2** | **5** | 0 | 2 | 3 |
| **3** | **3** | **6** | 0 | 1 |
| **4** | 2 | 5 | 7 | 0 |

For example, the shortest way from 2 to 1 is `2 → 3 → 4 → 1` = 2 + 1 + 2 = **5** (better than
the direct edge 8).

**Program**

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

#define V 4
#define INF 99999

void printMatrix(int D[V][V], int k) {
    cout << "D" << k << ":" << endl;
    cout << "     1    2    3    4" << endl;
    for (int i = 0; i < V; i++) {
        cout << i + 1;
        for (int j = 0; j < V; j++) {
            if (D[i][j] == INF) cout << setw(5) << "INF";
            else                cout << setw(5) << D[i][j];
        }
        cout << endl;
    }
}

int main() {
    // D0 = the weight matrix (vertices are named 1, 2, 3, 4)
    int D[V][V] = {
        {   0,   3, INF,   7 },
        {   8,   0,   2, INF },
        {   5, INF,   0,   1 },
        {   2, INF, INF,   0 }
    };
    printMatrix(D, 0);

    // k = the vertex we are allowed to go THROUGH
    for (int k = 0; k < V; k++) {
        for (int i = 0; i < V; i++) {
            for (int j = 0; j < V; j++) {
                if (D[i][k] != INF && D[k][j] != INF &&
                    D[i][k] + D[k][j] < D[i][j])
                    D[i][j] = D[i][k] + D[k][j];
            }
        }
        printMatrix(D, k + 1);
    }
    return 0;
}
```

**Output**
```
D0:
     1    2    3    4
1    0    3  INF    7
2    8    0    2  INF
3    5  INF    0    1
4    2  INF  INF    0
D1:
     1    2    3    4
1    0    3  INF    7
2    8    0    2   15
3    5    8    0    1
4    2    5  INF    0
D2:
     1    2    3    4
1    0    3    5    7
2    8    0    2   15
3    5    8    0    1
4    2    5    7    0
D3:
     1    2    3    4
1    0    3    5    6
2    7    0    2    3
3    5    8    0    1
4    2    5    7    0
D4:
     1    2    3    4
1    0    3    5    6
2    5    0    2    3
3    3    6    0    1
4    2    5    7    0
```

**Tip:** when you do it by hand, check **every** box in each step, not only the ones that look
likely. For example, in D3 it is easy to miss that `2→1` becomes `2 → 3 → 1` = 7.

**Complexity:** **O(V³)** time (three nested loops), **O(V²)** space (the matrix).

**Negative cycle check:** after the algorithm, if any **diagonal** value `D[i][i]` is
**negative**, the graph has a negative cycle (going from `i` back to `i` costs less than 0).

**Comparison of the three shortest path algorithms**

| | Dijkstra | Bellman-Ford | Floyd-Warshall |
|---|---|---|---|
| Problem | Single source | Single source | **All pairs** |
| Negative edges | **No** | Yes | Yes |
| Detects negative cycle | No | **Yes** (extra round) | **Yes** (negative diagonal) |
| Method | Greedy | Relax all edges `V - 1` times | Dynamic programming (matrix) |
| Time | `O(V²)` / `O((V + E) log V)` | `O(V × E)` | `O(V³)` |
| Best for | Non-negative weights, fast single source | Graphs with negative edges | Small dense graphs, need every pair |

**Practice question**

**Q49.** A directed graph has 3 vertices and the edges `1→2 2, 1→3 9, 2→3 3, 3→1 1`. Find
`D0, D1, D2, D3` using Floyd-Warshall.

---
---

# Answers

**Q44.**

Adjacency matrix (row = from, column = to):

| | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 |
| **1** | 0 | 0 | 1 | 0 |
| **2** | 1 | 0 | 0 | 1 |
| **3** | 0 | 0 | 0 | 0 |

The matrix is **not symmetric**, because the graph is directed. Out-degree = sum of the **row**,
in-degree = sum of the **column**.

```cpp
#include <iostream>
#include <vector>
using namespace std;

#define V 4

int adjMatrix[V][V];
vector<int> adjList[V];

// add a DIRECTED edge u -> v (only one direction)
void addEdge(int u, int v) {
    adjMatrix[u][v] = 1;
    adjList[u].push_back(v);
}

int main() {
    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(1, 2);
    addEdge(2, 0);
    addEdge(2, 3);

    cout << "Adjacency matrix:" << endl;
    for (int i = 0; i < V; i++) {
        for (int j = 0; j < V; j++)
            cout << adjMatrix[i][j] << " ";
        cout << endl;
    }

    cout << "Adjacency list:" << endl;
    for (int i = 0; i < V; i++) {
        cout << i << " -> ";
        for (int j = 0; j < (int)adjList[i].size(); j++)
            cout << adjList[i][j] << " ";
        cout << endl;
    }

    for (int i = 0; i < V; i++) {
        int out = 0, in = 0;
        for (int j = 0; j < V; j++) {
            out += adjMatrix[i][j];    // row i    = edges going OUT of i
            in  += adjMatrix[j][i];    // column i = edges coming IN to i
        }
        cout << "Vertex " << i << ": in-degree = " << in
             << ", out-degree = " << out << endl;
    }
    return 0;
}
```

**Output**
```
Adjacency matrix:
0 1 1 0
0 0 1 0
1 0 0 1
0 0 0 0
Adjacency list:
0 -> 1 2
1 -> 2
2 -> 0 3
3 ->
Vertex 0: in-degree = 1, out-degree = 2
Vertex 1: in-degree = 1, out-degree = 1
Vertex 2: in-degree = 2, out-degree = 2
Vertex 3: in-degree = 1, out-degree = 0
```

Check: sum of in-degrees = sum of out-degrees = 5 = number of edges.

**Q45.** BFS from vertex 2 (adjacency list: `0: 1 2`, `1: 0 3 4`, `2: 0 4`, `3: 1 5`,
`4: 1 2 5`, `5: 3 4`)

| Step | Dequeue (visit) | Unvisited neighbours added | Queue after (front → rear) |
|---|---|---|---|
| start | — | 2 | 2 |
| 1 | 2 | 0, 4 | 0 4 |
| 2 | 0 | 1 | 4 1 |
| 3 | 4 | 5 (1 and 2 are already visited) | 1 5 |
| 4 | 1 | 3 | 5 3 |
| 5 | 5 | — | 3 |
| 6 | 3 | — | (empty) |

BFS order = **2 0 4 1 5 3**. (Checked by changing `BFS(0)` to `BFS(2)` in the program of
topic 45.)

**Q46.**
```cpp
#include <iostream>
#include <vector>
using namespace std;

#define V 7

vector<int> adj[V];
bool visited[V];

void addEdge(int u, int v) {
    adj[u].push_back(v);
    adj[v].push_back(u);
}

// visit every vertex that can be reached from u
void DFS(int u) {
    visited[u] = true;
    cout << u << " ";
    for (int i = 0; i < (int)adj[u].size(); i++)
        if (!visited[adj[u][i]])
            DFS(adj[u][i]);
}

int main() {
    addEdge(0, 1);
    addEdge(0, 2);
    addEdge(3, 4);
    addEdge(5, 6);

    int count = 0;
    for (int i = 0; i < V; i++) {
        if (!visited[i]) {          // a new, not yet reached part of the graph
            count++;
            cout << "Component " << count << ": ";
            DFS(i);
            cout << endl;
        }
    }
    cout << "Number of connected components = " << count << endl;
    return 0;
}
```

**Output**
```
Component 1: 0 1 2
Component 2: 3 4
Component 3: 5 6
Number of connected components = 3
```

Each new DFS call from `main()` starts in a part of the graph that no earlier DFS could reach,
so the number of calls = the number of connected components.

**Q47.** Source = S.

| Pick (done) | S | A | B | C | D | What happened |
|---|---|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ | ∞ | |
| S | 0 | 10 | 3 | ∞ | ∞ | S→A = 10, S→B = 3 |
| B | 0 | **7** | 3 | 11 | 5 | B→A = 3+4 = 7 < 10, B→C = 3+8 = 11, B→D = 3+2 = 5 |
| D | 0 | 7 | 3 | **10** | 5 | D→C = 5+5 = 10 < 11 |
| A | 0 | 7 | 3 | **9** | 5 | A→C = 7+2 = 9 < 10 |
| C | 0 | 7 | 3 | 9 | 5 | nothing to relax |

Shortest distances: **S = 0, A = 7, B = 3, C = 9, D = 5**.
(Shortest path to C: `S → B → A → C` = 3 + 4 + 2 = 9.)

**Q48.** `V = 4`, so we do `V - 1 = 3` passes. Edge order: `A→B 4, A→C 5, B→C -3, C→D 2, D→B 1`.

| Pass | A | B | C | D | What changed |
|---|---|---|---|---|---|
| start | 0 | ∞ | ∞ | ∞ | |
| 1 | 0 | 4 | 1 | 3 | A→B = 4, A→C = 5, then B→C = 4-3 = 1 < 5, C→D = 1+2 = 3. D→B = 3+1 = 4, not < 4 |
| 2 | 0 | 4 | 1 | 3 | no change |
| 3 | 0 | 4 | 1 | 3 | no change |

Shortest distances: **A = 0, B = 4, C = 1, D = 3**.

Extra check: no edge can make any distance smaller, so there is **no negative cycle**. (The
only cycle is `B → C → D → B` = -3 + 2 + 1 = **0**, which is not negative.)

**Q49.**

D0 (weight matrix):
```
      1    2    3
1     0    2    9
2     ∞    0    3
3     1    ∞    0
```

D1 (through 1): `3→2` = `D[3][1] + D[1][2]` = 1 + 2 = **3** < ∞
```
      1    2    3
1     0    2    9
2     ∞    0    3
3     1    3    0
```

D2 (through 1, 2): `1→3` = `D[1][2] + D[2][3]` = 2 + 3 = **5** < 9
```
      1    2    3
1     0    2    5
2     ∞    0    3
3     1    3    0
```

D3 (through 1, 2, 3): `2→1` = `D[2][3] + D[3][1]` = 3 + 1 = **4** < ∞
```
      1    2    3
1     0    2    5
2     4    0    3
3     1    3    0
```

D3 is the final answer. (Checked with the Floyd-Warshall program of topic 49, using this
3 × 3 matrix.)

---

[Back to top](#dsa--unit-6)
