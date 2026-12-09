# C++ MCQs — Unit 6

Coding/output questions here use **C++** (the language used for coding practice).
For DSA MCQs, code is shown in **C**, matching the exam pattern — see [DSA MCQs](DSA.md).

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run to confirm the answer — nothing here is guessed.

---

**Q1.** Which keyword is used to **raise** (report) an exception in C++?
(a) `try`
(b) `catch`
(c) `throw`
(d) `raise`

**Q2.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
int main() {
    try {
        throw 5;
    }
    catch (int x) {
        cout << x * 2;
    }
    return 0;
}
```
(a) `5`
(b) `10`
(c) `25`
(d) Compiler error

**Q3.** If `find(v.begin(), v.end(), x)` does **not** find `x` in the vector `v`, it returns:
(a) `v.end()`
(b) `v.begin()`
(c) `-1`
(d) `0`

**Q4.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
int main() {
    cout << "A";
    try {
        cout << "B";
        throw 1;
        cout << "C";
    }
    catch (int e) {
        cout << "D";
    }
    cout << "E";
    return 0;
}
```
(a) `ABCDE`
(b) `ABE`
(c) `ABCD`
(d) `ABDE`

**Q5.** What happens if an exception is thrown and **no** `catch` block matches its type?
(a) The exception is ignored and the program continues
(b) `terminate()` is called and the program ends abnormally
(c) The compiler gives an error
(d) The `try` block runs again

**Q6.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
int main() {
    try {
        throw 5;
    }
    catch (double d) {
        cout << "double";
    }
    catch (...) {
        cout << "all";
    }
    return 0;
}
```
(a) `double`
(b) `5`
(c) `all`
(d) Nothing is printed

**Q7.** Which statement is used inside a `catch` block to **rethrow** the same exception?
(a) `rethrow;`
(b) `throw again;`
(c) `catch;`
(d) `throw;`

**Q8.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
void f() {
    try {
        throw 3;
    }
    catch (int x) {
        cout << "In f ";
        throw;
    }
}
int main() {
    try {
        f();
    }
    catch (int x) {
        cout << "In main " << x;
    }
    return 0;
}
```
(a) `In f In main 3`
(b) `In main 3`
(c) `In f`
(d) `In f In main 0`

**Q9.** Which statement about `catch(...)` is TRUE?
(a) It catches only `int` exceptions
(b) It must be the first catch block
(c) It catches an exception of any type, and it must be the last catch block
(d) It can be written only inside a function, not in `main()`

**Q10.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Base { };
class Derived : public Base { };
int main() {
    try {
        throw Derived();
    }
    catch (Base &b) {
        cout << "Base";
    }
    catch (Derived &d) {
        cout << "Derived";
    }
    return 0;
}
```
(a) `Derived`
(b) `Base`
(c) `BaseDerived`
(d) Compiler error

**Q11.** Which is the correct way to start a function template?
(a) `template <class T>`
(b) `template (class T)`
(c) `class template <T>`
(d) `template [T]`

**Q12.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
template <class T>
T getMax(T a, T b) {
    return (a > b) ? a : b;
}
int main() {
    cout << getMax<int>(3.7, 2.9);
    return 0;
}
```
(a) `3.7`
(b) `2.9`
(c) `3`
(d) Compiler error

**Q13.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
template <class T>
void show(T x) { cout << "T"; }
void show(int x) { cout << "N"; }
int main() {
    show(5);
    show(5.0);
    show('c');
    return 0;
}
```
(a) `TTT`
(b) `NNN`
(c) `NTN`
(d) `NTT`

**Q14.** For a class template `template <class T> class Box`, which line correctly creates an
object that stores an `int`?
(a) `Box b<int>(5);`
(b) `Box<int> b(5);`
(c) `template Box b(5);`
(d) `Box(int) b(5);`

**Q15.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
template <class T>
class Pair {
    T a, b;
public:
    Pair(T x, T y) : a(x), b(y) { }
    T sum() { return a + b; }
};
int main() {
    Pair<int> p(5, 7);
    Pair<double> q(1.5, 2.5);
    cout << p.sum() << " " << q.sum();
    return 0;
}
```
(a) `12 4`
(b) `12 4.0`
(c) `57 1.52.5`
(d) Compiler error

**Q16.** In `template <class T> class Derived : public Base<T>`, how should a member function of
`Derived` use the protected member `data` of `Base<T>`?
(a) Simply as `data` — no change is needed
(b) As `Base::data`
(c) As `this->data`
(d) As `super.data`

**Q17.** What is the output of this program?
```cpp
#include <iostream>
#include <vector>
using namespace std;
int main() {
    vector<int> v;
    v.push_back(1);
    v.push_back(2);
    v.push_back(3);
    v.pop_back();
    v.push_back(4);
    cout << v.size() << " " << v.back();
    return 0;
}
```
(a) `4 4`
(b) `3 3`
(c) `2 4`
(d) `3 4`

**Q18.** Which of these is **NOT** one of the three main parts of the STL?
(a) Containers
(b) Algorithms
(c) Iterators
(d) Constructors

**Q19.** What is the output of this program?
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;
int main() {
    vector<int> v = {4, 1, 3, 2};
    sort(v.begin(), v.end());
    v.insert(v.begin() + 1, 9);
    for (int x : v)
        cout << x << " ";
    return 0;
}
```
(a) `4 9 1 3 2`
(b) `1 9 2 3 4`
(c) `9 1 2 3 4`
(d) `1 2 9 3 4`

**Q20.** What is the output of this program?
```cpp
#include <iostream>
#include <list>
using namespace std;
int main() {
    list<int> l;
    l.push_back(1);
    l.push_front(2);
    l.push_back(3);
    l.push_front(4);
    for (list<int>::iterator it = l.begin(); it != l.end(); ++it)
        cout << *it << " ";
    return 0;
}
```
(a) `4 2 1 3`
(b) `1 2 3 4`
(c) `2 4 1 3`
(d) `3 1 2 4`

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | c | 11 | a |
| 2 | b | 12 | c |
| 3 | a | 13 | d |
| 4 | d | 14 | b |
| 5 | b | 15 | a |
| 6 | c | 16 | c |
| 7 | d | 17 | d |
| 8 | a | 18 | d |
| 9 | c | 19 | b |
| 10 | b | 20 | a |
