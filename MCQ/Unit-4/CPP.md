# C++ MCQs — Unit 4

Coding/output questions here use **C++** (the language used for coding practice).
For DSA MCQs, code is shown in **C**, matching the exam pattern — see [DSA MCQs](DSA.md).

Answer key is at the [end of this file](#answer-key). All code-output questions were compiled and
run to confirm the answer — nothing here is guessed.

---

**Q1.** Which of these operators **cannot** be overloaded?
(a) `+`
(b) `[]`
(c) `::`
(d) `==`

**Q2.** Which keyword is used to write an operator overloading function?
(a) `overload`
(b) `operator`
(c) `friend`
(d) `this`

**Q3.** How does the compiler tell the **postfix** `++` function apart from the **prefix** `++` function?
(a) The postfix version has a dummy `int` parameter
(b) The postfix version must return `void`
(c) The prefix version must be a friend function
(d) They cannot both be overloaded in the same class

**Q4.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Counter {
    int n;
public:
    Counter(int x = 0) { n = x; }
    Counter operator++(int) {
        Counter old = *this;
        n++;
        return old;
    }
    int get() { return n; }
};
int main() {
    Counter c(3);
    Counter d = c++;
    cout << c.get() << d.get();
    return 0;
}
```
(a) `33`
(b) `44`
(c) `34`
(d) `43`

**Q5.** A **binary** operator overloaded as a **member function** takes how many arguments?
(a) 0
(b) 1
(c) 2
(d) 3

**Q6.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Num {
    int v;
public:
    Num(int x = 0) { v = x; }
    friend Num operator*(int k, Num n);
    int get() { return v; }
};
Num operator*(int k, Num n) {
    return Num(k * n.v + 1);
}
int main() {
    Num a(4);
    Num b = 3 * a;
    cout << b.get();
    return 0;
}
```
(a) `13`
(b) `12`
(c) `7`
(d) Compiler error, `3 * a` is not allowed

**Q7.** Why must an expression like `2 + obj` be overloaded using a **friend** function?
(a) Friend functions are faster than member functions
(b) Member functions cannot return objects
(c) The left operand `2` is not an object, so it cannot call a member function
(d) The `+` operator can never be a member function

**Q8.** Conversion from a **basic type to a class type** is done using:
(a) A casting operator function like `operator int()`
(b) A destructor
(c) A friend function
(d) A constructor that takes one argument

**Q9.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Time {
    int h, m;
public:
    Time(int mins) {
        h = mins / 60;
        m = mins % 60;
    }
    void show() { cout << h << ":" << m; }
};
int main() {
    Time t = 130;
    t.show();
    return 0;
}
```
(a) `130:0`
(b) `2:10`
(c) `1:30`
(d) Compiler error, an `int` cannot be assigned to an object

**Q10.** Conversion from a **class type to a basic type** is done using:
(a) A constructor with one argument
(b) A copy constructor
(c) A casting operator function like `operator int()`
(d) The `sizeof` operator

**Q11.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Box {
    int l, b;
public:
    Box(int x, int y) { l = x; b = y; }
    operator int() { return l * b; }
};
int main() {
    Box bx(4, 5);
    int area = bx;
    cout << area + 1;
    return 0;
}
```
(a) `9`
(b) `20`
(c) Compiler error, an object cannot be assigned to an `int`
(d) `21`

**Q12.** Which statement about a casting operator function (like `operator float()`) is TRUE?
(a) It has no return type written, takes no arguments, and must be a member function
(b) It must have the return type `void`
(c) It must take exactly one argument
(d) It must be a friend function

**Q13.** Inheritance represents which kind of relationship?
(a) "has-a"
(b) "is-a"
(c) "uses-a"
(d) "part-of"

**Q14.** What happens when this program is compiled?
```cpp
#include <iostream>
using namespace std;
class A {
    int x = 5;
};
class B : public A {
public:
    void show() { cout << x; }
};
int main() {
    B b;
    b.show();
    return 0;
}
```
(a) It prints `5`
(b) It prints `0`
(c) Compiler error, `x` is private in `A`
(d) It prints a garbage value

**Q15.** In **protected** inheritance (`class D : protected B`), the **public** members of `B`
become ______ in `D`.
(a) public
(b) private
(c) not accessible
(d) protected

**Q16.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class A {
public:
    A()  { cout << "A"; }
    ~A() { cout << "a"; }
};
class B : public A {
public:
    B()  { cout << "B"; }
    ~B() { cout << "b"; }
};
class C : public B {
public:
    C()  { cout << "C"; }
    ~C() { cout << "c"; }
};
int main() {
    C obj;
    return 0;
}
```
(a) `CBAabc`
(b) `ABCabc`
(c) `ABCcba`
(d) `ABC`

**Q17.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class A {
public:
    A() { cout << "A"; }
};
class B {
public:
    B() { cout << "B"; }
};
class C : public B, public A {
public:
    C() { cout << "C"; }
};
int main() {
    C obj;
    return 0;
}
```
(a) `ABC`
(b) `BAC`
(c) `CBA`
(d) `CAB`

**Q18.** What is the output of this program?
```cpp
#include <iostream>
using namespace std;
class Base {
public:
    void show() { cout << "B"; }
};
class Derived : public Base {
public:
    void show() { cout << "D"; }
};
int main() {
    Derived d;
    d.show();
    d.Base::show();
    return 0;
}
```
(a) `DB`
(b) `BD`
(c) `DD`
(d) Compiler error, `show()` is ambiguous

**Q19.** A **virtual base class** is used to:
(a) Make all functions of the base class virtual
(b) Stop a class from being inherited
(c) Call the derived class constructor before the base class constructor
(d) Keep only one copy of the grandparent class in diamond (hybrid) inheritance

**Q20.** A `Car` class has a member object `Engine eng;`. When a `Car` object is destroyed, its
engine is also destroyed. This relationship is called:
(a) Composition
(b) Aggregation
(c) Multiple inheritance
(d) Operator overloading

---

# Answer Key

| Q | Ans | Q | Ans |
|---|---|---|---|
| 1 | c | 11 | d |
| 2 | b | 12 | a |
| 3 | a | 13 | b |
| 4 | d | 14 | c |
| 5 | b | 15 | d |
| 6 | a | 16 | c |
| 7 | c | 17 | b |
| 8 | d | 18 | a |
| 9 | b | 19 | d |
| 10 | c | 20 | a |
