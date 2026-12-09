# C++ — Unit 6

Simple notes for all Unit 6 topics.
For each topic: **what it is → a program → one practice question.**

Answers to all practice questions are at the [end of this file](#answers).

**How to run any program:**

```bash
g++ program.cpp -o program
./program
```

**Note:** some programs in this unit use C++11 features (like `vector<int> v = {1, 2, 3};` and the
range-based `for (int x : v)` loop). If your compiler is old and gives an error, compile with:
`g++ -std=c++11 program.cpp -o program`

### Topics

53. [Basics of exception handling, exception handling mechanism](#53-basics-of-exception-handling-exception-handling-mechanism)
54. [Throwing mechanism](#54-throwing-mechanism)
55. [Catching mechanism](#55-catching-mechanism)
56. [Rethrowing an exception](#56-rethrowing-an-exception)
57. [Function template](#57-function-template)
58. [Class template](#58-class-template)
59. [Class template with inheritance](#59-class-template-with-inheritance)
60. [Introduction to STL: containers, algorithms and iterators](#60-introduction-to-stl-containers-algorithms-and-iterators)
61. [Container: vector](#61-container-vector)
62. [Container: list](#62-container-list)

---

## 53. Basics of exception handling, exception handling mechanism

**What it is**

An **exception** is a problem that happens **while the program is running** (at run time), like:

- dividing a number by zero
- opening a file that does not exist
- using an array index that is out of range
- not enough memory for `new`

Without handling, such a problem can **crash** the program. **Exception handling** means catching
the problem and dealing with it, so the program does not stop suddenly.

| Type of error     | When it is found        | Example                           |
| ----------------- | ----------------------- | --------------------------------- |
| Compile-time error | while compiling        | missing `;`, wrong spelling       |
| Run-time error (exception) | while running | divide by zero, wrong input     |

**The mechanism — three keywords**

| Keyword | Work                                                                     |
| ------- | ------------------------------------------------------------------------ |
| `try`   | a block that holds the code which **may** cause an error                 |
| `throw` | **reports** (raises) the error — it sends a value out of the try block   |
| `catch` | a block that **receives** the thrown value and **handles** the error     |

```cpp
try {
    // risky code
    if (problem)
        throw value;          // jump straight to the matching catch
    // these lines are SKIPPED when throw runs
}
catch (type x) {
    // handle the error
}
// program continues here
```

**How it works (the flow)**

```
   try block
  +-------------------+
  | statement 1       |
  | throw value; -----+------+     (rest of the try block is skipped)
  | statement 2       |      |
  +-------------------+      v
                        catch (type x) { ... }   <- runs only if an exception was thrown
                             |
                             v
                   code after try-catch          <- program goes on normally
```

1. The code inside `try` runs normally.
2. If no exception is thrown, all `catch` blocks are **skipped**.
3. If `throw` runs, the rest of the `try` block is **skipped**, and control jumps to the `catch`
   block whose type **matches** the thrown value.
4. After the `catch` block, the program continues with the code after it.
5. If **no** catch block matches, the program calls `terminate()` and stops (abnormal end).

**Program**

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 20;
    int values[2] = {4, 0};               // second value will cause an error

    for (int i = 0; i < 2; i++) {
        int b = values[i];
        cout << "Dividing " << a << " by " << b << endl;
        try {                                       // TRY: code that may cause an error
            if (b == 0)
                throw b;                            // THROW: report the error
            cout << "Result = " << a / b << endl;   // skipped when an exception is thrown
        }
        catch (int x) {                             // CATCH: handle the error
            cout << "Error: cannot divide by " << x << endl;
        }
        cout << "After try-catch" << endl << endl;
    }
    cout << "Program ended normally" << endl;
    return 0;
}
```

**Output**

```
Dividing 20 by 4
Result = 5
After try-catch

Dividing 20 by 0
Error: cannot divide by 0
After try-catch

Program ended normally
```

The second time, `throw` ran, so `Result = ...` was **skipped**, but the program did **not** crash.

**Practice question**

**Q53.** What is an exception? Explain the work of `try`, `throw` and `catch`. What happens if an
exception is thrown but no `catch` block matches it?

---

## 54. Throwing mechanism

**What it is**

`throw` is used to **raise** an exception. Its general form is:

```cpp
throw value;          // value can be of ANY type
```

**What can be thrown?**

| Thrown value               | Example                                | Caught by                     |
| -------------------------- | -------------------------------------- | ----------------------------- |
| `int`, `double`, `char`    | `throw 10;`  `throw 2.5;`  `throw 'X';` | `catch (int x)` etc.          |
| String literal             | `throw "Age is negative";`             | `catch (const char *msg)`     |
| `string` object            | `throw string("Error");`               | `catch (string s)`            |
| Object of your own class   | `throw LowBalance(2000);`              | `catch (LowBalance e)`        |
| Standard exception         | `throw runtime_error("Oops");`         | `catch (runtime_error &e)`    |

**Throwing from a function** — `throw` does not have to be written directly inside `try`. It can be
inside a function that is **called** from the `try` block. The function stops right there, and
the exception goes back to the caller's `catch` block.

```
main():  try { withdraw(...); }  <-----+
                                       |  exception travels back
withdraw():  throw LowBalance(2000); --+  (rest of withdraw() is skipped)
```

**Objects as exceptions** — throwing an object of a class is very useful, because the object can
carry **more information** about the error (like how much money was short).

**Standard exceptions** — C++ already has some exception classes in the header `<stdexcept>`, like
`runtime_error`, `out_of_range` and `invalid_argument`. All of them are based on the class
`exception`. Their member function **`what()`** returns the error message.

**Note — limiting what a function throws:** old C++ allowed `void f() throw(int)` to list which
types a function may throw. This is **deprecated** (old) now and removed in new C++. Modern C++ uses
`noexcept` to say "this function throws **nothing**": `void f() noexcept { }`.

**Program**

```cpp
#include <iostream>
#include <string>
#include <stdexcept>
using namespace std;

// A class whose objects are thrown as exceptions
class LowBalance {
public:
    int shortBy;
    LowBalance(int s) { shortBy = s; }
};

// Throwing from a FUNCTION - the caller catches it
void withdraw(int balance, int amount) {
    if (amount > balance)
        throw LowBalance(amount - balance);         // throw an OBJECT
    cout << "Withdrawn " << amount << ", left " << balance - amount << endl;
}

void checkAge(int age) {
    if (age < 0)
        throw "Age cannot be negative";             // throw a string literal (const char*)
    if (age > 150)
        throw age;                                  // throw an int
    cout << "Age " << age << " is valid" << endl;
}

int main() {
    // 1. Throwing different types from a function
    try {
        checkAge(25);
        checkAge(-5);                               // throws here
        checkAge(30);                               // never runs
    }
    catch (const char *msg) {
        cout << "Caught const char*: " << msg << endl;
    }

    try {
        checkAge(200);
    }
    catch (int a) {
        cout << "Caught int: " << a << " is too big" << endl;
    }

    // 2. Throwing an object of a class
    try {
        withdraw(5000, 2000);
        withdraw(5000, 7000);
    }
    catch (LowBalance e) {
        cout << "Caught LowBalance: short by " << e.shortBy << endl;
    }

    // 3. Throwing a standard exception (from <stdexcept>)
    try {
        throw runtime_error("Something went wrong");
    }
    catch (runtime_error &e) {
        cout << "Caught runtime_error: " << e.what() << endl;
    }
    return 0;
}
```

**Output**

```
Age 25 is valid
Caught const char*: Age cannot be negative
Caught int: 200 is too big
Withdrawn 2000, left 3000
Caught LowBalance: short by 2000
Caught runtime_error: Something went wrong
```

`checkAge(30)` never ran — once `checkAge(-5)` threw, the rest of that `try` block was skipped.

**Practice question**

**Q54.** Write a class `InvalidMarks` that stores the wrong marks. Write a function
`checkMarks(int m)` that throws an `InvalidMarks` object if `m` is not between 0 and 100. Call it
from `main()` with 85 and 120, and catch the exception.

---

## 55. Catching mechanism

**What it is**

A `catch` block is the **exception handler**. It looks like a small function with one parameter:

```cpp
catch (int x) { ... }      // handles exceptions of type int
```

**Multiple catch blocks** — one `try` can have **many** `catch` blocks, one for each type. When an
exception is thrown, C++ checks the catch blocks **from top to bottom** and runs the **first one
that matches**. Only **one** catch block runs; the others are skipped.

```cpp
try { ... }
catch (int x)    { ... }   // checked 1st
catch (double d) { ... }   // checked 2nd
catch (...)      { ... }   // checked last - catches ANYTHING
```

**Catch-all: `catch(...)`** — the three dots mean "any type". It catches **every** exception that
was not caught by the blocks above it. It must be the **last** catch block (if it is written first,
the blocks after it can never run — the compiler gives an error).

**Rules of matching**

| Rule                                   | Meaning                                                                          |
| -------------------------------------- | -------------------------------------------------------------------------------- |
| Type must match exactly                | `throw 5;` (int) is **not** caught by `catch (double)` — no automatic conversion |
| Base class catches derived objects     | `catch (Base &b)` also catches a thrown `Derived` object                        |
| Order matters                          | put **derived** class catch **before** base class catch, and `catch(...)` at the end |
| Catch by reference                     | `catch (Base &b)` is better — no extra copy is made                              |

**Why derived first?** If `catch (Base &)` comes first, it will catch the `Derived` object too, so
the `catch (Derived &)` block below it will **never** run (the compiler only gives a warning).

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

void test(int n) {
    try {
        if (n == 1) throw 10;                 // int
        if (n == 2) throw 2.5;                // double
        if (n == 3) throw 'X';                // char
        if (n == 4) throw string("hello");    // string
        cout << "n = " << n << ": no exception" << endl;
    }
    catch (int x) {
        cout << "n = " << n << ": caught int " << x << endl;
    }
    catch (double d) {
        cout << "n = " << n << ": caught double " << d << endl;
    }
    catch (char c) {
        cout << "n = " << n << ": caught char " << c << endl;
    }
    catch (...) {                             // CATCH-ALL: must be the LAST one
        cout << "n = " << n << ": caught by catch(...)" << endl;
    }
}

class Base { };
class Derived : public Base { };

int main() {
    for (int n = 0; n <= 4; n++)
        test(n);
    cout << endl;

    // ORDER: derived class catch must come BEFORE base class catch
    try {
        throw Derived();
    }
    catch (Derived &d) {
        cout << "Caught Derived" << endl;
    }
    catch (Base &b) {
        cout << "Caught Base" << endl;
    }

    // NO type conversion: an int is NOT caught by catch(double)
    try {
        throw 5;
    }
    catch (double d) {
        cout << "Caught as double" << endl;
    }
    catch (int i) {
        cout << "5 caught as int, not as double" << endl;
    }
    return 0;
}
```

**Output**

```
n = 0: no exception
n = 1: caught int 10
n = 2: caught double 2.5
n = 3: caught char X
n = 4: caught by catch(...)

Caught Derived
5 caught as int, not as double
```

There is no `catch (string)` block, so the `string` was caught by `catch(...)`.

**Practice question**

**Q55.** Write a function `test(int x)` that throws an `int` if `x` is negative, a `string` if `x`
is 0, and a `double` if `x` is more than 100. Use a `catch` block for `int`, one for `string`, and
a `catch(...)` for everything else. Call it with -1, 0, 500 and 50.

---

## 56. Rethrowing an exception

**What it is**

Sometimes a `catch` block can handle an error only **partly** (for example, print a message or
free memory), and wants to **pass the same exception on** to an outer `try-catch` (usually the
caller). This is called **rethrowing**.

To rethrow, write `throw` **alone**, with no value, inside a `catch` block:

```cpp
catch (int x) {
    cout << "Partly handled here";
    throw;                 // RETHROW the same exception to the outer level
}
```

```
main():    try { divide(10, 0); }  catch (int x) { ... }   <-- 2. outer catch gets it
                     |                                          ^
                     v                                          |
divide():  try { throw b; }  catch (int x) { throw; } ----------+
                               1. inner catch handles it partly, then rethrows
```

**Points to remember**

- `throw;` (without a value) can be used **only inside a catch block** (or a function called from
  it). It throws the **same** exception object again — not a copy with a new value.
- A rethrown exception is **not** caught by the same `try-catch` again. It goes to the **next
  outer** `try` block.
- After `throw;`, the rest of that catch block and the function is skipped.
- You can also throw a **different** exception from a catch block (`throw 'E';`) — that is a
  new throw, not a rethrow.

**Program**

```cpp
#include <iostream>
using namespace std;

void divide(int a, int b) {
    try {
        if (b == 0)
            throw b;
        cout << "Result = " << a / b << endl;
    }
    catch (int x) {
        cout << "divide(): caught error, rethrowing it" << endl;
        throw;                                  // RETHROW the same exception
    }
    cout << "End of divide()" << endl;         // skipped after a rethrow
}

int main() {
    try {
        divide(10, 2);
        divide(10, 0);
    }
    catch (int x) {
        cout << "main(): caught the rethrown exception, value = " << x << endl;
    }
    cout << endl;

    // Rethrow inside NESTED try blocks in the same function
    try {
        try {
            throw 'E';
        }
        catch (char c) {
            cout << "Inner catch: " << c << ", passing it out" << endl;
            throw;
        }
    }
    catch (char c) {
        cout << "Outer catch: " << c << endl;
    }
    cout << "Program ended normally" << endl;
    return 0;
}
```

**Output**

```
Result = 5
End of divide()
divide(): caught error, rethrowing it
main(): caught the rethrown exception, value = 0

Inner catch: E, passing it out
Outer catch: E
Program ended normally
```

**Practice question**

**Q56.** What is rethrowing an exception? Write a program in which a function `checkAge(int age)`
throws the age if it is less than 18, catches it itself, prints a message, and **rethrows** it so
that `main()` can handle it too.

---

## 57. Function template

**What it is**

Suppose we need a function `getMax()` for `int`, `double` and `char`. Without templates we must
write **three** overloaded functions with the **same** code — only the type changes.

A **template** lets us write the code **once** with a **placeholder type** `T`. The compiler makes
the real function for each type when we use it. This is called **generic programming**.

```cpp
template <class T>          // T is a type parameter (typename T also works)
T getMax(T a, T b) {
    return (a > b) ? a : b;
}
```

- `template <class T>` and `template <typename T>` mean the **same** thing.
- `getMax(3, 7)` — the compiler sees two `int`s, so it makes `getMax` with `T = int`.
- `getMax<double>(3, 4.5)` — here we **tell** the type ourselves (explicit type).

```
             template <class T> T getMax(T a, T b)
                           |
        +------------------+------------------+
        v                  v                  v
 getMax(3, 7)      getMax(2.5, 1.5)    getMax('a', 'z')
  T = int           T = double          T = char
 (compiler makes a separate function for each type)
```

**Two or more type parameters** — `template <class T1, class T2>` — useful when the arguments are of
different types.

**Overloading a function template** — a template can be overloaded with another template or with a
**normal** function of the same name. If a normal function is an **exact match**, the compiler
prefers the normal function over the template.

**Note:** `getMax(3, 4.5)` gives an **error** — `T` cannot be both `int` and `double`. Write
`getMax<double>(3, 4.5)` instead.

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

// FUNCTION TEMPLATE - one function for any type T
template <class T>
T getMax(T a, T b) {
    return (a > b) ? a : b;
}

template <typename T>
void swapValues(T &a, T &b) {
    T temp = a;
    a = b;
    b = temp;
}

// TWO type parameters
template <class T1, class T2>
void showPair(T1 a, T2 b) {
    cout << "(" << a << ", " << b << ")" << endl;
}

// OVERLOADING a template with a normal function
template <class T>
void print(T x) {
    cout << "Template print: " << x << endl;
}
void print(int x) {
    cout << "Normal print  : " << x << endl;
}

int main() {
    cout << "getMax(3, 7)       = " << getMax(3, 7) << endl;        // T = int
    cout << "getMax(2.5, 1.5)   = " << getMax(2.5, 1.5) << endl;    // T = double
    cout << "getMax('a', 'z')   = " << getMax('a', 'z') << endl;    // T = char
    cout << "getMax<double>(3, 4.5) = " << getMax<double>(3, 4.5) << endl;  // T given

    string s1 = "apple", s2 = "mango";
    swapValues(s1, s2);
    cout << "After swap: s1 = " << s1 << ", s2 = " << s2 << endl;

    showPair(1, "one");
    showPair(2.5, 'X');

    print(10);          // exact match -> normal function wins
    print(10.5);        // double -> template
    print("hi");        // const char* -> template
    return 0;
}
```

**Output**

```
getMax(3, 7)       = 7
getMax(2.5, 1.5)   = 2.5
getMax('a', 'z')   = z
getMax<double>(3, 4.5) = 4.5
After swap: s1 = mango, s2 = apple
(1, one)
(2.5, X)
Normal print  : 10
Template print: 10.5
Template print: hi
```

**Practice question**

**Q57.** Write a function template `findLargest(T arr[], int n)` that returns the largest element
of an array. Test it with an `int` array, a `double` array and a `char` array.

---

## 58. Class template

**What it is**

A **class template** is a class written with a placeholder type `T`. One class template can make
classes for `int`, `double`, `string`, etc. (For example, a `Stack` that can store any type.)

```cpp
template <class T>
class Box {
    T value;                // the type of value is decided later
public:
    Box(T v) { value = v; }
    T get() { return value; }
};
```

**Creating objects** — for a class template, you **must** give the type in `< >` when creating an
object:

```cpp
Box<int> b1(50);            // T = int
Box<string> b3("Hello");    // T = string
```

**Member function outside the class** — write the `template` line again, and use `Box<T>::`:

```cpp
template <class T>
void Box<T>::show() { ... }
```

**More features**

| Feature                     | Example                                    |
| --------------------------- | ------------------------------------------ |
| Two type parameters         | `template <class T1, class T2> class Pair` |
| Non-type parameter (a value) | `template <class T, int SIZE> class Array` → `Array<int, 5>` |
| Default template argument   | `template <class T = int, int SIZE = 3>` → `Array<>` uses `int` and `3` |

| Function template                                 | Class template                                  |
| ------------------------------------------------- | ----------------------------------------------- |
| makes many functions from one code                | makes many classes from one code                |
| type is usually found **automatically** from the arguments | type must be **given** in `< >`: `Box<int>` |

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

// CLASS TEMPLATE with one type parameter
template <class T>
class Box {
    T value;
public:
    Box(T v) { value = v; }
    T get() { return value; }
    void show();                         // defined outside the class
};

// Member function defined OUTSIDE the class template
template <class T>
void Box<T>::show() {
    cout << "Box holds: " << value << endl;
}

// CLASS TEMPLATE with two type parameters
template <class T1, class T2>
class Pair {
    T1 first;
    T2 second;
public:
    Pair(T1 a, T2 b) : first(a), second(b) { }
    void show() { cout << "Pair: " << first << " and " << second << endl; }
};

// Non-type parameter (a fixed number) and a DEFAULT type
template <class T = int, int SIZE = 3>
class Array {
    T arr[SIZE];
public:
    void fill(T start) {
        for (int i = 0; i < SIZE; i++)
            arr[i] = start + i;
    }
    void show() {
        for (int i = 0; i < SIZE; i++)
            cout << arr[i] << " ";
        cout << endl;
    }
};

int main() {
    Box<int> b1(50);                     // T = int
    Box<double> b2(3.75);                // T = double
    Box<string> b3("Hello");             // T = string
    b1.show();
    b2.show();
    b3.show();
    cout << "b1.get() + 10 = " << b1.get() + 10 << endl;

    Pair<string, int> p1("Roll", 101);
    Pair<char, double> p2('A', 9.5);
    p1.show();
    p2.show();

    Array<int, 5> a1;                    // 5 ints
    a1.fill(10);
    cout << "Array<int, 5> : ";
    a1.show();

    Array<> a2;                          // defaults: int, size 3
    a2.fill(1);
    cout << "Array<>       : ";
    a2.show();
    return 0;
}
```

**Output**

```
Box holds: 50
Box holds: 3.75
Box holds: Hello
b1.get() + 10 = 60
Pair: Roll and 101
Pair: A and 9.5
Array<int, 5> : 10 11 12 13 14
Array<>       : 1 2 3
```

**Practice question**

**Q58.** Write a class template `Stack<T>` that uses an array of size 5, with functions `push()`,
`pop()` and `isEmpty()`. Create one stack of `int` and one of `char`, push 3 values in each, and
pop and print all of them.

---

## 59. Class template with inheritance

**What it is**

Class templates can take part in **inheritance** just like normal classes. There are three common
cases:

| Case | Base class                | Derived class             | Example                                              |
| ---- | ------------------------- | ------------------------- | ---------------------------------------------------- |
| 1    | template                  | template                  | `template <class T> class Derived : public Base<T>`  |
| 2    | template (with a fixed type) | normal class           | `class IntChild : public Base<int>`                  |
| 3    | normal class              | template                  | `template <class T> class Square : public Shape`     |

```
   Base<T>              Base<int>              Shape (normal)
      ^                     ^                      ^
      |                     |                      |
  Derived<T>          IntChild (normal)       Square<T>
   Case 1                Case 2                 Case 3
```

**Important points**

- The base class must be written **with its type**: `Base<T>` or `Base<int>`, never just `Base`.
- The derived constructor calls the base constructor in the initializer list: `: Base<T>(d)`.
- In **case 1**, inside the derived template, members of the base (`data`, `showBase()`) must be
  used with **`this->`** (like `this->data`), or as `Base<T>::data`. Without it the compiler says
  it cannot find them. (In case 2 this is not needed, because `Base<int>` is a fixed, known class.)

**Program**

```cpp
#include <iostream>
#include <string>
using namespace std;

// Base class template
template <class T>
class Base {
protected:
    T data;
public:
    Base(T d) : data(d) { }
    void showBase() { cout << "Base data: " << data << endl; }
};

// CASE 1: template class derived from a template class
template <class T>
class Derived : public Base<T> {
    T extra;
public:
    Derived(T d, T e) : Base<T>(d), extra(e) { }     // call base constructor
    void showAll() {
        this->showBase();                             // this-> needed for base members
        cout << "Derived extra: " << extra
             << ", sum = " << this->data + extra << endl;
    }
};

// CASE 2: normal class derived from a FIXED type of the template (Base<int>)
class IntChild : public Base<int> {
public:
    IntChild(int d) : Base<int>(d) { }
    void doubleIt() { cout << "Double of data: " << data * 2 << endl; }
};

// CASE 3: template class derived from a normal class
class Shape {
public:
    void info() { cout << "I am a shape" << endl; }
};

template <class T>
class Square : public Shape {
    T side;
public:
    Square(T s) : side(s) { }
    T area() { return side * side; }
};

int main() {
    cout << "-- Case 1: Derived<int> --" << endl;
    Derived<int> d1(10, 5);
    d1.showAll();

    cout << "-- Case 1: Derived<string> --" << endl;
    Derived<string> d2("Hello ", "World");
    d2.showAll();

    cout << "-- Case 2: IntChild --" << endl;
    IntChild c(7);
    c.showBase();
    c.doubleIt();

    cout << "-- Case 3: Square<double> --" << endl;
    Square<double> sq(2.5);
    sq.info();
    cout << "Area = " << sq.area() << endl;
    return 0;
}
```

**Output**

```
-- Case 1: Derived<int> --
Base data: 10
Derived extra: 5, sum = 15
-- Case 1: Derived<string> --
Base data: Hello
Derived extra: World, sum = Hello World
-- Case 2: IntChild --
Base data: 7
Double of data: 14
-- Case 3: Square<double> --
I am a shape
Area = 6.25
```

For `string`, `+` joins the two strings, so the "sum" is `Hello World`. The same template code
works for both `int` and `string`.

**Practice question**

**Q59.** Write a base class template `Shape<T>` with a protected member `dim`. Derive a class
template `Circle<T>` from it with a function `area()`. Create `Circle<int>` and `Circle<double>`
objects and print their areas. Why is `this->dim` used inside `Circle`?

---

## 60. Introduction to STL: containers, algorithms and iterators

**What it is**

The **Standard Template Library (STL)** is a ready-made library of **class templates and function
templates** that comes with C++. It gives common data structures (array, linked list, stack,
queue...) and common operations (sort, search, count...) so we do not have to write them again.

STL has **three main parts**:

```
   CONTAINERS  <------  ITERATORS  ------>  ALGORITHMS
  (store data)       (connect them,      (work on data:
  vector, list        like pointers)      sort, find, count)
```

**1. Containers** — objects that **store** a collection of data.

| Type                  | Containers                                   | Header                |
| --------------------- | -------------------------------------------- | --------------------- |
| Sequence containers   | `vector`, `list`, `deque`                    | `<vector>`, `<list>`, `<deque>` |
| Associative containers (sorted) | `set`, `multiset`, `map`, `multimap` | `<set>`, `<map>`     |
| Container adapters    | `stack`, `queue`, `priority_queue`           | `<stack>`, `<queue>`  |

- **Sequence** — elements are kept in the order you add them.
- **Associative** — elements are kept **sorted** by key, fast searching.
- **Adapters** — built on top of another container, give a limited set of operations.

**2. Algorithms** — ready-made **function templates** (header `<algorithm>`) that work on a
**range** of elements, given by two iterators: `[begin, end)` — from `begin` up to **but not
including** `end`.

| Algorithm                       | Work                                                     |
| ------------------------------- | -------------------------------------------------------- |
| `sort(b, e)`                    | sorts in increasing order                                |
| `reverse(b, e)`                 | reverses the order                                       |
| `find(b, e, x)`                 | returns an iterator to `x`, or `e` (end) if not found    |
| `count(b, e, x)`                | how many times `x` appears                               |
| `max_element(b, e)` / `min_element(b, e)` | iterator to the largest / smallest element     |
| `accumulate(b, e, 0)`           | sum of all elements (header `<numeric>`)                 |

**3. Iterators** — objects that **point to** elements of a container, and work **like pointers**.

| Code                   | Meaning                                                     |
| ---------------------- | ----------------------------------------------------------- |
| `v.begin()`            | iterator to the **first** element                           |
| `v.end()`              | iterator to the place **after the last** element (not a real element) |
| `*it`                  | the element the iterator points to                          |
| `++it`                 | move to the next element                                    |
| `vector<int>::iterator it;` | declaring an iterator for a `vector<int>`              |

```
  v:     [ 40 ][ 10 ][ 30 ][ 10 ][ 20 ]
            ^                            ^
        v.begin()                     v.end()   (one past the last)
```

Because algorithms use iterators, **one** `sort()` works for a vector, a normal array (a pointer is
also an iterator) and more.

**Program**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>     // sort, reverse, find, count, max_element, min_element
#include <numeric>       // accumulate
using namespace std;

int main() {
    // CONTAINER - a vector that stores ints
    vector<int> v;
    v.push_back(40);
    v.push_back(10);
    v.push_back(30);
    v.push_back(10);
    v.push_back(20);

    // ITERATOR - walk through the container
    cout << "Using iterator   : ";
    vector<int>::iterator it;
    for (it = v.begin(); it != v.end(); ++it)
        cout << *it << " ";                    // *it = the element
    cout << endl;

    // ALGORITHMS - work on a range [begin, end)
    sort(v.begin(), v.end());
    cout << "After sort       : ";
    for (it = v.begin(); it != v.end(); ++it)
        cout << *it << " ";
    cout << endl;

    reverse(v.begin(), v.end());
    cout << "After reverse    : ";
    for (it = v.begin(); it != v.end(); ++it)
        cout << *it << " ";
    cout << endl;

    cout << "count of 10      : " << count(v.begin(), v.end(), 10) << endl;
    cout << "max element      : " << *max_element(v.begin(), v.end()) << endl;
    cout << "min element      : " << *min_element(v.begin(), v.end()) << endl;
    cout << "sum (accumulate) : " << accumulate(v.begin(), v.end(), 0) << endl;

    it = find(v.begin(), v.end(), 30);
    if (it != v.end())
        cout << "30 found at index: " << it - v.begin() << endl;
    it = find(v.begin(), v.end(), 99);
    if (it == v.end())
        cout << "99 not found (find returned end())" << endl;

    // Algorithms also work on normal arrays (a pointer works like an iterator)
    int arr[5] = {5, 3, 9, 1, 7};
    sort(arr, arr + 5);
    cout << "Sorted array     : ";
    for (int i = 0; i < 5; i++)
        cout << arr[i] << " ";
    cout << endl;
    return 0;
}
```

**Output**

```
Using iterator   : 40 10 30 10 20
After sort       : 10 10 20 30 40
After reverse    : 40 30 20 10 10
count of 10      : 2
max element      : 40
min element      : 10
sum (accumulate) : 110
30 found at index: 1
99 not found (find returned end())
Sorted array     : 1 3 5 7 9
```

**Practice question**

**Q60.** What is STL? Name its three main parts and explain each in one or two lines with an
example. What does `find()` return when the element is not found?

---

## 61. Container: vector

**What it is**

A **vector** is a **dynamic array** — an array that **grows and shrinks by itself** when you add or
remove elements. Header: **`<vector>`**.

- Elements are stored **next to each other** in memory (like an array).
- So any element can be reached **directly** by index: `v[i]` — **fast random access**.
- Adding/removing at the **end** is fast. Adding/removing in the **middle or front** is slow,
  because the elements after it have to be shifted.

**Creating a vector**

```cpp
vector<int> v;                 // empty vector of int
vector<int> a(4, 7);           // 4 elements, all 7  -> 7 7 7 7
vector<int> b = {5, 6, 7};     // with values (C++11)
```

**Common member functions**

| Function             | Work                                                          |
| -------------------- | ------------------------------------------------------------- |
| `push_back(x)`       | add `x` at the **end**                                        |
| `pop_back()`         | remove the **last** element                                   |
| `size()`             | number of elements                                            |
| `empty()`            | `true` (1) if the vector has no elements                      |
| `v[i]`               | element at index `i` (**no** range check)                     |
| `at(i)`              | element at index `i` — **checks** the range, throws `out_of_range` if wrong |
| `front()` / `back()` | first / last element                                          |
| `insert(it, x)`      | insert `x` **before** the position `it` (e.g. `v.begin() + 1`) |
| `erase(it)`          | remove the element at position `it`                           |
| `clear()`            | remove **all** elements (size becomes 0)                      |
| `begin()` / `end()`  | iterators to the first element / one past the last            |

```
push_back(40):   [10][20][30]      ->  [10][20][30][40]
pop_back():      [10][20][30][40]  ->  [10][20][30]
insert(begin()+1, 15):  [10][20][30] -> [10][15][20][30]   (20, 30 shift right)
```

**Program**

```cpp
#include <iostream>
#include <vector>
#include <stdexcept>
using namespace std;

void show(vector<int> &v) {
    for (int i = 0; i < (int)v.size(); i++)
        cout << v[i] << " ";
    cout << "  (size " << v.size() << ")" << endl;
}

int main() {
    vector<int> v;                         // empty vector
    cout << "empty() at start : " << v.empty() << endl;

    v.push_back(10);                       // add at the end
    v.push_back(20);
    v.push_back(30);
    v.push_back(40);
    cout << "After push_back  : "; show(v);

    v.pop_back();                          // remove the last element
    cout << "After pop_back   : "; show(v);

    cout << "front = " << v.front() << ", back = " << v.back()
         << ", v[1] = " << v[1] << ", v.at(2) = " << v.at(2) << endl;

    v.insert(v.begin() + 1, 15);           // insert 15 at index 1
    cout << "After insert     : "; show(v);

    v.erase(v.begin());                    // erase the first element
    cout << "After erase      : "; show(v);

    v[0] = 99;                             // change an element
    cout << "After v[0] = 99  : "; show(v);

    // at() checks the index, [] does not
    try {
        cout << v.at(10) << endl;
    }
    catch (out_of_range &e) {
        cout << "at(10) threw out_of_range" << endl;
    }

    // Other ways to create a vector
    vector<int> a(4, 7);                   // 4 elements, all 7
    cout << "vector<int> a(4, 7) : "; show(a);

    vector<int> b = {5, 6, 7};             // initializer list (C++11)
    cout << "Range-based for loop: ";
    for (int x : b)
        cout << x << " ";
    cout << endl;

    v.clear();                             // remove everything
    cout << "After clear, size = " << v.size()
         << ", empty() = " << v.empty() << endl;
    return 0;
}
```

**Output**

```
empty() at start : 1
After push_back  : 10 20 30 40   (size 4)
After pop_back   : 10 20 30   (size 3)
front = 10, back = 30, v[1] = 20, v.at(2) = 30
After insert     : 10 15 20 30   (size 4)
After erase      : 15 20 30   (size 3)
After v[0] = 99  : 99 20 30   (size 3)
at(10) threw out_of_range
vector<int> a(4, 7) : 7 7 7 7   (size 4)
Range-based for loop: 5 6 7
After clear, size = 0, empty() = 1
```

(Exception handling from topic 53 is used here — `at()` throws `out_of_range` for a wrong index.)

**Practice question**

**Q61.** Write a program that stores the marks of 5 students in a `vector<int>` using
`push_back()`. Print the count, sum and average. Then sort the vector and print the lowest and the
highest marks using `front()` and `back()`.

---

## 62. Container: list

**What it is**

A **list** is an STL container that works as a **doubly linked list**. Header: **`<list>`**.

- Each element is stored in a separate **node**, which has a link to the **previous** and the
  **next** node. The nodes are **not** next to each other in memory.
- Adding/removing at the **front, end or middle** is **fast** — only the links change, nothing is
  shifted.
- There is **no index**: `l[2]` and `l.at(2)` do **not** exist. To reach an element, you must walk
  with an iterator from the start (`++it`). Also `it + 1` does not work — use `++it`.

```
        +------+     +------+     +------+
NULL <- | 10   | <-> | 20   | <-> | 30   | -> NULL
        +------+     +------+     +------+
          ^                           ^
       front()                     back()
```

**Common member functions**

| Function                      | Work                                                           |
| ----------------------------- | -------------------------------------------------------------- |
| `push_back(x)` / `push_front(x)` | add at the end / at the **front**                           |
| `pop_back()` / `pop_front()`  | remove from the end / from the **front**                       |
| `front()` / `back()`          | first / last element                                           |
| `size()`, `empty()`, `clear()` | same as vector                                                |
| `insert(it, x)`               | insert `x` before the position `it`                            |
| `erase(it)`                   | remove the element at position `it`                            |
| `remove(x)`                   | remove **all** elements equal to `x`                           |
| `sort()`                      | sort the list (list has its **own** `sort()`; the `sort()` from `<algorithm>` does not work on a list) |
| `reverse()`                   | reverse the list                                               |
| `unique()`                    | remove **consecutive** duplicate elements (keeps one)          |

**vector vs list**

| vector                                         | list                                            |
| ---------------------------------------------- | ----------------------------------------------- |
| dynamic **array**                              | **doubly linked list**                          |
| elements next to each other in memory          | nodes anywhere in memory, joined by links       |
| random access with `[]` and `at()` — fast      | **no** `[]` / `at()`; walk with an iterator     |
| insert/delete at the end is fast; in the middle/front is slow (shifting) | insert/delete **anywhere** is fast (no shifting) |
| has `push_back()` but **no** `push_front()`    | has both `push_back()` and `push_front()`       |
| use `sort(v.begin(), v.end())`                 | use `l.sort()`                                  |
| less memory per element                        | more memory (two links in every node)           |

**Program**

```cpp
#include <iostream>
#include <list>
using namespace std;

void show(list<int> &l) {
    list<int>::iterator it;
    for (it = l.begin(); it != l.end(); ++it)
        cout << *it << " ";
    cout << "  (size " << l.size() << ")" << endl;
}

int main() {
    list<int> l;

    l.push_back(30);                       // add at the end
    l.push_back(40);
    l.push_front(20);                      // add at the FRONT (vector cannot do this fast)
    l.push_front(10);
    cout << "After push_back/push_front : "; show(l);

    l.pop_front();                         // remove from the front
    l.pop_back();                          // remove from the end
    cout << "After pop_front/pop_back   : "; show(l);

    cout << "front = " << l.front() << ", back = " << l.back() << endl;

    // insert: move an iterator to the position, then insert
    list<int>::iterator it = l.begin();
    ++it;                                  // now at the 2nd element (no it + 1 for list)
    l.insert(it, 25);
    cout << "After insert 25            : "; show(l);

    l.push_back(5);
    l.push_back(20);
    l.push_back(20);
    cout << "More elements added        : "; show(l);

    l.remove(20);                          // removes ALL elements equal to 20
    cout << "After remove(20)           : "; show(l);

    l.sort();                              // list has its OWN sort()
    cout << "After sort                 : "; show(l);

    l.reverse();
    cout << "After reverse              : "; show(l);

    list<int> d = {1, 1, 2, 2, 2, 3, 1};
    d.unique();                            // removes consecutive duplicates
    cout << "unique() on 1 1 2 2 2 3 1  : "; show(d);
    return 0;
}
```

**Output**

```
After push_back/push_front : 10 20 30 40   (size 4)
After pop_front/pop_back   : 20 30   (size 2)
front = 20, back = 30
After insert 25            : 20 25 30   (size 3)
More elements added        : 20 25 30 5 20 20   (size 6)
After remove(20)           : 25 30 5   (size 3)
After sort                 : 5 25 30   (size 3)
After reverse              : 30 25 5   (size 3)
unique() on 1 1 2 2 2 3 1  : 1 2 3 1   (size 4)
```

`unique()` removed only the duplicates that were **side by side** — the last `1` stayed, because it
was not next to the other `1`s. (Sort first, then `unique()`, to remove all duplicates.)

**Practice question**

**Q62.** Give four differences between `vector` and `list`. Write a program that creates a
`list<string>` of 3 names, adds one name at the front and one at the back, sorts the list, and
prints it before and after sorting.

---

---

# Answers

**Q53.** An **exception** is a problem (error) that happens while the program is **running**, for
example dividing by zero, opening a missing file, or using a wrong index. If it is not handled, the
program may crash.

- **`try`** — a block that contains the code which may cause an error. Exceptions thrown inside it
  can be caught.
- **`throw`** — raises (reports) the exception by sending a value, like `throw 0;`. The rest of the
  `try` block is skipped and control jumps to a matching `catch`.
- **`catch`** — the block that receives the thrown value (if the type matches) and handles the
  error. After it finishes, the program continues after the `try-catch`.

If an exception is thrown and **no catch block matches** its type (in this function or in any
caller), C++ calls the function **`terminate()`**, which stops the program **abnormally**.

**Q54.**

```cpp
#include <iostream>
using namespace std;

class InvalidMarks {
public:
    int marks;
    InvalidMarks(int m) { marks = m; }
    void show() {
        cout << "Invalid marks: " << marks << " (must be 0 to 100)" << endl;
    }
};

void checkMarks(int m) {
    if (m < 0 || m > 100)
        throw InvalidMarks(m);          // throw an object
    cout << "Marks " << m << " accepted" << endl;
}

int main() {
    try {
        checkMarks(85);
        checkMarks(120);                // throws here
        checkMarks(40);                 // not reached
    }
    catch (InvalidMarks e) {
        e.show();
    }
    return 0;
}
```

Output:

```
Marks 85 accepted
Invalid marks: 120 (must be 0 to 100)
```

**Q55.**

```cpp
#include <iostream>
#include <string>
using namespace std;

void test(int x) {
    try {
        if (x < 0)
            throw x;                          // int
        if (x == 0)
            throw string("zero is not allowed");
        if (x > 100)
            throw 1.5 * x;                    // double
        cout << x << " is fine" << endl;
    }
    catch (int n) {
        cout << "int caught: " << n << " is negative" << endl;
    }
    catch (string s) {
        cout << "string caught: " << s << endl;
    }
    catch (...) {
        cout << "catch(...) caught some other type" << endl;
    }
}

int main() {
    test(-1);
    test(0);
    test(500);
    test(50);
    return 0;
}
```

Output:

```
int caught: -1 is negative
string caught: zero is not allowed
catch(...) caught some other type
50 is fine
```

The `double` thrown for 500 has no `catch (double)` block, so `catch(...)` handles it.

**Q56.** **Rethrowing** means a `catch` block handles an exception partly and then throws the
**same** exception again, using `throw;` with no value, so that an **outer** `try-catch` (usually in
the caller) can also handle it.

```cpp
#include <iostream>
using namespace std;

void checkAge(int age) {
    try {
        if (age < 18)
            throw age;
        cout << "Age " << age << ": can vote" << endl;
    }
    catch (int a) {
        cout << "checkAge(): age " << a << " is too low, rethrowing" << endl;
        throw;                                   // rethrow to the caller
    }
}

int main() {
    try {
        checkAge(20);
        checkAge(15);
    }
    catch (int a) {
        cout << "main(): handled the error for age " << a << endl;
    }
    return 0;
}
```

Output:

```
Age 20: can vote
checkAge(): age 15 is too low, rethrowing
main(): handled the error for age 15
```

**Q57.**

```cpp
#include <iostream>
using namespace std;

template <class T>
T findLargest(T arr[], int n) {
    T big = arr[0];
    for (int i = 1; i < n; i++)
        if (arr[i] > big)
            big = arr[i];
    return big;
}

int main() {
    int a[5] = {12, 45, 7, 33, 20};
    double b[4] = {2.5, 9.75, 1.25, 6.5};
    char c[3] = {'k', 'z', 'm'};
    cout << "Largest int    = " << findLargest(a, 5) << endl;
    cout << "Largest double = " << findLargest(b, 4) << endl;
    cout << "Largest char   = " << findLargest(c, 3) << endl;
    return 0;
}
```

Output:

```
Largest int    = 45
Largest double = 9.75
Largest char   = z
```

**Q58.**

```cpp
#include <iostream>
using namespace std;

template <class T>
class Stack {
    T arr[5];
    int top;
public:
    Stack() { top = -1; }
    void push(T x) {
        if (top == 4) {
            cout << "Stack full" << endl;
            return;
        }
        arr[++top] = x;
    }
    T pop() {
        return arr[top--];
    }
    bool isEmpty() { return top == -1; }
};

int main() {
    Stack<int> s1;
    s1.push(10);
    s1.push(20);
    s1.push(30);
    cout << "int stack  : ";
    while (!s1.isEmpty())
        cout << s1.pop() << " ";
    cout << endl;

    Stack<char> s2;
    s2.push('A');
    s2.push('B');
    s2.push('C');
    cout << "char stack : ";
    while (!s2.isEmpty())
        cout << s2.pop() << " ";
    cout << endl;
    return 0;
}
```

Output:

```
int stack  : 30 20 10
char stack : C B A
```

The same `Stack` code works for both `int` and `char`. Elements come out in reverse order
(Last In, First Out).

**Q59.**

```cpp
#include <iostream>
using namespace std;

template <class T>
class Shape {
protected:
    T dim;
public:
    Shape(T d) : dim(d) { }
};

template <class T>
class Circle : public Shape<T> {
public:
    Circle(T r) : Shape<T>(r) { }
    double area() {
        return 3.14 * this->dim * this->dim;     // this-> to reach base member
    }
};

int main() {
    Circle<int> c1(10);
    Circle<double> c2(1.5);
    cout << "Area of Circle<int>(10)     = " << c1.area() << endl;
    cout << "Area of Circle<double>(1.5) = " << c2.area() << endl;
    return 0;
}
```

Output:

```
Area of Circle<int>(10)     = 314
Area of Circle<double>(1.5) = 7.065
```

**Why `this->dim`?** The base class `Shape<T>` depends on the type `T`, which is not known until an
object is created. So, while reading the template, the compiler does **not** look inside the base
class for names. Writing `this->dim` (or `Shape<T>::dim`) tells the compiler that `dim` is a member
that will come from the base class. Writing just `dim` gives a compile error.

**Q60.** **STL (Standard Template Library)** is a library of ready-made class templates and function
templates in C++ for common data structures and operations. Its three main parts are:

1. **Containers** — objects that store a collection of data. Examples: `vector`, `list`, `deque`
   (sequence), `set`, `map` (associative), `stack`, `queue` (adapters).
2. **Algorithms** — ready-made functions in `<algorithm>` that work on a range of elements, like
   `sort()`, `reverse()`, `find()`, `count()`. Example: `sort(v.begin(), v.end());`
3. **Iterators** — objects that point to elements of a container and work like pointers (`*it`,
   `++it`). They connect algorithms to containers. Example: `vector<int>::iterator it = v.begin();`

When the element is not found, `find()` returns the **end iterator** (the second argument, usually
`v.end()`). So we check: `if (it == v.end())` → not found.

**Q61.**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> marks;
    marks.push_back(72);
    marks.push_back(95);
    marks.push_back(60);
    marks.push_back(88);
    marks.push_back(45);

    int sum = 0;
    for (int i = 0; i < (int)marks.size(); i++)
        sum += marks[i];
    cout << "Count   = " << marks.size() << endl;
    cout << "Sum     = " << sum << endl;
    cout << "Average = " << (float)sum / marks.size() << endl;

    sort(marks.begin(), marks.end());
    cout << "Sorted  : ";
    for (int x : marks)
        cout << x << " ";
    cout << endl;
    cout << "Lowest  = " << marks.front() << ", Highest = " << marks.back() << endl;
    return 0;
}
```

Output:

```
Count   = 5
Sum     = 360
Average = 72
Sorted  : 45 60 72 88 95
Lowest  = 45, Highest = 95
```

**Q62.** Differences between `vector` and `list`:

1. A `vector` is a **dynamic array**; a `list` is a **doubly linked list**.
2. A `vector` allows **random access** with `[]` and `at()`; a `list` has **no** index — you must
   move through it with an iterator.
3. Insert/delete in the middle or at the front is **slow** in a `vector` (elements shift) but
   **fast** in a `list` (only links change).
4. A `list` has `push_front()` / `pop_front()`; a `vector` does not.
5. A `vector` is sorted with `sort(v.begin(), v.end())`; a `list` uses its own `l.sort()`.

(Any four are enough.)

```cpp
#include <iostream>
#include <list>
#include <string>
using namespace std;

int main() {
    list<string> names;
    names.push_back("Ravi");
    names.push_back("Neha");
    names.push_back("Karan");
    names.push_front("Zoya");          // add at the front
    names.push_back("Aman");           // add at the back

    cout << "Original : ";
    for (list<string>::iterator it = names.begin(); it != names.end(); ++it)
        cout << *it << " ";
    cout << endl;

    names.sort();                      // list's own sort()
    cout << "Sorted   : ";
    for (list<string>::iterator it = names.begin(); it != names.end(); ++it)
        cout << *it << " ";
    cout << endl;
    return 0;
}
```

Output:

```
Original : Zoya Ravi Neha Karan Aman
Sorted   : Aman Karan Neha Ravi Zoya
```

---

[Back to top](#c--unit-6)
