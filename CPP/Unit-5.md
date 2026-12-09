# C++ — Unit 5

Simple notes for all Unit 5 topics.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**

```bash
g++ program.cpp -o program
./program
```

**Note:** topics 48 to 52 use **inheritance** (`class Dog : public Animal`) — a derived class
gets everything from its base class. Inheritance is covered in Unit 4. Here we only need the basic
idea: a **base class pointer can hold the address of a derived class object**.

### Topics

44. [Dynamic memory allocation using new and delete](#44-dynamic-memory-allocation-using-new-and-delete)
45. [Dynamic constructors](#45-dynamic-constructors)
46. [Memory leak and allocation failures](#46-memory-leak-and-allocation-failures)
47. [Introduction to self-referential class](#47-introduction-to-self-referential-class)
48. [Compile time and run time polymorphism](#48-compile-time-and-run-time-polymorphism)
49. [Early binding and late binding](#49-early-binding-and-late-binding)
50. [Virtual functions](#50-virtual-functions)
51. [Pure virtual functions, abstract class and concrete class](#51-pure-virtual-functions-abstract-class-and-concrete-class)
52. [Virtual destructors](#52-virtual-destructors)

---

## 44. Dynamic memory allocation using new and delete

**What it is**

Normal variables get their memory when the program is **compiled** — their size is fixed. For
example, `int a[100];` always takes 100 ints, even if you need only 5.

**Dynamic memory allocation** means taking memory **while the program is running** (at run time),
exactly as much as needed, and giving it back when the work is done.

| Static (normal) memory                 | Dynamic memory                                  |
| -------------------------------------- | ----------------------------------------------- |
| Size fixed at compile time             | Size can be decided at run time                 |
| Stored on the **stack**                | Stored on the **heap** (free store)             |
| Freed automatically at the end of `}`  | Must be freed **by you** using `delete`         |
| Accessed by its name                   | Accessed only through a **pointer**             |

```
   STACK                         HEAP
+---------+                  +---------+
| p  ----------------------> |   25    |    int *p = new int(25);
+---------+                  +---------+
(p is a normal variable)     (memory taken by new)
```

**The `new` operator** takes memory from the heap and returns its **address**.
**The `delete` operator** gives that memory back.

| What you need       | Allocate                       | Free             |
| ------------------- | ------------------------------ | ---------------- |
| One value           | `int *p = new int;`            | `delete p;`      |
| One value with a starting value | `int *p = new int(50);` | `delete p;`  |
| An array            | `int *a = new int[n];`         | `delete[] a;`    |
| One object          | `Student *s = new Student(1, "Aman");` | `delete s;` |
| Array of objects    | `Dot *d = new Dot[3];`         | `delete[] d;`    |

**Rules to remember**

- Memory from `new` → free with `delete`. Memory from `new[]` → free with `delete[]`. Never mix.
- `new` with an object **calls the constructor**; `delete` **calls the destructor**.
  (`malloc()`/`free()` of C do **not** call them — this is the big advantage of `new`/`delete`.)
- `new` already returns the correct pointer type — no typecast needed (unlike `malloc`).
- For an array of objects, the class needs a **default constructor**.
- After `delete p;`, the pointer still holds the old address (a **dangling pointer**, Unit 2,
  topic 14). Set it to `NULL` after deleting. `delete` on a `NULL` pointer is safe — it does nothing.

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

class Student {
    int roll;
    string name;
public:
    Student(int r, string n) {
        roll = r;
        name = n;
        cout << "Constructor: " << name << endl;
    }
    void show() { cout << "Roll " << roll << ", " << name << endl; }
    ~Student() { cout << "Destructor : " << name << endl; }
};

class Dot {
public:
    Dot()  { cout << "Dot made  "; }
    ~Dot() { cout << "Dot gone  "; }
};

int main() {
    // 1. SINGLE VALUE
    int *p = new int;              // memory for one int (value is garbage)
    *p = 25;
    int *q = new int(50);          // memory for one int, value set to 50
    cout << "*p = " << *p << ", *q = " << *q << endl;
    delete p;                      // single value -> delete
    delete q;

    // 2. ARRAY - size can be decided at RUN TIME
    int n = 5;
    int *arr = new int[n];         // memory for n ints
    for (int i = 0; i < n; i++)
        arr[i] = (i + 1) * 10;
    cout << "Array: ";
    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";
    cout << endl;
    delete[] arr;                  // array -> delete[]
    arr = NULL;                    // good habit: no dangling pointer

    // 3. ONE OBJECT
    Student *s = new Student(1, "Aman");   // constructor runs
    s->show();                             // use -> with a pointer
    delete s;                              // destructor runs

    // 4. ARRAY OF OBJECTS - default constructor runs for each one
    Dot *d = new Dot[3];
    cout << endl;
    delete[] d;                            // destructor runs for each one
    cout << endl;
    return 0;
}
```

**Output**

```
*p = 25, *q = 50
Array: 10 20 30 40 50
Constructor: Aman
Roll 1, Aman
Destructor : Aman
Dot made  Dot made  Dot made
Dot gone  Dot gone  Dot gone
```

**Practice question**

**Q44.** Write a program that creates a dynamic array of `n` integers (take `n = 5`) using `new`,
stores 5 values in it, prints their sum and the largest value, and then frees the memory.

---

## 45. Dynamic constructors

**What it is**

A **dynamic constructor** is a constructor that **allocates memory using `new`** while creating
the object. So each object gets **exactly as much memory as it needs**, decided at run time.

```cpp
MyString(const char *s) {
    len = strlen(s);
    str = new char[len + 1];    // memory taken inside the constructor
    strcpy(str, s);
}
```

```
MyString s1("Hello ");               MyString s2("World");
+-----------+                        +-----------+
| str  ------> [H|e|l|l|o| |\0]      | str  ------> [W|o|r|l|d|\0]
| len = 6   |   (7 bytes)            | len = 5   |   (6 bytes)
+-----------+                        +-----------+
```

**Points to remember**

- The class has a **pointer** data member. The constructor makes it point to new heap memory.
- The **destructor** must free that memory with `delete` / `delete[]` — otherwise memory leaks.
- Different objects can get **different sizes** of memory (`Marks a(3), b(5);`).
- Since the class has a pointer member, it also needs a **deep copy** copy constructor if objects
  are copied (Unit 3, topic 28).

**Program**

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class MyString {
    char *str;                            // pointer member
    int len;
public:
    MyString() {                          // empty string
        len = 0;
        str = new char[1];
        str[0] = '\0';
    }
    MyString(const char *s) {             // DYNAMIC CONSTRUCTOR
        len = strlen(s);
        str = new char[len + 1];          // exact memory needed (+1 for '\0')
        strcpy(str, s);
        cout << "Allocated " << len + 1 << " bytes for \"" << str << "\"" << endl;
    }
    void join(const MyString &a, const MyString &b) {
        delete[] str;                     // free old memory
        len = a.len + b.len;
        str = new char[len + 1];          // new memory of the joined size
        strcpy(str, a.str);
        strcat(str, b.str);
    }
    void show() { cout << str << " (length " << len << ")" << endl; }
    ~MyString() {
        delete[] str;                     // free what the constructor took
    }
};

class Marks {
    int *m;
    int n;
public:
    Marks(int count) {                    // DYNAMIC CONSTRUCTOR - array size from user
        n = count;
        m = new int[n];
        for (int i = 0; i < n; i++)
            m[i] = (i + 1) * 10;
    }
    void show() {
        for (int i = 0; i < n; i++)
            cout << m[i] << " ";
        cout << endl;
    }
    ~Marks() { delete[] m; }
};

int main() {
    MyString s1("Hello ");
    MyString s2("World");
    MyString s3;
    s3.join(s1, s2);
    cout << "s1 = "; s1.show();
    cout << "s2 = "; s2.show();
    cout << "s3 = "; s3.show();

    Marks a(3), b(5);                     // each object gets a different-size array
    cout << "a: "; a.show();
    cout << "b: "; b.show();
    return 0;
}
```

**Output**

```
Allocated 7 bytes for "Hello "
Allocated 6 bytes for "World"
s1 = Hello  (length 6)
s2 = World (length 5)
s3 = Hello World (length 11)
a: 10 20 30
b: 10 20 30 40 50
```

(`"Hello "` has a space at the end, so its length is 6 and it needs 7 bytes with `'\0'`.)

**Practice question**

**Q45.** What is a dynamic constructor? Write a class `Vector` whose constructor takes the size
`n` and creates an `int` array of that size using `new`. Add a function to set a value, a function
to print the array, and a destructor that frees the memory.

---

## 46. Memory leak and allocation failures

**What it is**

**Memory leak** — memory taken with `new` that is **never given back** with `delete`. Once the
pointer to it is lost, nobody can use that memory or free it. It stays "taken" until the program
ends.

```cpp
void leaky() {
    int *p = new int[1000];    // memory taken
}                              // p is destroyed here, but the 1000 ints are NOT -> leak
```

```
Before the function ends:          After the function ends:
p ---> [ 1000 ints ]               ??? ---> [ 1000 ints ]   (no pointer left = lost memory)
```

A small leak does not matter much, but a leak **inside a loop** or in a program that runs for days
(a server, a game) slowly eats all the memory and the program becomes slow or crashes.

**Common reasons for a memory leak**

| Reason                                           | Fix                                          |
| ------------------------------------------------ | -------------------------------------------- |
| Forgetting `delete`                              | Every `new` needs one `delete`               |
| Pointer gets a new address before `delete`       | `delete` the old memory first                |
| Using `delete` instead of `delete[]` for arrays  | Match `new[]` with `delete[]`                |
| Class takes memory but has no destructor         | Free the memory in the destructor            |
| Base class destructor is not virtual             | Make it `virtual` (topic 52)                 |

**Allocation failure** — `new` can **fail** if there is not enough memory. C++ gives two ways
to handle this (header `<new>`):

| Way                     | What happens when memory is not available               | How to check                    |
| ----------------------- | ------------------------------------------------------- | ------------------------------- |
| Normal `new`            | **throws** an exception of type `std::bad_alloc`        | `try { ... } catch (bad_alloc &e)` |
| `new(nothrow)`          | does **not** throw — just **returns `NULL`**            | `if (p == NULL)`                |

**Note:** in C++, normal `new` **never** returns `NULL`. So checking `if (p == NULL)` after a
normal `new` is useless — use `try`/`catch`. If the exception is not caught, the program stops.

**Program**

```cpp
#include <iostream>
#include <new>                 // for bad_alloc and nothrow
using namespace std;

class Item {
public:
    static int alive;          // how many Item objects are in memory now
    Item()  { alive++; }
    ~Item() { alive--; }
};
int Item::alive = 0;

void leaky() {
    Item *p = new Item;        // memory taken...
}                              // ...p is gone, but the Item is NOT deleted -> LEAK

void safe() {
    Item *p = new Item;
    delete p;                  // memory given back
}

int main() {
    // 1. MEMORY LEAK
    for (int i = 0; i < 3; i++) leaky();
    cout << "After 3 calls to leaky(): alive = " << Item::alive << endl;
    for (int i = 0; i < 3; i++) safe();
    cout << "After 3 calls to safe() : alive = " << Item::alive << endl;

    // 2. ALLOCATION FAILURE - normal new throws bad_alloc
    size_t huge = (size_t)-1 / 2;      // a HUGE number of bytes, more than any PC has
    try {
        char *big = new char[huge];
        cout << "Got the memory" << endl;
        delete[] big;
    }
    catch (bad_alloc &e) {
        cout << "new failed: bad_alloc caught" << endl;
    }

    // 3. ALLOCATION FAILURE - new(nothrow) returns NULL instead
    char *big2 = new(nothrow) char[huge];
    if (big2 == NULL)
        cout << "new(nothrow) failed: pointer is NULL" << endl;
    else
        delete[] big2;

    cout << "Program continues normally" << endl;
    return 0;
}
```

**Output**

```
After 3 calls to leaky(): alive = 3
After 3 calls to safe() : alive = 3
new failed: bad_alloc caught
new(nothrow) failed: pointer is NULL
Program continues normally
```

The 3 objects made by `leaky()` are still alive — they were never deleted (leak). `safe()` makes
and deletes its objects, so the count does not grow. (`(size_t)-1` is the biggest number a
`size_t` can hold, so half of it is far more memory than any computer has — `new` must fail.)

**Practice question**

**Q46.** What is a memory leak? Write any three reasons for it. What are the two ways in which
`new` can report that memory is not available?

---

## 47. Introduction to self-referential class

**What it is**

A **self-referential class** is a class that has a **pointer to an object of its own class** as a
data member.

```cpp
class Node {
public:
    int data;
    Node *next;      // pointer to another Node -> "refers to itself"
};
```

**Why a pointer and not an object?** If `Node` had a member `Node n;`, that member would again
contain a `Node`, which contains a `Node`... forever — the size can never be found, so it is a
**compile error**. A **pointer** has a fixed size (4 or 8 bytes), so `Node *next;` is fine.

**Why is it useful?** Objects can be **linked together like a chain**. This is the base of
**linked lists, trees, stacks, queues and graphs** (studied in DSA). Each node is usually made
with `new`, so the chain can grow and shrink at run time.

```
 first
   |
   v
+----+----+     +----+----+     +----+------+
| 10 |  ------> | 20 |  ------> | 30 | NULL |
+----+----+     +----+----+     +----+------+
 data next       data next       data next
```

`NULL` in the last `next` marks the **end** of the chain.

**Program**

```cpp
#include <iostream>
using namespace std;

class Node {
public:
    int data;
    Node *next;                    // pointer to an object of the SAME class
    Node(int d) {
        data = d;
        next = NULL;               // no next node yet
    }
};

int main() {
    // create 3 nodes dynamically
    Node *first  = new Node(10);
    Node *second = new Node(20);
    Node *third  = new Node(30);

    // link them: 10 -> 20 -> 30 -> NULL
    first->next  = second;
    second->next = third;

    // walk through the chain using the next pointers
    cout << "List: ";
    Node *temp = first;
    while (temp != NULL) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL" << endl;

    cout << "first->next->data       = " << first->next->data << endl;
    cout << "first->next->next->data = " << first->next->next->data << endl;

    // free all nodes one by one
    int count = 0;
    while (first != NULL) {
        Node *t = first;
        first = first->next;       // move ahead BEFORE deleting
        delete t;
        count++;
    }
    cout << count << " nodes deleted" << endl;
    return 0;
}
```

**Output**

```
List: 10 -> 20 -> 30 -> NULL
first->next->data       = 20
first->next->next->data = 30
3 nodes deleted
```

**Practice question**

**Q47.** Write a self-referential class `Node`. Using a loop and `new`, build a chain of 4 nodes
with values 5, 10, 15, 20. Print all values and their sum, and then delete all the nodes.

---

## 48. Compile time and run time polymorphism

**What it is**

**Polymorphism** = "poly" (many) + "morph" (forms) = **one name, many forms**. The same function
name (or operator) does different work in different situations.

Example from real life: the word "open" — open a door, open a book, open a file. Same word,
different action.

```
                     Polymorphism
                          |
         +----------------+----------------+
         |                                 |
  Compile time                        Run time
  (static / early binding)            (dynamic / late binding)
         |                                 |
   +-----+------+                   Virtual functions
   |            |                   (function overriding)
Function     Operator
overloading  overloading
```

| Compile time polymorphism                          | Run time polymorphism                                   |
| -------------------------------------------------- | ------------------------------------------------------- |
| Which function to call is decided by the **compiler** | Decided **while the program runs**                  |
| Done by function overloading, operator overloading | Done by **virtual functions** (overriding)              |
| Functions have the same name but **different parameters** | Functions have the **same name and same parameters** (in base and derived class) |
| Inheritance not needed                             | Needs **inheritance** + base class pointer/reference    |
| Also called **static** / **early binding**         | Also called **dynamic** / **late binding**              |
| Faster (no decision at run time)                   | A little slower, but more **flexible**                  |

**Overloading vs overriding** — **overloading** = same name, different parameter list, usually in
the same class. **Overriding** = a derived class writes its own version of a base class function
with the **same name and same parameters**.

**Program**

```cpp
#include <iostream>
using namespace std;

// ---------- COMPILE TIME POLYMORPHISM ----------
class Calc {
public:
    int add(int a, int b)          { return a + b; }        // function overloading
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c)   { return a + b + c; }
};

class Money {
    int rs;
public:
    Money(int r) { rs = r; }
    Money operator+(Money m) { return Money(rs + m.rs); }  // operator overloading
    void show() { cout << "Rs " << rs << endl; }
};

// ---------- RUN TIME POLYMORPHISM ----------
class Animal {
public:
    virtual void sound() { cout << "Some sound" << endl; }
};
class Dog : public Animal {
public:
    void sound() { cout << "Dog: Bark" << endl; }           // overriding
};
class Cat : public Animal {
public:
    void sound() { cout << "Cat: Meow" << endl; }
};

int main() {
    cout << "--- Compile time ---" << endl;
    Calc c;
    cout << c.add(2, 3) << endl;          // compiler picks add(int, int)
    cout << c.add(2.5, 1.5) << endl;      // compiler picks add(double, double)
    cout << c.add(1, 2, 3) << endl;       // compiler picks add(int, int, int)
    Money m1(100), m2(50);
    Money m3 = m1 + m2;
    m3.show();

    cout << "--- Run time ---" << endl;
    Animal *p;
    Dog d;
    Cat ct;
    p = &d;
    p->sound();                           // decided while running: Dog
    p = &ct;
    p->sound();                           // same line of code, now Cat
    return 0;
}
```

**Output**

```
--- Compile time ---
5
4
6
Rs 150
--- Run time ---
Dog: Bark
Cat: Meow
```

**Practice question**

**Q48.** Write any four differences between compile time polymorphism and run time polymorphism.
Also, what is the difference between function overloading and function overriding?

---

## 49. Early binding and late binding

**What it is**

**Binding** means **connecting a function call to the actual function body** that will run.

- **Early binding** (static binding) — the connection is made by the **compiler**, at compile time.
  Normal function calls, overloaded functions and overloaded operators use early binding.
- **Late binding** (dynamic binding) — the connection is made **at run time**, by looking at the
  **actual object**. This happens only for **virtual** functions called through a **base class
  pointer or reference**.

**The problem: base pointer to a derived object (without `virtual`)**

A base class pointer can hold the address of a derived class object:

```cpp
Derived d;
Base *bp = &d;      // allowed - a Derived IS a Base
bp->show();         // which show() runs?
```

If `show()` is **not virtual**, the compiler only looks at the **type of the pointer** (`Base*`),
so it **always calls `Base::show()`** — even though the object is a `Derived`. This is early
binding, and usually it is **not** what we want.

If `show()` is **virtual**, the call is decided at run time by the **type of the object**
(`Derived`), so `Derived::show()` runs. This is late binding.

| Call through base pointer `bp->f()`  | `f()` NOT virtual           | `f()` is virtual              |
| ------------------------------------ | --------------------------- | ----------------------------- |
| Binding                              | Early (compile time)        | Late (run time)               |
| Decided by                           | **Pointer** type (`Base*`)  | **Object** type (`Derived`)   |
| Function that runs                   | `Base::f()`                 | `Derived::f()`                |

(Calling through the object itself, like `d.show()`, always uses the object's own class — no
confusion there.)

**Program**

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    void show()          { cout << "Base show()" << endl; }      // NOT virtual
    virtual void print() { cout << "Base print()" << endl; }     // virtual
};

class Derived : public Base {
public:
    void show()  { cout << "Derived show()" << endl; }
    void print() { cout << "Derived print()" << endl; }
};

int main() {
    Derived d;
    Base *bp = &d;           // base class pointer holds a derived object

    cout << "Using object d directly:" << endl;
    d.show();
    d.print();

    cout << "Using base pointer bp:" << endl;
    bp->show();              // EARLY binding: decided by pointer type (Base)
    bp->print();             // LATE binding: decided by object type (Derived)

    Base &br = d;            // a base REFERENCE works the same way
    cout << "Using base reference br:" << endl;
    br.show();
    br.print();
    return 0;
}
```

**Output**

```
Using object d directly:
Derived show()
Derived print()
Using base pointer bp:
Base show()
Derived print()
Using base reference br:
Base show()
Derived print()
```

**Practice question**

**Q49.** What is the output of the following program? Explain why.

```cpp
#include <iostream>
using namespace std;

class A {
public:
    void f()         { cout << "A::f "; }
    virtual void g() { cout << "A::g "; }
};
class B : public A {
public:
    void f() { cout << "B::f "; }
    void g() { cout << "B::g "; }
};

int main() {
    B b;
    A *p = &b;
    p->f();
    p->g();
    b.f();
    return 0;
}
```

---

## 50. Virtual functions

**What it is**

A **virtual function** is a member function of the **base class** that is declared with the
keyword **`virtual`** and is **redefined (overridden)** in the derived class. When it is called
through a base class pointer or reference, the version of the **actual object** runs (late
binding).

```cpp
class Employee {
public:
    virtual double salary() { return 20000; }    // virtual function
};
```

**Why do we need it?** We can keep **many different objects** (Manager, Intern, ...) in one array
of **base pointers** and call the same function in one loop — each object automatically runs
**its own** version. New classes can be added later without changing the loop.

**How does it work? (the vtable idea, in simple words)**

- For every class that has a virtual function, the compiler makes a hidden table called the
  **vtable** (virtual table). It holds the **addresses of the virtual functions** of that class.
- Every object of such a class gets a hidden pointer called the **vptr**, which points to its
  class's vtable.
- On `p->salary()`, the program follows `p` → object → **vptr** → **vtable** → finds the correct
  `salary()` and calls it. This lookup happens at **run time**.

```
staff[1] ---> Manager object          Manager's vtable
              +--------------+        +----------------------------+
              | vptr  ------------->  | salary -> Manager::salary  |
              | name = Neha  |        | role   -> Manager::role    |
              +--------------+        +----------------------------+

staff[2] ---> Intern object           Intern's vtable
              +--------------+        +----------------------------+
              | vptr  ------------->  | salary -> Intern::salary   |
              | name = Karan |        | role   -> Employee::role   |  (not overridden)
              +--------------+        +----------------------------+
```

(Because of the hidden `vptr`, an object of a class with virtual functions is a little bigger.)

**Rules of virtual functions**

1. Declared with `virtual` in the **base** class. In the derived class, writing `virtual` again is
   optional — the function stays virtual.
2. The derived version must have the **same name, same parameters and same return type**.
3. Late binding happens only through a **pointer or reference** of the base class.
4. A virtual function **cannot be `static`**, and it cannot be a friend function.
5. If the derived class does not override it, the **base version** is used.
6. **Constructors cannot be virtual**, but **destructors can** (and often should — topic 52).

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

class Employee {
protected:
    string name;
public:
    Employee(string n) { name = n; }
    virtual double salary() { return 20000; }               // VIRTUAL FUNCTION
    virtual void role()     { cout << "Employee"; }
    virtual ~Employee() { }                                  // see topic 52
    void details() {                                         // normal function
        cout << name << " - ";
        role();                                              // virtual call inside
        cout << " - Rs " << salary() << endl;
    }
};

class Manager : public Employee {
public:
    Manager(string n) : Employee(n) { }
    double salary() { return 80000; }                        // overrides
    void role()     { cout << "Manager"; }
};

class Intern : public Employee {
public:
    Intern(string n) : Employee(n) { }
    double salary() { return 10000; }                        // overrides
    // role() not overridden -> Employee::role() is used
};

int main() {
    Employee *staff[3];                    // array of BASE pointers
    staff[0] = new Employee("Ravi");
    staff[1] = new Manager("Neha");
    staff[2] = new Intern("Karan");

    double total = 0;
    for (int i = 0; i < 3; i++) {
        staff[i]->details();               // one loop, correct version for each object
        total += staff[i]->salary();
    }
    cout << "Total salary = Rs " << total << endl;

    for (int i = 0; i < 3; i++)
        delete staff[i];
    return 0;
}
```

**Output**

```
Ravi - Employee - Rs 20000
Neha - Manager - Rs 80000
Karan - Employee - Rs 10000
Total salary = Rs 110000
```

Karan is an `Intern`: `salary()` gives 10000 (overridden), but `role()` prints `Employee` because
`Intern` did not override it. Also see that `details()` is a normal function, but the virtual
calls **inside** it still go to the correct class.

**Practice question**

**Q50.** Write a class `Vehicle` with a virtual function `wheels()`. Derive `Car` (4 wheels) and
`Bike` (2 wheels) that override it. Store a `Car`, a `Bike` and a `Vehicle` in an array of
`Vehicle*` and call `wheels()` for each one in a loop.

---

## 51. Pure virtual functions, abstract class and concrete class

**What it is**

Sometimes a base class function **has no sensible body**. Example: what is the area of a general
"Shape"? We cannot say — only a Circle or a Rectangle knows its area. So we make it a
**pure virtual function**:

```cpp
virtual double area() = 0;      // "= 0" means: no body here, derived classes MUST give one
```

A **pure virtual function** is a virtual function with **no body** in the base class, written
with **`= 0`**.

**Abstract class** — a class that has **at least one pure virtual function**.

- You **cannot create an object** of it: `Shape s;` → **compile error**.
- You **can** create a **pointer or reference** to it: `Shape *p;` — used for run time
  polymorphism.
- It can still have data members, a constructor and normal functions.
- It is made only to be a **base class** — it gives a common "plan" (interface) that all derived
  classes must follow.

**Concrete class** — a class that is **not abstract**: it gives a body to **all** pure virtual
functions it got. Objects of it **can** be created. `Circle` and `Rectangle` below are concrete.

**Important:** if a derived class does **not** override a pure virtual function, the derived
class **also becomes abstract**, and its objects cannot be created either.

| Abstract class                                   | Concrete class                                 |
| ------------------------------------------------ | ---------------------------------------------- |
| Has at least one pure virtual function           | Has no pure virtual function left              |
| Objects **cannot** be created                    | Objects **can** be created                     |
| Pointer / reference **can** be created           | Pointer / reference can be created             |
| Used as a base class (a common plan)             | Used to make real objects                      |
| Example: `Shape`                                 | Example: `Circle`, `Rectangle`                 |

```
              Shape  (abstract)
          virtual double area() = 0;
                 /          \
                /            \
        Circle (concrete)   Rectangle (concrete)
        area() = 3.14*r*r   area() = l*w
```

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

class Shape {                                  // ABSTRACT CLASS
protected:
    string name;
public:
    Shape(string n) { name = n; }
    virtual double area() = 0;                 // PURE VIRTUAL FUNCTION
    void show() {                              // normal function is allowed too
        cout << name << " area = " << area() << endl;
    }
    virtual ~Shape() { }
};

class Circle : public Shape {                  // CONCRETE CLASS
    double r;
public:
    Circle(double radius) : Shape("Circle") { r = radius; }
    double area() { return 3.14 * r * r; }     // body given here
};

class Rectangle : public Shape {               // CONCRETE CLASS
    double l, w;
public:
    Rectangle(double a, double b) : Shape("Rectangle") { l = a; w = b; }
    double area() { return l * w; }
};

int main() {
    // Shape s("Test");     // ERROR: cannot create an object of an abstract class

    Shape *p;                                  // but a POINTER to it is allowed
    Circle c(2);
    Rectangle r(4, 5);

    p = &c;
    p->show();
    p = &r;
    p->show();

    Shape &ref = r;                            // a reference is allowed too
    cout << "Using reference: " << ref.area() << endl;
    return 0;
}
```

**Output**

```
Circle area = 12.56
Rectangle area = 20
Using reference: 20
```

If you remove the `//` before `Shape s("Test");`, the program does not compile. g++ says:
`cannot declare variable 's' to be of abstract type 'Shape'`.

**Practice question**

**Q51.** What is the difference between an abstract class and a concrete class? Write an abstract
class `Account` with a `balance` and a pure virtual function `interest()`. Derive `Savings` (4%
interest) and `FixedDeposit` (7% interest) and print the interest on Rs 10000 for both, using
base class pointers.

---

## 52. Virtual destructors

**What it is**

When a derived object is created with `new` and deleted **through a base class pointer**:

```cpp
Base *p = new Derived;
delete p;
```

**Without a virtual destructor** — `delete p` uses **early binding**. It looks only at the
pointer type (`Base*`), so normally **only `~Base()` runs**. `~Derived()` is **skipped**, so any
memory the derived class took with `new` is **never freed → memory leak**. (Officially, the C++
standard says this case is **undefined behaviour** — anything can happen. So never do it.)

**With a virtual destructor** — write `virtual` before the base class destructor:

```cpp
virtual ~Base() { ... }
```

Now `delete p` uses **late binding**: it sees the object is really a `Derived`, so it calls
**`~Derived()` first, and then `~Base()`** — the correct order, and everything is freed.

```
Without virtual ~Base():            With virtual ~Base():
delete p  ->  ~Base()  only         delete p  ->  ~Derived()  ->  ~Base()
              (Derived part leaks)                 (everything freed)
```

**When should a destructor be virtual?** **Whenever the class has any virtual function** (it is
meant to be used as a base class), or whenever derived objects may be deleted through a base
pointer. Simple rule: **a base class with a virtual function should also have a virtual
destructor.** (g++ even gives a warning with `-Wall` when you delete such an object without one.)

**Virtual constructor?** Not allowed. When a constructor runs, the object is not fully built
yet (the vptr is not ready), and to create an object you must already know its exact class.
So there is **no virtual constructor** in C++ — only the destructor can be virtual.

A destructor can also be **pure virtual** (`virtual ~Base() = 0;`), but it **must still be given
a body** outside the class, because it is always called when a derived object is destroyed.

**Program**

```cpp
#include <iostream>
using namespace std;

class Base {
public:
    Base() { cout << "Base constructor" << endl; }
    virtual ~Base() {                              // VIRTUAL DESTRUCTOR
        cout << "Base destructor" << endl;
    }
};

class Derived : public Base {
    int *data;
public:
    Derived() {
        data = new int[100];                       // derived class takes memory
        cout << "Derived constructor (100 ints taken)" << endl;
    }
    ~Derived() {
        delete[] data;                             // and frees it here
        cout << "Derived destructor (100 ints freed)" << endl;
    }
};

int main() {
    Base *p = new Derived;     // base pointer -> derived object
    cout << "--- deleting through base pointer ---" << endl;
    delete p;                  // because ~Base() is virtual, BOTH run
    return 0;
}
```

**Output**

```
Base constructor
Derived constructor (100 ints taken)
--- deleting through base pointer ---
Derived destructor (100 ints freed)
Base destructor
```

Constructors run **base first, then derived**; destructors run in the **reverse** order —
**derived first, then base**. If you remove the word `virtual` from `~Base()`, the line
`Derived destructor (100 ints freed)` is normally **not** printed, and the 100 ints leak.

**Practice question**

**Q52.** Why do we need a virtual destructor? What happens when a derived class object is deleted
through a base class pointer if the base class destructor is not virtual? Why can a constructor
not be virtual?

---

---

# Answers

**Q44.**

```cpp
#include <iostream>
using namespace std;

int main() {
    int n = 5;                           // size decided at run time
    int *arr = new int[n];               // dynamic array

    int values[5] = {12, 45, 7, 30, 21};
    for (int i = 0; i < n; i++)
        arr[i] = values[i];

    int sum = 0, largest = arr[0];
    for (int i = 0; i < n; i++) {
        sum += arr[i];
        if (arr[i] > largest)
            largest = arr[i];
    }
    cout << "Sum     = " << sum << endl;
    cout << "Largest = " << largest << endl;

    delete[] arr;                        // array -> delete[]
    arr = NULL;
    return 0;
}
```

Output:

```
Sum     = 115
Largest = 45
```

(In a real program you can read `n` with `cin >> n;` — that is the whole point of `new`: the size
is known only at run time.)

**Q45.** A **dynamic constructor** is a constructor that allocates memory with `new` while the
object is being created, so every object gets exactly as much memory as it needs (decided at run
time). The memory must be freed in the destructor.

```cpp
#include <iostream>
using namespace std;

class Vector {
    int *v;
    int size;
public:
    Vector(int n) {                  // dynamic constructor
        size = n;
        v = new int[size];
        for (int i = 0; i < size; i++)
            v[i] = 0;
    }
    void set(int i, int value) { v[i] = value; }
    void show() {
        cout << "[ ";
        for (int i = 0; i < size; i++)
            cout << v[i] << " ";
        cout << "]" << endl;
    }
    ~Vector() {
        delete[] v;
        cout << "Memory of " << size << " ints freed" << endl;
    }
};

int main() {
    Vector a(3), b(6);
    a.set(0, 7);
    a.set(2, 9);
    for (int i = 0; i < 6; i++)
        b.set(i, i * i);
    cout << "a = "; a.show();
    cout << "b = "; b.show();
    return 0;
}
```

Output:

```
a = [ 7 0 9 ]
b = [ 0 1 4 9 16 25 ]
Memory of 6 ints freed
Memory of 3 ints freed
```

(`b` is destroyed first because objects are destroyed in reverse order.)

**Q46.** A **memory leak** happens when memory taken with `new` is never given back with
`delete`. When the pointer to it is lost, that memory cannot be used or freed until the program
ends. In long-running programs, leaks slowly use up all the memory.

Reasons (any three):

1. Forgetting to write `delete` for memory taken with `new`.
2. Giving the pointer a new address before deleting the old memory (the old address is lost).
3. A class takes memory in its constructor but has no destructor to free it.
4. Using `delete` instead of `delete[]` for an array.
5. Deleting a derived object through a base pointer when the base destructor is not virtual.

Two ways `new` reports failure:

1. **Normal `new`** throws an exception of type **`std::bad_alloc`** — catch it with
   `try { ... } catch (bad_alloc &e) { ... }`.
2. **`new(nothrow)`** does not throw; it **returns `NULL`** — check with `if (p == NULL)`.

**Q47.**

```cpp
#include <iostream>
using namespace std;

class Node {
public:
    int data;
    Node *next;                       // self-referential pointer
    Node(int d) { data = d; next = NULL; }
};

int main() {
    Node *head = NULL, *tail = NULL;
    for (int i = 1; i <= 4; i++) {
        Node *n = new Node(i * 5);    // 5, 10, 15, 20
        if (head == NULL)
            head = n;                 // first node
        else
            tail->next = n;           // join at the end
        tail = n;
    }

    int sum = 0;
    cout << "List: ";
    for (Node *t = head; t != NULL; t = t->next) {
        cout << t->data << " ";
        sum += t->data;
    }
    cout << endl << "Sum = " << sum << endl;

    while (head != NULL) {            // free all nodes
        Node *t = head;
        head = head->next;
        delete t;
    }
    return 0;
}
```

Output:

```
List: 5 10 15 20
Sum = 50
```

**Q48.**

| Compile time polymorphism                           | Run time polymorphism                                 |
| --------------------------------------------------- | ----------------------------------------------------- |
| Function call is decided by the compiler            | Function call is decided while the program runs       |
| Achieved by function overloading and operator overloading | Achieved by virtual functions (overriding)      |
| Also called static / early binding                  | Also called dynamic / late binding                    |
| Inheritance is not needed                           | Needs inheritance and a base class pointer/reference  |
| Faster                                              | A little slower, but more flexible                    |

**Overloading** — same function name with **different parameter lists**, usually in the same
class; chosen at compile time. **Overriding** — a derived class gives its own version of a base
class function with the **same name and same parameters**; with `virtual`, chosen at run time.

**Q49.** Output:

```
A::f B::g B::f
```

- `p->f()` — `f()` is **not virtual**, so **early binding** is used. The compiler looks at the
  pointer type `A*` and calls `A::f`.
- `p->g()` — `g()` is **virtual**, so **late binding** is used. At run time the object is a `B`,
  so `B::g` runs.
- `b.f()` — called on the object itself (not through a base pointer), so `B::f` runs.

**Q50.**

```cpp
#include <iostream>
using namespace std;

class Vehicle {
public:
    virtual void wheels() { cout << "Vehicle: unknown wheels" << endl; }
    virtual ~Vehicle() { }
};
class Car : public Vehicle {
public:
    void wheels() { cout << "Car: 4 wheels" << endl; }
};
class Bike : public Vehicle {
public:
    void wheels() { cout << "Bike: 2 wheels" << endl; }
};

int main() {
    Vehicle *v[3];
    v[0] = new Car;
    v[1] = new Bike;
    v[2] = new Vehicle;
    for (int i = 0; i < 3; i++)
        v[i]->wheels();              // late binding
    for (int i = 0; i < 3; i++)
        delete v[i];
    return 0;
}
```

Output:

```
Car: 4 wheels
Bike: 2 wheels
Vehicle: unknown wheels
```

**Q51.** An **abstract class** has at least one pure virtual function (`= 0`); its objects cannot
be created, but pointers and references to it can. It is used only as a base class. A **concrete
class** gives a body to all pure virtual functions, so its objects can be created.

```cpp
#include <iostream>
using namespace std;

class Account {                              // abstract class
protected:
    double balance;
public:
    Account(double b) { balance = b; }
    virtual double interest() = 0;           // pure virtual function
    virtual ~Account() { }
};

class Savings : public Account {             // concrete class
public:
    Savings(double b) : Account(b) { }
    double interest() { return balance * 4 / 100; }
};

class FixedDeposit : public Account {        // concrete class
public:
    FixedDeposit(double b) : Account(b) { }
    double interest() { return balance * 7 / 100; }
};

int main() {
    Account *a1 = new Savings(10000);
    Account *a2 = new FixedDeposit(10000);
    cout << "Savings interest       = Rs " << a1->interest() << endl;
    cout << "Fixed deposit interest = Rs " << a2->interest() << endl;
    delete a1;
    delete a2;
    return 0;
}
```

Output:

```
Savings interest       = Rs 400
Fixed deposit interest = Rs 700
```

**Q52.** We need a **virtual destructor** so that when a derived object is deleted **through a
base class pointer**, the **derived destructor runs first and then the base destructor**, and all
memory is freed.

If the base destructor is **not virtual**, `delete p` uses early binding and normally calls
**only the base destructor**. The derived destructor is skipped, so the memory taken by the
derived part is never freed (**memory leak**). The C++ standard calls this **undefined
behaviour**. Rule: a class with any virtual function should have a virtual destructor.

A **constructor cannot be virtual** because virtual calls need the object's vptr/vtable, which is
set up **by** the constructor itself — before the constructor runs there is no complete object to
look at. Also, to create an object you must already know its exact class, so there is nothing to
decide at run time.

---

[Back to top](#c--unit-5)
