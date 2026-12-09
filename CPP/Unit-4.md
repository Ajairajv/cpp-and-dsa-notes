# C++ — Unit 4

Simple notes for all Unit 4 topics.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**

```bash
g++ program.cpp -o program
./program
```

### Topics

**Operator overloading and type conversion**

31. [Operator overloading, introduction and rules](#31-operator-overloading-introduction-and-rules)
32. [Unary operator overloading](#32-unary-operator-overloading)
33. [Binary operator overloading](#33-binary-operator-overloading)
34. [Type conversion, basic type to class type](#34-type-conversion-basic-type-to-class-type)
35. [Type conversion, class type to basic type](#35-type-conversion-class-type-to-basic-type)

**Inheritance**

36. [Inheritance basics, base class and derived class](#36-inheritance-basics-base-class-and-derived-class)
37. [Types of inheritance](#37-types-of-inheritance)
38. [Modes of inheritance, private, protected and public](#38-modes-of-inheritance-private-protected-and-public)
39. [Overriding member functions](#39-overriding-member-functions)
40. [Order of execution of constructors and destructors](#40-order-of-execution-of-constructors-and-destructors)
41. [Resolving ambiguities in inheritance](#41-resolving-ambiguities-in-inheritance)
42. [Virtual base class](#42-virtual-base-class)
43. [Aggregation and composition](#43-aggregation-and-composition)

---

## 31. Operator overloading, introduction and rules

**What it is**

Operators like `+`, `-`, `==` work on built-in types (`int`, `float`, ...). C++ already knows how
to add two `int`s. But it does **not** know how to add two objects of **our own class**:

```cpp
Complex c3 = c1 + c2;     // ERROR, unless we tell C++ what + means for Complex
```

**Operator overloading** means giving an **extra meaning** to an operator, so that it also works
with objects of a class. The operator keeps its old meaning for `int` etc. — we only **add** a new
one. It is a type of **compile-time polymorphism** (one operator, many meanings).

We do it by writing a special function named **`operator`** followed by the symbol:

```cpp
ReturnType operator symbol (arguments) {
    // what the operator should do
}

Complex operator+(Complex c) { ... }     // gives a meaning to + for Complex
```

When we write `c1 + c2`, C++ actually calls `c1.operator+(c2)`.

**Operators that CANNOT be overloaded**

| Operator   | Name                               |
| ---------- | ---------------------------------- |
| `::`       | scope resolution operator          |
| `.`        | member access (dot) operator       |
| `.*`       | pointer-to-member operator         |
| `?:`       | ternary (conditional) operator     |
| `sizeof`   | size of operator                   |

**Rules of operator overloading**

1. Only **existing** operators can be overloaded. We cannot make new ones (like `**` or `<>`).
2. At least **one operand** must be an object of a class (we cannot change `int + int`).
3. The **precedence**, **associativity** and **number of operands** cannot be changed.
   (`*` is still done before `+`, and `+` still takes two operands.)
4. The operators in the table above cannot be overloaded.
5. `=`, `()`, `[]` and `->` can be overloaded **only as member functions** (not as friends).
6. The operator function is either a **member function** or a **friend function**:

| Operator type | As member function | As friend function |
| ------------- | ------------------ | ------------------ |
| Unary (`++`, `-`)   | 0 arguments  | 1 argument   |
| Binary (`+`, `==`)  | 1 argument   | 2 arguments  |

(A member function gets the left object for free through `this`, so it needs one argument less.)

**Program**

```cpp
#include <iostream>
using namespace std;

class Complex {
    int real, imag;
public:
    Complex(int r = 0, int i = 0) {
        real = r;
        imag = i;
    }
    Complex operator+(Complex c) {            // overloads + for Complex
        Complex temp;
        temp.real = real + c.real;
        temp.imag = imag + c.imag;
        return temp;
    }
    bool operator==(Complex c) {              // overloads == for Complex
        return real == c.real && imag == c.imag;
    }
    void show() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    int a = 5, b = 7;
    cout << "int + int        : " << a + b << endl;   // built-in +

    Complex c1(2, 3), c2(4, 5);
    Complex c3 = c1 + c2;                      // same as c1.operator+(c2)
    cout << "c1 + c2          : ";
    c3.show();

    Complex c4 = c1.operator+(c2);             // the long way of writing it
    cout << "c1.operator+(c2) : ";
    c4.show();

    if (c3 == c4)
        cout << "c3 and c4 are equal" << endl;
    return 0;
}
```

**Output**

```
int + int        : 12
c1 + c2          : 6 + 8i
c1.operator+(c2) : 6 + 8i
c3 and c4 are equal
```

`+` still adds `int`s normally — overloading only **added** a meaning for `Complex`.

**Practice question**

**Q31.** What is operator overloading? Name any four operators that cannot be overloaded, and write
any four rules of operator overloading.

---

## 32. Unary operator overloading

**What it is**

A **unary operator** works on **one operand**. Examples: `++`, `--`, unary minus `-x`, `!`.

When it is overloaded as a **member function**, it takes **no arguments** — the object that calls
it is the only operand (reached through `this`).

```cpp
Counter operator-()  { ... }      // -c   is called as   c.operator-()
```

**Prefix vs postfix `++`**

Both are written `operator++`. So how does C++ know which is which? The **postfix** version takes
a **dummy `int`** parameter. This `int` is never used — it is only a marker.

| Form    | Function                     | What it returns                    |
| ------- | ---------------------------- | ---------------------------------- |
| `++c`   | `Counter operator++()`       | the **new** value (after adding 1) |
| `c++`   | `Counter operator++(int)`    | the **old** value (before adding 1) |

```
c = 5
r = ++c;   ->  c becomes 6, r gets 6    (increase first, then use)
r = c++;   ->  r gets 6, c becomes 7    (use first, then increase)
```

`*this` means "the object itself" (`this` is the pointer to the calling object, topic 15).

**Program**

```cpp
#include <iostream>
using namespace std;

class Counter {
    int count;
public:
    Counter(int c = 0) { count = c; }

    Counter operator++() {                    // PREFIX  ++c
        ++count;                              // first increase
        return *this;                         // then return the NEW value
    }
    Counter operator++(int) {                 // POSTFIX c++ (int is only a dummy)
        Counter old = *this;                  // save the OLD value
        count++;                              // increase
        return old;                           // return the OLD value
    }
    Counter operator-() {                     // UNARY MINUS -c
        return Counter(-count);
    }
    void show() { cout << count << endl; }
};

int main() {
    Counter c(5), r;

    r = ++c;                                  // prefix
    cout << "After r = ++c : c = "; c.show();
    cout << "                r = "; r.show();

    r = c++;                                  // postfix
    cout << "After r = c++ : c = "; c.show();
    cout << "                r = "; r.show();

    r = -c;                                   // unary minus
    cout << "After r = -c  : c = "; c.show();
    cout << "                r = "; r.show();
    return 0;
}
```

**Output**

```
After r = ++c : c = 6
                r = 6
After r = c++ : c = 7
                r = 6
After r = -c  : c = 7
                r = -7
```

Note that `-c` did **not** change `c` — it returned a **new** object with the negative value.

**Unary operator as a friend** — then it takes **one** argument (the object):

```cpp
friend Counter operator-(Counter c);     // inside the class
Counter operator-(Counter c) { return Counter(-c.count); }   // outside
```

**Practice question**

**Q32.** Write a class `Number` that overloads both the **prefix** and **postfix** `--` operators.
Show the difference between `r = --a;` and `r = a--;`.

---

## 33. Binary operator overloading

**What it is**

A **binary operator** works on **two operands**. Examples: `+`, `-`, `*`, `/`, `==`, `<`.

There are two ways to overload it:

**1. As a member function — 1 argument**

The **left** object calls the function; the **right** object is passed as the argument.

```cpp
Point operator+(Point p);        // p1 + p2   is called as   p1.operator+(p2)
```

**2. As a friend function — 2 arguments**

A friend is not a member, so **both** objects are passed as arguments.

```cpp
friend Point operator-(Point p1, Point p2);   // p1 - p2   is called as   operator-(p1, p2)
```

**When MUST we use a friend?**

When the **left operand is not an object** of our class. For `3 * p`, the left side is an `int`.
A member function would need `3.operator*(p)` — impossible, because `3` is not an object. A friend
function `operator*(int k, Point p)` works fine.

| | Member function | Friend function |
| --- | --- | --- |
| Arguments (binary) | 1 | 2 |
| Left operand | must be an object of the class | can be anything (`int`, object, ...) |
| Called as | `p1.operator+(p2)` | `operator+(p1, p2)` |
| Has `this` pointer | yes | no |

**Program**

```cpp
#include <iostream>
using namespace std;

class Point {
    int x, y;
public:
    Point(int a = 0, int b = 0) { x = a; y = b; }

    // MEMBER function: left object calls it, right object is the argument
    Point operator+(Point p) {
        return Point(x + p.x, y + p.y);
    }

    // FRIEND functions: both objects are arguments
    friend Point operator-(Point p1, Point p2);
    friend Point operator*(int k, Point p);   // left side is an int, not an object

    void show() { cout << "(" << x << ", " << y << ")" << endl; }
};

Point operator-(Point p1, Point p2) {
    return Point(p1.x - p2.x, p1.y - p2.y);
}

Point operator*(int k, Point p) {
    return Point(k * p.x, k * p.y);
}

int main() {
    Point p1(5, 8), p2(2, 3);

    Point s = p1 + p2;        // member : p1.operator+(p2)
    Point d = p1 - p2;        // friend : operator-(p1, p2)
    Point m = 3 * p2;         // friend : operator*(3, p2)

    cout << "p1 + p2 = "; s.show();
    cout << "p1 - p2 = "; d.show();
    cout << "3 * p2  = "; m.show();
    return 0;
}
```

**Output**

```
p1 + p2 = (7, 11)
p1 - p2 = (3, 5)
3 * p2  = (6, 9)
```

**Practice question**

**Q33.** Write a class `Distance` with `feet` and `inches`. Overload the `+` operator to add two
distances. (If inches become 12 or more, convert them into feet.)

---

## 34. Type conversion, basic type to class type

**What it is**

C++ automatically converts between basic types: `int x = 3.7;` makes `x = 3`. But it does not know
how to convert between a basic type and **our class**. We have to tell it.

There are three kinds of conversion between a class and other types:

| Conversion              | How it is done                                      | Topic |
| ----------------------- | --------------------------------------------------- | ----- |
| Basic type → class type | a **constructor with one argument**                  | 34    |
| Class type → basic type | a **casting operator function** `operator int()`     | 35    |
| Class type → class type | constructor or casting operator (one of the two)     | 35    |

**Basic type to class type**

This is done using a **constructor that takes one argument** of the basic type. It is called a
**conversion constructor**.

```cpp
Time(int totalMinutes) { ... }      // int -> Time

Time t1 = 135;      // C++ calls Time(135)   -> 2 hr 15 min
t2 = 200;           // C++ makes Time(200), then assigns it to t2
```

```
   int 135   ---- Time(int) constructor ---->   Time object { hours = 2, minutes = 15 }
```

(Extra: if you write `explicit` before such a constructor, this automatic conversion is turned off.
Then only `Time t1(135);` works, not `Time t1 = 135;`.)

**Program**

```cpp
#include <iostream>
using namespace std;

class Time {
    int hours, minutes;
public:
    Time() { hours = 0; minutes = 0; }
    Time(int totalMinutes) {                  // CONVERSION CONSTRUCTOR: int -> Time
        hours = totalMinutes / 60;
        minutes = totalMinutes % 60;
    }
    void show() {
        cout << hours << " hr " << minutes << " min" << endl;
    }
};

class Meter {
    float m;
public:
    Meter(float value) { m = value; }         // float -> Meter
    void show() { cout << m << " m" << endl; }
};

int main() {
    Time t1 = 135;            // int -> Time (constructor is called)
    cout << "t1 = "; t1.show();

    Time t2;
    t2 = 200;                 // int -> Time, then assigned
    cout << "t2 = "; t2.show();

    Time t3(75);              // normal call, same constructor
    cout << "t3 = "; t3.show();

    Meter len = 2.5f;         // float -> Meter
    cout << "len = "; len.show();
    return 0;
}
```

**Output**

```
t1 = 2 hr 15 min
t2 = 3 hr 20 min
t3 = 1 hr 15 min
len = 2.5 m
```

**Practice question**

**Q34.** Write a class `Days` with `years`, `weeks` and `days`. Convert an `int` (total number of
days) into a `Days` object using `Days d = 400;` and print it. (Take 1 year = 365 days.)

---

## 35. Type conversion, class type to basic type

**What it is**

To convert an **object into a basic type** (`int`, `float`, `double`, ...), we write a **casting
operator function** (also called a **conversion function**) inside the class:

```cpp
operator int() {          // Time -> int
    return hours * 60 + minutes;
}

int mins = t;             // C++ calls t.operator int()
int m2 = int(t);          // same, written like a cast
```

```
   Time object { 2 hr, 15 min }  ---- operator int() ---->  int 135
```

**Rules of a casting operator function**

1. It must be a **member function** of the class.
2. It has **no return type** written (not even `void`) — the type name after `operator` is the
   return type.
3. It takes **no arguments**.
4. It must **return** a value of that type.

**Class type to class type (for knowledge)** — to convert an object of class `A` into class `B`,
use either a constructor `B(A a)` in class `B`, **or** a casting operator `operator B()` in class
`A`. Do not write both, or the conversion becomes ambiguous.

**Program**

```cpp
#include <iostream>
using namespace std;

class Time {
    int hours, minutes;
public:
    Time(int h, int m) { hours = h; minutes = m; }

    operator int() {                          // CASTING OPERATOR: Time -> int
        return hours * 60 + minutes;
    }
};

class Distance {
    int feet;
    float inches;
public:
    Distance(int f, float i) { feet = f; inches = i; }

    operator float() {                        // Distance -> float (in feet)
        return feet + inches / 12;
    }
};

int main() {
    Time t(2, 15);
    int mins = t;                             // class -> int (operator int() is called)
    cout << "2 hr 15 min = " << mins << " minutes" << endl;

    int m2 = int(t) + 10;                     // can also be called like a cast
    cout << "Add 10 min  = " << m2 << " minutes" << endl;

    Distance d(5, 6);
    float f = d;                              // class -> float
    cout << "5 ft 6 in   = " << f << " feet" << endl;
    return 0;
}
```

**Output**

```
2 hr 15 min = 135 minutes
Add 10 min  = 145 minutes
5 ft 6 in   = 5.5 feet
```

**Practice question**

**Q35.** Write the rules of a casting operator function. Write a class `Money` with `rupees` and
`paise`, and a casting operator that converts a `Money` object into a `double` (for example
125 rupees 50 paise → `125.5`).

---

## 36. Inheritance basics, base class and derived class

**What it is**

**Inheritance** means making a **new class from an existing class**. The new class gets
(**inherits**) the data members and member functions of the old class, and can add its own.

| Name                         | Meaning                                  |
| ---------------------------- | ---------------------------------------- |
| **Base class** (parent / super class)    | the existing class that is inherited     |
| **Derived class** (child / sub class)    | the new class that inherits from it      |

```cpp
class Derived : access-mode Base {
    // new members of Derived
};

class Student : public Person { ... };      // Student IS-A Person
```

Inheritance shows an **"is-a"** relationship: a Student **is a** Person, a Car **is a** Vehicle.

```
      +-----------------+
      |     Person      |   <-- base class
      | name, age       |
      | showPerson()    |
      +--------+--------+
               |  inherits
      +--------v--------+
      |     Student     |   <-- derived class
      | (name, age,     |
      |  showPerson())  |   <-- got from Person
      | roll            |   <-- its own
      | showStudent()   |
      +-----------------+
```

**Why use inheritance?**

- **Reusability** — write the common code once in the base class, use it in many classes.
- **Less code, fewer mistakes** — no need to copy-paste the same members again.
- **Easy to extend** — add new features in a derived class without touching the base class.

**What is NOT inherited (for use):** constructors, destructor, friend functions, and the
overloaded `=` operator are not inherited. **Private** members are present inside the derived
object but **cannot be used directly** by the derived class (topic 38).

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {                                // BASE class
public:
    string name;
    int age;
    void showPerson() {
        cout << "Name: " << name << ", Age: " << age << endl;
    }
};

class Student : public Person {               // DERIVED class
public:
    int roll;                                 // new member of its own
    void showStudent() {
        showPerson();                         // uses the inherited function
        cout << "Roll: " << roll << endl;
    }
};

int main() {
    Student s;
    s.name = "Aman";                          // inherited from Person
    s.age = 19;                               // inherited from Person
    s.roll = 101;                             // Student's own member
    s.showStudent();

    cout << "Calling base function directly: ";
    s.showPerson();                           // a Student object can use it
    return 0;
}
```

**Output**

```
Name: Aman, Age: 19
Roll: 101
Calling base function directly: Name: Aman, Age: 19
```

**Practice question**

**Q36.** What is inheritance? What are a base class and a derived class? Write any three
advantages of inheritance and name the things that are not inherited.

---

## 37. Types of inheritance

**What it is**

Based on **how many** base and derived classes there are, and how they are joined, inheritance is
of these types:

```
 1. SINGLE (simple)   2. MULTILEVEL      3. MULTIPLE          4. HIERARCHICAL
                                                                    
      A                    A              A       B                  A
      |                    |               \     /                 / | \
      B                    B                \   /                 B  C  D
                           |                  C
                           C

 5. HYBRID (mix of two or more types, for example hierarchical + multiple)

          A
         / \
        B   C
         \ /
          D
```

| Type             | Meaning                                                    | Syntax example                              |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------- |
| **Single (simple)** | one base → one derived                                 | `class B : public A`                        |
| **Multilevel**   | a derived class becomes the base of another (chain)        | `class B : public A`, `class C : public B`  |
| **Multiple**     | one derived class has **two or more** base classes        | `class C : public A, public B`              |
| **Hierarchical** | **many** derived classes from **one** base class           | `class B : public A`, `class C : public A`  |
| **Hybrid**       | a mix of two or more of the above types                    | multilevel + multiple, etc.                 |

Real-life examples:

- Single — `Vehicle → Car`
- Multilevel — `Grandfather → Father → Son`
- Multiple — `Father + Mother → Child`
- Hierarchical — `Shape → Circle, Square, Triangle`
- Hybrid — the "diamond" shape above (see topic 42)

**Program**

```cpp
#include <iostream>
using namespace std;

// ---------- 1. SINGLE (SIMPLE) : A -> B ----------
class A {
public:
    void showA() { cout << "I am A" << endl; }
};
class B : public A {
public:
    void showB() { cout << "I am B" << endl; }
};

// ---------- 2. MULTILEVEL : A -> B -> C ----------
class C : public B {
public:
    void showC() { cout << "I am C" << endl; }
};

// ---------- 3. MULTIPLE : Father + Mother -> Child ----------
class Father {
public:
    void height() { cout << "Height from Father" << endl; }
};
class Mother {
public:
    void eyes() { cout << "Eyes from Mother" << endl; }
};
class Child : public Father, public Mother {
};

// ---------- 4. HIERARCHICAL : Shape -> Circle, Square ----------
class Shape {
public:
    void draw() { cout << "Drawing a shape" << endl; }
};
class Circle : public Shape { };
class Square : public Shape { };

int main() {
    cout << "--- Single ---" << endl;
    B b;
    b.showA();
    b.showB();

    cout << "--- Multilevel ---" << endl;
    C c;
    c.showA();                // from A (grandparent)
    c.showB();                // from B (parent)
    c.showC();                // its own

    cout << "--- Multiple ---" << endl;
    Child ch;
    ch.height();              // from Father
    ch.eyes();                // from Mother

    cout << "--- Hierarchical ---" << endl;
    Circle ci;
    Square sq;
    ci.draw();                // both children share Shape's function
    sq.draw();
    return 0;
}
```

**Output**

```
--- Single ---
I am A
I am B
--- Multilevel ---
I am A
I am B
I am C
--- Multiple ---
Height from Father
Eyes from Mother
--- Hierarchical ---
Drawing a shape
Drawing a shape
```

**Practice question**

**Q37.** Write a program to show **multilevel** inheritance: `Vehicle → Car → SportsCar`. Each class
has one function. Call all three functions using one `SportsCar` object.

---

## 38. Modes of inheritance, private, protected and public

**What it is**

The **mode** (access specifier) written before the base class name decides **what access** the
inherited members get inside the derived class:

```cpp
class D1 : public    Base { };    // public mode
class D2 : protected Base { };    // protected mode
class D3 : private   Base { };    // private mode
class D4 :           Base { };    // no mode written -> private (for class)
```

**First, the `protected` access specifier:** a `protected` member is like `private` (cannot be used
from `main()`), **but** it **can** be used inside derived classes. It is made for inheritance.

| Access specifier | Same class | Derived class | Outside (`main`) |
| ---------------- | ---------- | ------------- | ---------------- |
| `public`         | yes        | yes           | yes              |
| `protected`      | yes        | yes           | **no**           |
| `private`        | yes        | **no**        | **no**           |

**What each member becomes in the derived class**

| Member in base ↓ / Mode → | `public` mode     | `protected` mode  | `private` mode    |
| ------------------------- | ----------------- | ----------------- | ----------------- |
| `public` member           | public            | protected         | private           |
| `protected` member        | protected         | protected         | private           |
| `private` member          | not accessible    | not accessible    | not accessible    |

Easy way to remember: the mode sets an **upper limit**. Each member takes the **stricter** of its
own access and the mode. And **private members are never directly accessible** in a derived class
(use a public/protected function of the base to reach them).

Default mode: `class D : Base` is **private**; `struct D : Base` is **public**.

**Program**

```cpp
#include <iostream>
using namespace std;

class Base {
private:
    int a = 1;
protected:
    int b = 2;
public:
    int c = 3;
    int getA() { return a; }                  // the only way to reach a
};

class PubD : public Base {                    // PUBLIC inheritance
public:
    void show() {
        // cout << a;                         // ERROR: private members are not accessible
        cout << "PubD    : a=" << getA() << " b=" << b << " c=" << c << endl;
    }
};

class ProD : protected Base {                 // PROTECTED inheritance
public:
    void show() {
        cout << "ProD    : a=" << getA() << " b=" << b << " c=" << c << endl;
    }
};

class PriD : private Base {                   // PRIVATE inheritance
public:
    void show() {
        cout << "PriD    : a=" << getA() << " b=" << b << " c=" << c << endl;
    }
};

// One more level, to see what was passed down
class FromPro : public ProD {
public:
    void show2() {                            // b and c are protected in ProD -> OK
        cout << "FromPro : b=" << b << " c=" << c << endl;
    }
};

class FromPri : public PriD {
public:
    void show2() {
        // cout << b << c;                    // ERROR: b and c are private in PriD
        cout << "FromPri : cannot use b or c" << endl;
    }
};

int main() {
    PubD x;
    ProD y;
    PriD z;
    x.show();
    y.show();
    z.show();

    FromPro fp;
    FromPri fq;
    fp.show2();
    fq.show2();

    cout << "x.c from main = " << x.c << endl;   // OK: c is still public in PubD
    // cout << x.b;      // ERROR: b is protected
    // cout << y.c;      // ERROR: c became protected in ProD
    // cout << z.c;      // ERROR: c became private in PriD
    return 0;
}
```

**Output**

```
PubD    : a=1 b=2 c=3
ProD    : a=1 b=2 c=3
PriD    : a=1 b=2 c=3
FromPro : b=2 c=3
FromPri : cannot use b or c
x.c from main = 3
```

(Remove the `//` from any line marked `ERROR` and the program will not compile.)

Inside the **first** derived class all three modes look the same. The difference shows **one level
further down** (`FromPro` vs `FromPri`) and in **`main()`**.

**Practice question**

**Q38.** A base class has a `public` member `x` and a `protected` member `y`. What do `x` and `y`
become in the derived class under `public`, `protected` and `private` inheritance? Why is the
`protected` access specifier useful?

---

## 39. Overriding member functions

**What it is**

**Function overriding** means the derived class writes its **own version** of a function that
already exists in the base class, with the **same name and same parameters**. When the function is
called with a derived object, the **derived version** runs — it "hides" the base version.

```cpp
class Animal { public: void sound() { cout << "Animal makes a sound"; } };
class Dog : public Animal { public: void sound() { cout << "Dog barks"; } };   // overrides
```

**Calling the base version** — use the class name and scope resolution operator `::`:

```cpp
d.Animal::sound();          // from main()
Animal::sound();            // from inside a Dog member function
```

**Overloading vs Overriding**

| Function overloading                         | Function overriding                              |
| -------------------------------------------- | ------------------------------------------------ |
| same name, **different** parameters          | same name, **same** parameters                   |
| in the **same** class (or scope)             | in **base and derived** classes                  |
| no inheritance needed                        | inheritance **is** needed                        |
| decided at compile time                      | decided at compile time (run time if `virtual`)  |

**Note:** if you call through a **base class pointer** (`Animal *p = &d; p->sound();`), the
**base** version runs, because the pointer's type decides. To make the derived version run, the
base function must be marked `virtual` — this is **run-time polymorphism**, studied in the next
unit.

**Program**

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void sound() {
        cout << "Animal makes a sound" << endl;
    }
    void eat() {
        cout << "Animal eats food" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() {                            // OVERRIDES Animal::sound()
        cout << "Dog barks" << endl;
    }
    void both() {
        Animal::sound();                      // call the base version
        sound();                              // call its own version
    }
};

int main() {
    Dog d;
    d.sound();                // Dog's version is used
    d.eat();                  // not overridden -> Animal's version
    d.Animal::sound();        // force the base version using ::

    cout << "--- both() ---" << endl;
    d.both();

    cout << "--- through a base pointer ---" << endl;
    Animal *p = &d;
    p->sound();               // no 'virtual' -> pointer type decides -> Animal's version
    return 0;
}
```

**Output**

```
Dog barks
Animal eats food
Animal makes a sound
--- both() ---
Animal makes a sound
Dog barks
--- through a base pointer ---
Animal makes a sound
```

**Practice question**

**Q39.** What is function overriding? Write three differences between function overloading and
function overriding. How can a derived class object call the base class version of an overridden
function?

---

## 40. Order of execution of constructors and destructors

**What it is**

When a derived class object is created, the **base part** must be ready before the derived part
can be built. So:

- **Constructors** run from **base to derived** (parent first, then child).
- **Destructors** run in the **reverse** order — **derived to base** (child first, then parent).

```
class A  ->  class B : public A  ->  class C : public B

Creating C:     A()   ->  B()   ->  C()          (top to bottom)
Destroying C:   ~C()  ->  ~B()  ->  ~A()         (bottom to top)
```

**Multiple inheritance** — base constructors run in the order the base classes are **written
after the `:`** in the class header (left to right). Destructors are again the reverse.

```cpp
class Z : public Y, public X { };     // Y() -> X() -> Z()    then   ~Z() -> ~X() -> ~Y()
```

**Base class with a parameterized constructor** — the derived constructor must pass the values to
it using the **initializer list** (topic 30):

```cpp
Student(int a, int r) : Person(a) { roll = r; }
```

If the base class has **only** a parameterized constructor and the derived class does not call it,
the program gives a **compile error** (the base has no default constructor to call).

**Program**

```cpp
#include <iostream>
using namespace std;

// ----- 1. Multilevel: A -> B -> C -----
class A {
public:
    A()  { cout << "Constructor A" << endl; }
    ~A() { cout << "Destructor  A" << endl; }
};
class B : public A {
public:
    B()  { cout << "Constructor B" << endl; }
    ~B() { cout << "Destructor  B" << endl; }
};
class C : public B {
public:
    C()  { cout << "Constructor C" << endl; }
    ~C() { cout << "Destructor  C" << endl; }
};

// ----- 2. Multiple: order = order written after ':' -----
class X {
public:
    X()  { cout << "Constructor X" << endl; }
    ~X() { cout << "Destructor  X" << endl; }
};
class Y {
public:
    Y()  { cout << "Constructor Y" << endl; }
    ~Y() { cout << "Destructor  Y" << endl; }
};
class Z : public Y, public X {                // Y is written first
public:
    Z()  { cout << "Constructor Z" << endl; }
    ~Z() { cout << "Destructor  Z" << endl; }
};

// ----- 3. Passing values to a base constructor -----
class Person {
protected:
    int age;
public:
    Person(int a) {
        age = a;
        cout << "Person(" << a << ")" << endl;
    }
};
class Student : public Person {
    int roll;
public:
    Student(int a, int r) : Person(a) {       // call base constructor in the initializer list
        roll = r;
        cout << "Student(" << a << ", " << r << ")" << endl;
    }
    void show() { cout << "Age " << age << ", Roll " << roll << endl; }
};

int main() {
    cout << "--- Multilevel ---" << endl;
    {
        C obj;
    }                                         // obj destroyed here
    cout << "--- Multiple ---" << endl;
    {
        Z obj;
    }
    cout << "--- Base with arguments ---" << endl;
    Student s(19, 101);
    s.show();
    return 0;
}
```

**Output**

```
--- Multilevel ---
Constructor A
Constructor B
Constructor C
Destructor  C
Destructor  B
Destructor  A
--- Multiple ---
Constructor Y
Constructor X
Constructor Z
Destructor  Z
Destructor  X
Destructor  Y
--- Base with arguments ---
Person(19)
Student(19, 101)
Age 19, Roll 101
```

**Practice question**

**Q40.** A class `Base` has **only** a parameterized constructor `Base(int x)`. Write a class
`Derived` (with its own member `y`) that passes a value to `Base`'s constructor. Print messages in
all constructors and destructors and show the order in which they run.

---

## 41. Resolving ambiguities in inheritance

**What it is**

**Ambiguity** means "confusion" — the compiler finds **two members with the same name** and cannot
decide which one you mean. It gives an error like `request for member 'show' is ambiguous`.

**Case 1 — Multiple inheritance with the same function name**

```
    Printer          Scanner
    show()           show()
        \             /
         \           /
          AllInOne         m.show();   -> which show()?  ERROR
```

**Case 2 — Diamond problem (hybrid inheritance)**

```
           Person (id)
           /        \
      Teacher      Student        each one has its OWN copy of id
           \        /
              TA                  t.id   -> which copy?  ERROR
```

**How to resolve it**

| Way | How | Example |
| --- | --- | --- |
| 1. Scope resolution operator `::` | say which base class you mean | `m.Printer::show();` |
| 2. Override in the derived class | write a new function in the derived class that hides both | `void show() { Printer::show(); }` |
| 3. Virtual base class (only for the diamond case) | keep only **one** copy of the grandparent | topic 42 |

**Note:** in single/multilevel inheritance, a function with the same name in the base and derived
class is **not** ambiguous — the derived version simply overrides it (topic 39).

**Program**

```cpp
#include <iostream>
using namespace std;

class Printer {
public:
    void show() { cout << "Printer::show" << endl; }
};

class Scanner {
public:
    void show() { cout << "Scanner::show" << endl; }
};

// Child gets TWO functions named show()
class AllInOne : public Printer, public Scanner {
public:
    void showBoth() {                         // WAY 2: write own function
        Printer::show();
        Scanner::show();
    }
};

int main() {
    AllInOne m;
    // m.show();              // ERROR: request for member 'show' is ambiguous

    m.Printer::show();        // WAY 1: use the scope resolution operator ::
    m.Scanner::show();

    cout << "--- showBoth() ---" << endl;
    m.showBoth();
    return 0;
}
```

**Output**

```
Printer::show
Scanner::show
--- showBoth() ---
Printer::show
Scanner::show
```

**Practice question**

**Q41.** What is ambiguity in inheritance? Explain the two situations in which it happens, and the
ways to resolve it.

---

## 42. Virtual base class

**What it is**

In the **diamond** shape (hybrid inheritance), the grandchild gets the grandparent's members
**twice** — once through each parent:

```
WITHOUT virtual                          WITH virtual
                                         
  Person   Person                              Person
    |        |                                /      \
 Teacher  Student                        Teacher   Student
     \      /                                \      /
        TA                                      TA
 (TA has TWO copies of id)              (TA has ONE shared copy of id)
```

Problems with two copies: `t.id` is **ambiguous** (error), memory is wasted, and the Person
constructor runs **twice**.

Here is what happens **without** `virtual` (same classes as the program below, but without the
word `virtual`):

```
Person constructor
Teacher constructor
Person constructor
Student constructor
TA constructor
```

Person is built **twice**, and `t.id = 501;` gives `error: request for member 'id' is ambiguous`.

**Solution** — make the grandparent a **virtual base class** by writing the keyword **`virtual`**
when the parents inherit it:

```cpp
class Teacher : virtual public Person { };    // 'virtual public' or 'public virtual' — both OK
class Student : virtual public Person { };
class TA : public Teacher, public Student { };
```

Now C++ keeps **only one copy** of `Person` inside `TA`, shared by both paths. No ambiguity, and
the Person constructor runs only **once** (it is called first, before Teacher and Student).

**Program**

```cpp
#include <iostream>
using namespace std;

class Person {
public:
    int id;
    Person() { cout << "Person constructor" << endl; }
};

// 'virtual' here means: share ONE Person part
class Teacher : virtual public Person {
public:
    Teacher() { cout << "Teacher constructor" << endl; }
};

class Student : virtual public Person {
public:
    Student() { cout << "Student constructor" << endl; }
};

class TA : public Teacher, public Student {   // Teaching Assistant
public:
    TA() { cout << "TA constructor" << endl; }
};

int main() {
    TA t;
    t.id = 501;               // OK now: only ONE copy of id exists
    cout << "TA id         = " << t.id << endl;
    cout << "Teacher::id   = " << t.Teacher::id << endl;
    cout << "Student::id   = " << t.Student::id << endl;
    return 0;
}
```

**Output**

```
Person constructor
Teacher constructor
Student constructor
TA constructor
TA id         = 501
Teacher::id   = 501
Student::id   = 501
```

All three print `501` — they are the **same single** `id`.

**Practice question**

**Q42.** Write a program using a virtual base class: `Student` (roll) is the base, `Test` (marks)
and `Sports` (score) inherit it virtually, and `Result` inherits both `Test` and `Sports`. `Result`
prints the roll number, marks, sports score and total.

---

## 43. Aggregation and composition

**What it is**

Inheritance is an **"is-a"** relation (a Dog **is an** Animal). But very often one class simply
**has** another class inside it — a Car **has an** Engine. This **"has-a"** relation is called
**association**, and it has two kinds:

**Composition (strong "has-a", "part-of")**

- The part is **owned** by the whole. The part **cannot exist without** the whole.
- When the whole is destroyed, its parts are **destroyed too**.
- In C++: a **member object** inside the class (`Engine eng;`).
- Example: Car and Engine, House and Rooms, Human and Heart.

**Aggregation (weak "has-a")**

- The whole only **uses** the part. The part **can exist on its own**.
- When the whole is destroyed, the part **still lives**.
- In C++: a **pointer or reference** to an object created outside (`Teacher *t;`).
- Example: Department and Teacher, Team and Player, Library and Book.

| | Composition | Aggregation |
| --- | --- | --- |
| Relation | strong "has-a" (part-of) | weak "has-a" (uses) |
| Life of the part | depends on the whole | independent |
| Whole destroyed → part | also destroyed | stays alive |
| In C++ | member object | pointer / reference member |
| Example | Car → Engine | Department → Teacher |

```
COMPOSITION                               AGGREGATION
+--------------------+                    +--------------------+
| Car                |                    | Department         |
|  +--------------+  |                    |   Teacher *t  -----+------> +---------+
|  | Engine eng   |  |                    +--------------------+        | Teacher |
|  +--------------+  |                                                  +---------+
+--------------------+                    (teacher lives outside the department)
(engine lives and dies inside the car)
```

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

// ---------- COMPOSITION : Car OWNS an Engine ----------
class Engine {
    int hp;
public:
    Engine(int h) : hp(h) { cout << "  Engine created" << endl; }
    ~Engine()             { cout << "  Engine destroyed" << endl; }
    void start() { cout << "  Engine of " << hp << " hp started" << endl; }
};

class Car {
    string model;
    Engine eng;                               // member OBJECT (part of Car)
public:
    Car(string m, int h) : model(m), eng(h) { // engine made with the car
        cout << "  Car " << model << " created" << endl;
    }
    ~Car() { cout << "  Car " << model << " destroyed" << endl; }
    void drive() { eng.start(); }
};

// ---------- AGGREGATION : Department USES a Teacher ----------
class Teacher {
    string name;
public:
    Teacher(string n) : name(n) { cout << "  Teacher " << name << " created" << endl; }
    ~Teacher()                  { cout << "  Teacher " << name << " destroyed" << endl; }
    string getName() { return name; }
};

class Department {
    string dname;
    Teacher *t;                               // only a POINTER (not owned)
public:
    Department(string d, Teacher *p) : dname(d), t(p) {
        cout << "  Department " << dname << " created" << endl;
    }
    ~Department() { cout << "  Department " << dname << " destroyed" << endl; }
    void show() { cout << "  " << dname << " has teacher " << t->getName() << endl; }
};

int main() {
    cout << "COMPOSITION:" << endl;
    {
        Car c("Swift", 90);
        c.drive();
    }                                         // car AND its engine die together
    cout << endl;

    cout << "AGGREGATION:" << endl;
    Teacher sir("Sharma");                    // teacher exists on his own
    {
        Department d("CSE", &sir);
        d.show();
    }                                         // department dies, teacher stays
    cout << "  After department is gone: " << sir.getName() << " still exists" << endl;
    cout << "End of main" << endl;
    return 0;
}
```

**Output**

```
COMPOSITION:
  Engine created
  Car Swift created
  Engine of 90 hp started
  Car Swift destroyed
  Engine destroyed

AGGREGATION:
  Teacher Sharma created
  Department CSE created
  CSE has teacher Sharma
  Department CSE destroyed
  After department is gone: Sharma still exists
End of main
  Teacher Sharma destroyed
```

Notice: the member object `Engine` is built **before** the `Car` constructor body runs, and
destroyed **after** the `Car` destructor — the same rule as base classes in topic 40.

**Practice question**

**Q43.** What is the difference between aggregation and composition? Give two real-life examples of
each. How is each one written in C++? How are both different from inheritance?

---

---

# Answers

**Q31.** **Operator overloading** means giving an extra meaning to an existing operator so that it
also works with objects of a user-defined class (for example `c1 + c2` for two `Complex` objects).
It is done by writing a function named `operator` followed by the symbol, like
`Complex operator+(Complex c)`. It is a type of compile-time polymorphism.

Operators that **cannot** be overloaded: `::` (scope resolution), `.` (dot), `.*` (pointer to
member), `?:` (ternary), `sizeof`.

Rules (any four):

1. Only existing operators can be overloaded; new operators cannot be created.
2. At least one operand must be an object of a user-defined class.
3. Precedence, associativity and the number of operands cannot be changed.
4. `=`, `()`, `[]` and `->` can be overloaded only as member functions.
5. A member operator function takes one argument less than a friend one (unary: 0 vs 1, binary:
   1 vs 2), because the left object is passed through `this`.

**Q32.**

```cpp
#include <iostream>
using namespace std;

class Number {
    int n;
public:
    Number(int x = 0) { n = x; }
    Number operator--() {             // prefix --
        --n;
        return *this;
    }
    Number operator--(int) {          // postfix -- (dummy int)
        Number old = *this;
        n--;
        return old;
    }
    int get() { return n; }
};

int main() {
    Number a(10), r;

    r = --a;
    cout << "r = --a : a = " << a.get() << ", r = " << r.get() << endl;

    r = a--;
    cout << "r = a-- : a = " << a.get() << ", r = " << r.get() << endl;
    return 0;
}
```

Output:

```
r = --a : a = 9, r = 9
r = a-- : a = 8, r = 9
```

Prefix `--a` decreases first and gives the **new** value (9). Postfix `a--` gives the **old** value
(9) and then decreases `a` to 8.

**Q33.**

```cpp
#include <iostream>
using namespace std;

class Distance {
    int feet, inches;
public:
    Distance(int f = 0, int i = 0) { feet = f; inches = i; }
    Distance operator+(Distance d) {
        Distance t;
        t.inches = inches + d.inches;
        t.feet = feet + d.feet + t.inches / 12;   // carry extra inches into feet
        t.inches = t.inches % 12;
        return t;
    }
    void show() { cout << feet << " ft " << inches << " in" << endl; }
};

int main() {
    Distance d1(5, 9), d2(3, 7);
    Distance d3 = d1 + d2;
    cout << "d1 = "; d1.show();
    cout << "d2 = "; d2.show();
    cout << "d1 + d2 = "; d3.show();
    return 0;
}
```

Output:

```
d1 = 5 ft 9 in
d2 = 3 ft 7 in
d1 + d2 = 9 ft 4 in
```

(9 + 7 = 16 inches = 1 ft 4 in, so the feet become 5 + 3 + 1 = 9.)

**Q34.**

```cpp
#include <iostream>
using namespace std;

class Days {
    int years, weeks, days;
public:
    Days(int total) {                 // int -> Days
        years = total / 365;
        total = total % 365;
        weeks = total / 7;
        days = total % 7;
    }
    void show() {
        cout << years << " year(s), " << weeks << " week(s), " << days << " day(s)" << endl;
    }
};

int main() {
    Days d = 400;                     // basic type to class type
    d.show();
    d = 50;
    d.show();
    return 0;
}
```

Output:

```
1 year(s), 5 week(s), 0 day(s)
0 year(s), 7 week(s), 1 day(s)
```

The one-argument constructor `Days(int)` does the conversion from `int` to `Days`.

**Q35.** Rules of a casting operator function:

1. It must be a member function of the class.
2. No return type is written (the type after `operator` is the return type).
3. It takes no arguments.
4. It must return a value of the target type.

```cpp
#include <iostream>
using namespace std;

class Money {
    int rupees, paise;
public:
    Money(int r, int p) { rupees = r; paise = p; }
    operator double() {               // class type -> double
        return rupees + paise / 100.0;
    }
};

int main() {
    Money m(125, 50);
    double amount = m;                // operator double() is called
    cout << "Amount = " << amount << endl;
    cout << "Double = " << amount * 2 << endl;
    return 0;
}
```

Output:

```
Amount = 125.5
Double = 251
```

(`paise / 100.0` is used, not `paise / 100`, so that the division is not an integer division.)

**Q36.** **Inheritance** is making a new class from an existing class, so that the new class gets
the members of the old class and can add its own. It shows an "is-a" relation.
The **base class** (parent) is the existing class that is inherited. The **derived class**
(child) is the new class that inherits from it: `class Student : public Person { };`.

Advantages:

1. **Code reusability** — common code is written once in the base class.
2. **Less code and less time** — no need to repeat the same members.
3. **Easy to extend** — new features can be added in a derived class without changing the base.

Not inherited: constructors, the destructor, friend functions, and the overloaded `=` operator.
Private members are present in the derived object but cannot be used directly by the derived class.

**Q37.**

```cpp
#include <iostream>
using namespace std;

class Vehicle {
public:
    void wheels() { cout << "Vehicle has wheels" << endl; }
};

class Car : public Vehicle {
public:
    void seats() { cout << "Car has 5 seats" << endl; }
};

class SportsCar : public Car {
public:
    void speed() { cout << "SportsCar runs at 300 km/h" << endl; }
};

int main() {
    SportsCar s;
    s.wheels();                       // from Vehicle (grandparent)
    s.seats();                        // from Car (parent)
    s.speed();                        // its own
    return 0;
}
```

Output:

```
Vehicle has wheels
Car has 5 seats
SportsCar runs at 300 km/h
```

**Q38.**

| Member in base     | `public` inheritance | `protected` inheritance | `private` inheritance |
| ------------------ | -------------------- | ----------------------- | --------------------- |
| `x` (public)       | public               | protected               | private               |
| `y` (protected)    | protected            | protected               | private               |

`protected` is useful because it **hides** the member from the outside world (`main()` cannot use
it, like `private`), but **still allows derived classes** to use it directly. So it keeps data
safe and still supports inheritance. A `private` member could not be used by the derived class at
all.

**Q39.** **Function overriding** means a derived class defines a function with the **same name and
same parameters** as a function in its base class. A derived object then uses the derived version.

| Overloading | Overriding |
| --- | --- |
| Same name, different parameters | Same name, same parameters |
| Usually in the same class | In base and derived classes |
| Inheritance not needed | Inheritance needed |

To call the base version, use the scope resolution operator: `d.Animal::sound();` from outside,
or `Animal::sound();` from inside a member function of the derived class.

**Q40.**

```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int x;
public:
    Base(int a) {                     // only a parameterized constructor
        x = a;
        cout << "Base constructor, x = " << x << endl;
    }
    ~Base() { cout << "Base destructor" << endl; }
};

class Derived : public Base {
    int y;
public:
    Derived(int a, int b) : Base(a) { // pass a to Base
        y = b;
        cout << "Derived constructor, y = " << y << endl;
    }
    ~Derived() { cout << "Derived destructor" << endl; }
    void show() { cout << "x + y = " << x + y << endl; }
};

int main() {
    Derived d(10, 20);
    d.show();
    return 0;
}
```

Output:

```
Base constructor, x = 10
Derived constructor, y = 20
x + y = 30
Derived destructor
Base destructor
```

The value is passed to `Base` through the **initializer list** (`: Base(a)`). Constructors run base
→ derived; destructors run derived → base.

**Q41.** **Ambiguity** happens when a derived class gets two members with the **same name** from
different paths, so the compiler cannot decide which one to use (error: "request for member is
ambiguous").

Situations:

1. **Multiple inheritance** — two base classes both have a member with the same name (e.g. both
   `Printer` and `Scanner` have `show()`), and the child calls `show()`.
2. **Diamond (hybrid) inheritance** — two parents inherit the same grandparent, so the child gets
   two copies of the grandparent's members.

Ways to resolve:

1. Use the **scope resolution operator** to name the class: `m.Printer::show();`
2. **Override** the function in the derived class and call the wanted version(s) inside it.
3. For the diamond case, make the grandparent a **virtual base class** so only one copy exists.

**Q42.**

```cpp
#include <iostream>
using namespace std;

class Student {
protected:
    int roll;
public:
    void setRoll(int r) { roll = r; }
};

class Test : virtual public Student {
protected:
    int marks;
public:
    void setMarks(int m) { marks = m; }
};

class Sports : virtual public Student {
protected:
    int score;
public:
    void setScore(int s) { score = s; }
};

class Result : public Test, public Sports {
public:
    void show() {
        cout << "Roll   : " << roll << endl;     // no ambiguity: only one roll
        cout << "Marks  : " << marks << endl;
        cout << "Sports : " << score << endl;
        cout << "Total  : " << marks + score << endl;
    }
};

int main() {
    Result r;
    r.setRoll(7);
    r.setMarks(80);
    r.setScore(15);
    r.show();
    return 0;
}
```

Output:

```
Roll   : 7
Marks  : 80
Sports : 15
Total  : 95
```

Without `virtual`, `Result` would have two copies of `roll`, and both `roll` and `setRoll()` would
be ambiguous.

**Q43.**

| Composition | Aggregation |
| --- | --- |
| Strong "has-a" (part-of) relation | Weak "has-a" (uses) relation |
| Part cannot exist without the whole | Part can exist on its own |
| Whole destroyed → part destroyed | Whole destroyed → part stays |
| Written as a **member object**: `Engine eng;` | Written as a **pointer/reference**: `Teacher *t;` |

Examples — Composition: Car and Engine, House and Room. Aggregation: Department and Teacher, Team
and Player.

Both are **"has-a"** relations. **Inheritance** is an **"is-a"** relation (a Dog *is an* Animal):
the derived class *becomes* a kind of the base class, while in aggregation/composition one class
only *contains or uses* an object of another class.

---

[Back to top](#c--unit-4)
