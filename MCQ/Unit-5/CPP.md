# C++ MCQs — Unit 5

Coding/output questions here use **C++** (the language used for coding practice).
For DSA MCQs, code is shown in **C**, matching the exam pattern — see [DSA MCQs](DSA.md).

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run to confirm the answer — nothing here is guessed.

---

**Q1.** Which operator is used in C++ to allocate memory at run time?
(a) `malloc`
(b) `new`
(c) `alloc`
(d) `create`

**Q2.** Memory allocated using `int *p = new int[10];` should be freed using:
(a) `delete p;`
(b) `free(p);`
(c) `delete[] p;`
(d) `remove p;`

**Q3.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
int main() {
    int *p = new int(7);
    *p += 3;
    cout << *p;
    delete p;
    return 0;
}
```
(a) `7`
(b) `3`
(c) A garbage value
(d) `10`

**Q4.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class T {
public:
    T()  { cout << "C"; }
    ~T() { cout << "D"; }
};
int main() {
    T *p = new T[2];
    delete[] p;
    return 0;
}
```
(a) `CCDD`
(b) `CD`
(c) `CDCD`
(d) `CC`

**Q5.** A constructor that allocates memory for its data members using `new` is called a:
(a) Copy constructor
(b) Dynamic constructor
(c) Default constructor
(d) Virtual constructor

**Q6.** What happens when a normal `new` cannot get the memory it asked for?
(a) It returns `NULL`
(b) It returns `0` as the address
(c) It throws an exception of type `std::bad_alloc`
(d) The program waits until memory is free

**Q7.** What is the output of this program?
```cpp
#include <iostream>
#include <new>
using namespace std;
int main() {
    size_t huge = (size_t)-1 / 2;      // far more bytes than any PC has
    char *p = new(nothrow) char[huge];
    if (p == NULL)
        cout << "NULL";
    else
        cout << "OK";
    return 0;
}
```
(a) `OK`
(b) Compiler error
(c) The program stops with a `bad_alloc` exception
(d) `NULL`

**Q8.** A **memory leak** happens when:
(a) Memory taken with `new` is never freed with `delete`
(b) A local variable goes out of scope
(c) A pointer is set to `NULL`
(d) A destructor is called

**Q9.** Which of these is a **self-referential class**?
(a) `class A { A obj; };`
(b) `class A { int *p; };`
(c) `class A { A *next; };`
(d) `class A { static int x; };`

**Q10.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Node {
public:
    int data;
    Node *next;
    Node(int d) { data = d; next = NULL; }
};
int main() {
    Node a(1), b(2), c(3);
    a.next = &b;
    b.next = &c;
    cout << a.next->next->data;
    return 0;
}
```
(a) `1`
(b) `2`
(c) `3`
(d) Compiler error

**Q11.** Function overloading is an example of:
(a) Compile time polymorphism
(b) Run time polymorphism
(c) Late binding
(d) Dynamic binding

**Q12.** Run time polymorphism in C++ is achieved using:
(a) Function overloading
(b) Virtual functions
(c) Operator overloading
(d) Default arguments

**Q13.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Base {
public:
    void show() { cout << "Base"; }
};
class Derived : public Base {
public:
    void show() { cout << "Derived"; }
};
int main() {
    Derived d;
    Base *p = &d;
    p->show();
    return 0;
}
```
(a) `Derived`
(b) `Base`
(c) `BaseDerived`
(d) Compiler error

**Q14.** Late binding is also known as:
(a) Static binding
(b) Early binding
(c) Compile time binding
(d) Dynamic binding

**Q15.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Base {
public:
    virtual void show() { cout << "Base"; }
};
class Derived : public Base {
public:
    void show() { cout << "Derived"; }
};
int main() {
    Derived d;
    Base *p = &d;
    p->show();
    return 0;
}
```
(a) `Base`
(b) `BaseDerived`
(c) Compiler error
(d) `Derived`

**Q16.** Which statement about virtual functions is TRUE?
(a) When called through a base class pointer, the version of the actual object runs
(b) A constructor can be declared virtual
(c) A virtual function must be `static`
(d) A virtual function works only when called directly on an object, not through a pointer

**Q17.** Which is the correct way to declare a **pure virtual function**?
(a) `virtual void f() { }`
(b) `void f() = 0;`
(c) `virtual void f() = 0;`
(d) `virtual void f() = NULL;`

**Q18.** Which statement about an **abstract class** is TRUE?
(a) Its objects cannot be created, but a pointer or reference to it can be made
(b) It cannot have any normal (non-virtual) member function
(c) It cannot have a constructor
(d) All of its functions must be pure virtual

**Q19.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class A {
public:
    virtual void f() = 0;
};
class B : public A {
};
int main() {
    B b;
    cout << "OK";
    return 0;
}
```
(a) `OK`
(b) Nothing is printed
(c) Run time error
(d) Compiler error, because `B` is also abstract

**Q20.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Base {
public:
    virtual ~Base() { cout << "B"; }
};
class Derived : public Base {
public:
    ~Derived() { cout << "D"; }
};
int main() {
    Base *p = new Derived;
    delete p;
    return 0;
}
```
(a) `B`
(b) `DB`
(c) `BD`
(d) `D`

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | b | 11 | a |
| 2 | c | 12 | b |
| 3 | d | 13 | b |
| 4 | a | 14 | d |
| 5 | b | 15 | d |
| 6 | c | 16 | a |
| 7 | d | 17 | c |
| 8 | a | 18 | a |
| 9 | c | 19 | d |
| 10 | c | 20 | b |
