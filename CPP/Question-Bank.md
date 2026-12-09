# C++ — Question Bank (Units 1 to 6)

Basic to advanced questions for practice. Theory questions need short written answers.
Coding questions must be **typed and run** in a compiler, not just read.

Short answers for the theory questions are at the [end of this file](#answers).
Coding questions have no fixed answer — check your output against what the question asks.

---

## How to use this question bank

- **Basic** = definitions, one-line differences, very short code.
- **Intermediate** = write a small program, predict output, spot the error.
- **Advanced** = programs with more than one class/concept combined.

---

## Unit 1

### 1. Procedural vs Object Oriented Programming

**Basic**
1. What is procedural programming? Give one example language.
2. What is Object Oriented Programming (OOP)? Give one example language.
3. Name any four features of OOP.

**Intermediate**
4. Give two differences between procedural programming and OOP.
5. Why is data less safe in procedural programming than in OOP?

**Advanced**
6. A college wants to manage Student records (roll number, name, marks). Explain in 3–4 lines
   how you would design this the OOP way instead of the procedural way.

### 2. Concepts of OOP

**Basic**
1. Define: Class, Object.
2. Define: Encapsulation.
3. Define: Abstraction.
4. Define: Inheritance.
5. Define: Polymorphism.

**Intermediate**
6. Give a real-life example each for encapsulation and inheritance.
7. What is the difference between abstraction and encapsulation?

**Advanced**
8. Write a class `Car` with private data members `speed` and `fuel`, and public member
   functions to set and show them. Which OOP concept does the `private` keyword demonstrate?

### 3. Reading and writing data (cin and cout)

**Basic**
1. Which header file is needed for `cin` and `cout`?
2. What does `cin >>` do? What does `cout <<` do?
3. What is `endl` used for?

**Intermediate**
4. Write a program that reads a student's name and one mark using `cin` and prints them using `cout`.
5. What happens if you type text (like `abc`) when the program expects an `int` with `cin >> x`?

**Advanced**
6. Write a program that reads three subject marks with a single `cin` statement (chained `>>`),
   finds their total and average, and prints both.

### 4. Classes, objects and members

**Basic**
1. What is a data member? What is a member function?
2. How do you create (declare) an object of a class?
3. What is the default access specifier of a class in C++?

**Intermediate**
4. Write a class `Rectangle` with `length` and `breadth` as private data members, a function
   `setData()` to take input, and a function `area()` to print the area.
5. Can a class have more than one object? Show it with one line of code.

**Advanced**
6. Write a program with a class `Book` (title, price) that creates an array of 3 `Book` objects,
   takes input for all of them, and prints the most expensive book.

### 5. Inline and non-inline member functions

**Basic**
1. What is an inline member function (defined inside the class)?
2. What is a non-inline (outer) member function?
3. Which operator is used to define a member function outside the class?

**Intermediate**
4. Write the same function `display()` of a class `Point` in two ways: once inside the class,
   once outside using the scope resolution operator.
5. Does writing a function inside the class automatically make it an `inline` function
   (in the compiler's eyes)?

**Advanced**
6. Write a class `Time` (hours, minutes) with `setTime()` and `showTime()` defined outside the
   class. Explain why keeping large functions outside the class is a better practice.

### 6. Static data members and static member functions

**Basic**
1. What is a static data member?
2. What is a static member function?
3. Can a static member function access a normal (non-static) data member directly? Why or why not?

**Intermediate**
4. Write a class `Counter` with a static data member `count` that increases by 1 every time an
   object is created. Print the count after creating 3 objects.
5. Where must a static data member be defined/initialized, besides being declared in the class?

**Advanced**
6. Write a program with a class `Employee` that uses a static function `totalEmployees()` to
   return how many `Employee` objects exist, without creating any object to call it.

### 7. Structure, Union, Enumeration and Class

**Basic**
1. What is a `struct`? What is its default access specifier?
2. What is a `union`? How is it different from a `struct` in memory?
3. What is an `enum`? Give one example.
4. Give one difference between `struct` and `class` in C++.

**Intermediate**
5. Write a `struct Student` with `roll` and `marks`, create 2 objects, take input, and print both.
6. Write a small program using `union Data` with an `int` and a `float` member. Print the size of
   the union using `sizeof`.

**Advanced**
7. Write an `enum Day` for the 7 days of the week. Write a program that takes a number (0–6) from
   the user and prints the matching day name.

### 8. Default arguments

**Basic**
1. What is a default argument?
2. Rule: in which direction (left-to-right or right-to-left) must default values be assigned?

**Intermediate**
3. Write a function `interest(float p, float rate = 5.0, int years = 1)` and call it three ways:
   with 1 argument, 2 arguments, and 3 arguments.
4. Is `void f(int a = 1, int b);` a valid function declaration? Explain.

**Advanced**
5. Write a function `area(float l, float b = 0)` that returns `l*l` (square) if `b` is not given,
   and `l*b` (rectangle) if it is given. Test both cases.

### 9. Inline functions

**Basic**
1. What is an inline function? Which keyword is used?
2. Give one advantage and one disadvantage of inline functions.

**Intermediate**
3. Write an inline function `square(int x)` and use it inside `main()`.
4. Why does the compiler usually refuse to inline a function that has a loop or is recursive?

**Advanced**
5. Write an inline function `cube(int x)` and a normal (non-inline) function `factorial(int n)`
   in the same program. Explain in 2 lines why `factorial` is not a good inline candidate.

### 10. Manipulator functions

**Basic**
1. What is a manipulator? Name two manipulators you have used.
2. Which header file do `setw` and `setprecision` need?

**Intermediate**
3. Write a program that prints a number with exactly 2 digits after the decimal point using
   `setprecision`.
4. Write a program that prints three names in a neat column using `setw`.

**Advanced**
5. Write a program that prints a bill (item name and price) for 3 items, using `setw` to align
   the item names and prices in two neat columns.

### 11. Function overloading and scope rules

**Basic**
1. What is function overloading?
2. Can two overloaded functions differ only in return type? Why or why not?
3. What is scope resolution operator `::` used for?

**Intermediate**
4. Write an overloaded function `add()` that works for two `int`s, two `float`s, and three `int`s.
5. A global variable `x` and a local variable `x` have the same name. How do you access the
   global `x` inside the function?

**Advanced**
6. Write a program with an overloaded function `volume()` for a cube (1 argument), a rectangular
   box (3 arguments) and a cylinder (2 arguments, radius and height).

### 12. Friend function and friend class

**Basic**
1. What is a friend function?
2. Is a friend function a member of the class? Where is it declared and where is it defined?
3. What is a friend class?

**Intermediate**
4. Write a class `Box` with a private data member `volume`. Write a friend function
   `printVolume()` that accesses and prints it.
5. Give one situation where a friend function is genuinely useful (e.g. operating on two classes).

**Advanced**
6. Write two classes `Rectangle` and `Circle`. Write one friend function `compareArea()` that
   takes an object of each class and prints which one has the bigger area.

---

## Unit 2

### 13. Pointers — basics, void pointer, pointer arithmetic

**Basic**
1. What is a pointer? How do you declare a pointer to an `int`?
2. What do `&` and `*` mean when used with pointers?
3. What is a `void` pointer? Can it be dereferenced directly?

**Intermediate**
4. Write a program that stores the address of an `int` variable in a pointer and prints both the
   value and the address.
5. If `p` is an `int*` pointing to an array, what does `p++` do — move by 1 byte or by
   `sizeof(int)` bytes?

**Advanced**
6. Write a program that uses pointer arithmetic (`*(p+i)`) to print all elements of an `int`
   array, instead of using array indexing `a[i]`.

### 14. Pointer to pointer, dangling pointer, wild pointer, null pointer

**Basic**
1. What is a pointer to a pointer? How do you declare one (`int **pp`)?
2. What is a dangling pointer?
3. What is a wild pointer? How is it different from a dangling pointer?
4. What is a null pointer? How do you assign it in modern C++?

**Intermediate**
5. Write a small program that declares `int x = 10, *p = &x, **pp = &p;` and prints `x` using
   both `*p` and `**pp`.
6. Write an example (in comments/pseudocode is fine) of code that creates a dangling pointer using
   `new` and `delete`.

**Advanced**
7. Explain with a short program why checking `if (p != nullptr)` before using a pointer is good
   practice.

### 15. Classes containing pointers, pointer to objects, `this` pointer

**Basic**
1. What does it mean for a class to "contain a pointer" as a data member?
2. What is the `this` pointer? What does it point to?
3. How do you access a member through a pointer to an object — `.` or `->`?

**Intermediate**
4. Write a class `Point` (x, y). Create an object, then a pointer to that object, and call
   `show()` through the pointer using `->`.
5. Write a `setX(int x)` function that uses `this->x = x;` to tell apart the parameter and the
   data member which have the same name.

**Advanced**
6. Write a class `Node` that has an `int data` and a pointer to another `Node` (`Node* next`).
   Create two `Node` objects and link the first one's `next` to the second one.

### 16. Array of objects, multidimensional arrays (in `main` and inside a class)

**Basic**
1. How do you declare an array of 5 objects of a class `Student`?
2. How do you declare a 2-D array of size 3×3 of `int` in `main()`?

**Intermediate**
3. Write a program with an array of 3 `Student` objects (name, marks); take input for all and
   print the topper.
4. Write a program that declares a `3x3` 2-D array inside `main()`, fills it with numbers, and
   prints it like a matrix.

**Advanced**
5. Write a class `Matrix` that stores a `3x3` 2-D array **as a data member**, with a function to
   take input and a function to print the matrix.

### 17. The Standard C++ `string` class

**Basic**
1. Which header file is needed to use the C++ `string` class?
2. Give two advantages of `string` over a C-style character array (`char[]`).
3. How do you find the length of a `string` object?

**Intermediate**
4. Write a program that takes a full name using `string` and `getline()`, and prints its length.
5. Name any four member functions of the `string` class (other than `length()`).

**Advanced**
6. Write a program that takes a sentence as a `string` and counts how many times the letter `'a'`
   appears in it.

### 18. Member functions and modifiers of the `string` class

**Basic**
1. What does `s.length()` (or `s.size()`) return?
2. What does `s.substr(pos, len)` do?
3. What does `s.find("text")` return if the text is not found?

**Intermediate**
4. Write a program using `append()` to join two strings.
5. Write a program using `insert()` and `erase()` on a `string`.

**Advanced**
6. Write a program that takes a sentence, and using `string` member functions, converts it to
   uppercase and prints the reversed string too.

### 19. Difference between pointer and reference variables

**Basic**
1. What is a reference variable? How do you declare one?
2. Give two differences between a pointer and a reference.
3. Can a reference be `nullptr`? Can a pointer?

**Intermediate**
4. Write a `swap()` function using reference parameters (`int &a, int &b`) and one using pointer
   parameters (`int *a, int *b`). Compare how they are called in `main()`.

**Advanced**
5. Explain, with a short example, why a reference must be initialized at the time of declaration
   but a pointer does not have to be.

### 20. Pointer to a data member

**Basic**
1. What is a "pointer to data member" in C++?
2. How is a pointer to a data member declared — give the general syntax
   `Type ClassName::*ptr`.

**Intermediate**
3. Write a class `Item` with a public `int price`. Declare a pointer to this data member and use
   it, through an object, to read and change `price`.

**Advanced**
4. Explain in 2–3 lines why a pointer to a data member is different from a normal pointer — what
   extra information (the class) does it need to make sense?

---

## Unit 3

### 21. Opening and closing files, modes of file

**Basic**
1. Which header file is needed for file handling? Name the three file stream classes it gives.
2. What are the two ways to open a file?
3. Why should a file be closed with `close()`?

**Intermediate**
4. Write a program that opens a file `test.txt` for reading and prints "File not found" if it
   could not be opened.
5. What is the difference between `ios::out` and `ios::app`? What happens to old data in each?

**Advanced**
6. Write a program that writes 2 lines to `log.txt` using `ios::out`, then opens it again in
   `ios::app` mode, adds 1 more line, and finally reads and prints all 3 lines.

### 22. File stream functions, reading and writing files

**Basic**
1. What is the difference between reading with `fin >> s` and `getline(fin, s)`?
2. What do `get()` and `put()` do?
3. What does `eof()` return?

**Intermediate**
4. Write a program that writes 5 numbers to a file, then reads them back and prints their sum.
5. Write a program that counts the number of characters in a file using `get()`.

**Advanced**
6. Write a program that copies the contents of one text file into another file, line by line.

### 23. Sequential access and random access

**Basic**
1. What is the difference between sequential access and random access?
2. What do `seekg()`, `seekp()`, `tellg()` and `tellp()` do?
3. What do `ios::beg`, `ios::cur` and `ios::end` mean?

**Intermediate**
4. Write a program that finds the size of a file using `seekg()` and `tellg()`.
5. A file has `ABCDEFGHIJ`. Which character is read after `seekg(-2, ios::end)`?

**Advanced**
6. Write a program that opens a file with `fstream` in `ios::in | ios::out` mode, replaces the
   5th character with `'*'` using `seekp()`, and prints the whole file again.

### 24. Binary file operations

**Basic**
1. What is a binary file? How is it different from a text file?
2. Which mode is used to open a file in binary form?
3. Write the general syntax of `write()` and `read()`.

**Intermediate**
4. Why is the address typecast to `(char*)` in `write()` and `read()`?
5. Write a program that writes an array of 5 `int`s to a binary file and reads them back.

**Advanced**
6. Write a program that writes 10 numbers to a binary file and then reads **only the 7th number**
   using `seekg()`, without reading the first 6.

### 25. Classes, structures and file operations

**Basic**
1. How do you write one whole structure variable to a binary file in one statement?
2. Why should text inside a record be stored as a `char` array and not a `string`?

**Intermediate**
3. Write a `struct Student` (roll, name, marks). Write 3 records to a binary file and read them all
   back using a `while (fin.read(...))` loop.
4. How can you find the number of records in a binary file?

**Advanced**
5. Write a class `Account` (account number, name, balance) with functions to write objects to a
   file and to search an account by its number from the file and print its details.

### 26. Manager functions, default constructor, constructor with default arguments

**Basic**
1. What are manager functions? Name them.
2. What is a constructor? Write any three of its features.
3. What is a default constructor? When does the compiler create one by itself?

**Intermediate**
4. Write a class `Box` with a constructor with default arguments `Box(int l = 1, int w = 1)`.
   Create objects with 0, 1 and 2 values.
5. Why do `A()` and `A(int x = 0)` together in one class cause an error for `A obj;`?

**Advanced**
6. Write a class `Time` with a constructor that has default arguments for hours, minutes and
   seconds (all 0). Create 3 objects using different numbers of values and print each time.

### 27. Parameterized constructor

**Basic**
1. What is a parameterized constructor?
2. Write the implicit and explicit ways of calling a parameterized constructor.

**Intermediate**
3. Write a class `Rectangle` with a parameterized constructor and a function `area()`.
4. If a class has only a parameterized constructor, why does `Rectangle r;` give an error?

**Advanced**
5. Write a class `Complex` with overloaded constructors (no arguments, one argument, two
   arguments) and a function to add two `Complex` objects.

### 28. Copy constructor

**Basic**
1. What is a copy constructor? Write its general syntax.
2. Write any three situations in which the copy constructor is called.

**Intermediate**
3. Why must the parameter of a copy constructor be a reference?
4. What is the difference between a shallow copy and a deep copy?

**Advanced**
5. Write a class with an `int*` data member and a copy constructor that does a **deep copy**.
   Show that changing the copy does not change the original object.

### 29. Destructors

**Basic**
1. What is a destructor? How is it named?
2. Can a destructor take arguments? Can it be overloaded?

**Intermediate**
3. Write a program to show that objects are destroyed in the reverse order of their creation.
4. When is the destructor of an object created with `new` called?

**Advanced**
5. Write a class `FileLogger` that opens a file in its constructor, has a function to write a
   message, and closes the file in its destructor.

### 30. Initializer lists

**Basic**
1. What is an initializer list? Write its syntax.
2. Which data members must be initialized using an initializer list?

**Intermediate**
3. Write a class `Point` that uses an initializer list to set `x` and `y`.
4. In which order are members initialized — the order in the list or the order of declaration?

**Advanced**
5. Write a class `Student` with a `const int roll` and a reference member `int &marks`, and
   initialize both using an initializer list.

---

## Unit 4

### 31. Operator overloading, introduction and rules

**Basic**
1. What is operator overloading? Which keyword is used for it?
2. Name any four operators that cannot be overloaded.
3. Is operator overloading compile-time or run-time polymorphism?

**Intermediate**
4. Write any four rules of operator overloading.
5. Write a class `Complex` and overload `+` to add two complex numbers.

**Advanced**
6. Write a class `Complex` that overloads `+`, `-` and `==`. Add, subtract and compare two objects
   in `main()`.

### 32. Unary operator overloading

**Basic**
1. What is a unary operator? Give three examples.
2. How many arguments does a unary operator function take as a member? As a friend?
3. How does the compiler tell postfix `++` apart from prefix `++`?

**Intermediate**
4. Write a class `Counter` that overloads prefix `++` and postfix `++`.
5. Predict the values of `c` and `r` after `Counter c(5); Counter r = c++;`.

**Advanced**
6. Write a class `Point` (x, y) that overloads unary `-` (to make both values negative), prefix
   `++` and postfix `--`. Show all three in `main()`.

### 33. Binary operator overloading

**Basic**
1. How many arguments does a binary operator function take as a member? As a friend?
2. For `p1 + p2` with a member function, which object calls the function?

**Intermediate**
3. Write a class `Distance` (feet, inches) that overloads `+` to add two distances.
4. Why must `3 * p` be overloaded using a friend function and not a member function?

**Advanced**
5. Write a class `Matrix` (2 x 2) that overloads `+` as a member function and `*` (with an `int`
   on the left side) as a friend function.

### 34. Type conversion, basic type to class type

**Basic**
1. Name the three kinds of type conversion between a class and other types.
2. Which function is used to convert a basic type into a class type?

**Intermediate**
3. Write a class `Time` that converts an `int` (total minutes) into hours and minutes using
   `Time t = 135;`.
4. What does the `explicit` keyword do when written before a one-argument constructor?

**Advanced**
5. Write a class `Days` (years, weeks, days) that converts an `int` number of days into a `Days`
   object. Test it with `Days d = 400;` and then `d = 50;`.

### 35. Type conversion, class type to basic type

**Basic**
1. What is a casting operator (conversion) function? Write its syntax.
2. Write the rules of a casting operator function.

**Intermediate**
3. Write a class `Time` (hours, minutes) with `operator int()` that returns the total minutes.
4. How can an object of class `A` be converted into an object of class `B`? Give both ways.

**Advanced**
5. Write a class `Money` (rupees, paise) that can be created from a `double` (basic → class) and can
   be converted back to a `double` (class → basic). Show both conversions in `main()`.

### 36. Inheritance basics, base class and derived class

**Basic**
1. What is inheritance? Write its syntax.
2. What are a base class and a derived class? Give their other names.
3. Write any three advantages of inheritance.

**Intermediate**
4. Which things are not inherited by a derived class?
5. Write a base class `Person` (name, age) and a derived class `Student` (roll). Print all details
   using a `Student` object.

**Advanced**
6. Write a base class `Account` (account number, balance) and a derived class `Savings` that adds
   an interest rate and a function to add interest to the balance.

### 37. Types of inheritance

**Basic**
1. Name the five types of inheritance.
2. Draw the diagram of multilevel and hierarchical inheritance.
3. What is hybrid inheritance?

**Intermediate**
4. Write a program to show multiple inheritance: `Father` and `Mother` → `Child`.
5. Write a program to show multilevel inheritance: `Vehicle` → `Car` → `SportsCar`.

**Advanced**
6. Write a program to show hierarchical inheritance: base class `Shape` with `Circle` and
   `Rectangle` derived from it. Each derived class finds its own area.

### 38. Modes of inheritance, private, protected and public

**Basic**
1. What are the three modes of inheritance?
2. What is the default mode of inheritance for a `class`? For a `struct`?
3. What is the difference between `private` and `protected` members?

**Intermediate**
4. Make a table showing what `public`, `protected` and `private` members of a base class become in
   all three modes.
5. A base class has a `private` member `a`. How can a derived class use its value?

**Advanced**
6. Write a program with one base class and three derived classes (public, protected and private
   mode). Show in comments which statements give errors in `main()` and in a further derived class.

### 39. Overriding member functions

**Basic**
1. What is function overriding?
2. How can the base class version of an overridden function be called?

**Intermediate**
3. Write three differences between function overloading and function overriding.
4. Write a class `Animal` with `sound()` and a class `Dog` that overrides it.

**Advanced**
5. Write a base class `Employee` with `show()` and derived classes `Manager` and `Clerk` that both
   override `show()`. Inside each `show()`, first call `Employee::show()` and then print extra details.

### 40. Order of execution of constructors and destructors

**Basic**
1. In which order are constructors called in multilevel inheritance? And destructors?
2. In multiple inheritance, what decides the order of base class constructors?

**Intermediate**
3. Predict the output of `class C : public B, public A` when every constructor prints its name.
4. How does a derived class pass values to a base class parameterized constructor?

**Advanced**
5. Write a three-level program `A → B → C` where each class has a parameterized constructor that
   receives its value from the next class. Print messages in every constructor and destructor.

### 41. Resolving ambiguities in inheritance

**Basic**
1. What is ambiguity in inheritance?
2. In which two situations does ambiguity happen?

**Intermediate**
3. Two base classes both have a function `show()`. Write two ways to call each one from a child
   object.
4. Is a function with the same name in a base and a derived class (single inheritance) ambiguous?
   Why or why not?

**Advanced**
5. Write a program with classes `Printer` and `Scanner` both having `show()`, a child `AllInOne`,
   and resolve the ambiguity in two different ways.

### 42. Virtual base class

**Basic**
1. What is the diamond problem?
2. What is a virtual base class? Write its syntax.

**Intermediate**
3. Without `virtual`, how many times is the grandparent constructor called in the diamond case?
   With `virtual`?
4. What three problems are solved by making the grandparent a virtual base class?

**Advanced**
5. Write a program: `Student` (roll) → `Test` (marks) and `Sports` (score) using virtual
   inheritance → `Result` that prints roll, marks, score and total.

### 43. Aggregation and composition

**Basic**
1. What is the difference between an "is-a" and a "has-a" relationship?
2. What is composition? What is aggregation?

**Intermediate**
3. Write any three differences between aggregation and composition.
4. Give two real-life examples each of aggregation and composition.

**Advanced**
5. Write a program with a class `Car` that contains an `Engine` object (composition) and a class
   `Department` that holds a pointer to a `Teacher` (aggregation). Show, using destructor messages,
   that the engine dies with the car but the teacher lives after the department is destroyed.

---

## Unit 5

### 44. Dynamic memory allocation using `new` and `delete`

**Basic**
1. What is dynamic memory allocation? Where is this memory taken from (stack or heap)?
2. Write the syntax to allocate and free one `int`, and an array of `n` ints.
3. What is the difference between `delete` and `delete[]`?

**Intermediate**
4. Write two differences between `new`/`delete` and `malloc()`/`free()`.
5. Write a program that creates a dynamic array of `n` integers, fills it, and prints the sum and
   the average. Free the memory at the end.

**Advanced**
6. Write a class `Student` with a constructor and a destructor that print messages. Create one
   object with `new` and an array of 3 objects with `new[]`, then delete both. Explain the output.

### 45. Dynamic constructors

**Basic**
1. What is a dynamic constructor?
2. Why must a class with a dynamic constructor also have a destructor?

**Intermediate**
3. Write a class `MyString` whose constructor takes a `const char*` and allocates exactly
   `strlen + 1` bytes for it. Add `show()` and a destructor.
4. Why does a class with a dynamic constructor usually also need a deep-copy copy constructor?

**Advanced**
5. Write a class `Matrix` whose constructor takes rows and columns and allocates a 2D array
   dynamically. Add functions to fill and print it, and free all the memory in the destructor.

### 46. Memory leak and allocation failures

**Basic**
1. What is a memory leak?
2. What does a normal `new` do when memory is not available? What does `new(nothrow)` do?
3. Which header gives `bad_alloc` and `nothrow`?

**Intermediate**
4. Write any three common reasons for a memory leak and how to avoid each.
5. Spot the error: `int *p = new int[5]; p = new int[10]; delete[] p;` — what is wrong?

**Advanced**
6. Write a program that tries to allocate a very large array, first with normal `new` inside
   `try`/`catch (bad_alloc &e)`, then with `new(nothrow)`, and prints a proper message in both
   cases.

### 47. Introduction to self-referential class

**Basic**
1. What is a self-referential class? Give an example.
2. Why can a class not have an object of its own class as a member, but can have a pointer?

**Intermediate**
3. Write a class `Node` and link 3 nodes (10, 20, 30) manually. Print the list using a loop.
4. Name any three data structures that are built using self-referential classes.

**Advanced**
5. Write a program that builds a linked list of `n` nodes using a loop, prints it, counts the
   nodes, finds the largest value, and deletes all nodes at the end.

### 48. Compile time and run time polymorphism

**Basic**
1. What is polymorphism? Give a real-life example.
2. Name the two types of polymorphism and how each is achieved in C++.

**Intermediate**
3. Write any four differences between compile time and run time polymorphism.
4. What is the difference between function overloading and function overriding?

**Advanced**
5. Write one program that shows both types: an overloaded function `area()` (for a square and a
   rectangle), and a virtual function `draw()` overridden in two derived classes.

### 49. Early binding and late binding

**Basic**
1. What is binding? What are early binding and late binding?
2. Which type of binding is used for normal (non-virtual) functions?

**Intermediate**
3. A base class pointer points to a derived class object and calls a function that is **not**
   virtual. Which version runs, and why?
4. Predict the output: a base class has a non-virtual `f()` and a virtual `g()`, both overridden
   in the derived class. Call both through a base pointer to a derived object.

**Advanced**
5. Write a program that calls the same function through (i) the object, (ii) a base pointer and
   (iii) a base reference — once without `virtual` and once with `virtual`. Explain each output.

### 50. Virtual functions

**Basic**
1. What is a virtual function? Write its syntax.
2. Write any four rules of virtual functions.

**Intermediate**
3. Explain in simple words what the vtable and vptr are.
4. Write a class `Vehicle` with a virtual function `wheels()`, and derive `Car` and `Bike` that
   override it. Call it through a base class pointer.

**Advanced**
5. Write a class `Employee` with a virtual function `salary()`. Derive `Manager` and `Intern`.
   Store different employees in an array of `Employee*` and print each salary and the total in one
   loop.

### 51. Pure virtual functions, abstract class and concrete class

**Basic**
1. What is a pure virtual function? Write its syntax.
2. What is an abstract class? What is a concrete class?
3. Can we create an object of an abstract class? Can we create a pointer to it?

**Intermediate**
4. Write an abstract class `Shape` with a pure virtual function `area()`, and two concrete
   classes `Circle` and `Square`.
5. What happens if a derived class does not override the pure virtual function of its base class?

**Advanced**
6. Write an abstract class `Account` with a pure virtual function `interest()`. Derive `Savings`
   and `FixedDeposit` with different interest rates. Use an array of `Account*` to print the
   interest of each account.

### 52. Virtual destructors

**Basic**
1. What is a virtual destructor? Write its syntax.
2. Can a constructor be virtual? Can a destructor be virtual?

**Intermediate**
3. In what order do the destructors run when `delete p;` is used on `Base *p = new Derived;`
   with a virtual base destructor?
4. What problem happens if the base class destructor is not virtual?

**Advanced**
5. Write a program where the derived class allocates memory in its constructor and frees it in
   its destructor. Delete the object through a base pointer and show that both destructors run
   because the base destructor is virtual.

---

## Unit 6

### 53. Basics of exception handling, exception handling mechanism

**Basic**
1. What is an exception? Give two examples of run-time errors.
2. Name the three keywords used for exception handling in C++.
3. What is the difference between a compile-time error and an exception?

**Intermediate**
4. Write a program that divides two numbers and uses `try`, `throw` and `catch` to handle division
   by zero.
5. What happens to the statements written after `throw` inside the same `try` block?

**Advanced**
6. Explain the complete flow of control in a `try-catch` block, (a) when no exception is thrown and
   (b) when an exception is thrown. What happens if no `catch` block matches?

### 54. Throwing mechanism

**Basic**
1. Write the general syntax of `throw`.
2. Can an object of a class be thrown as an exception? Why is it useful?
3. Name any two standard exception classes from `<stdexcept>`. What does `what()` return?

**Intermediate**
4. Write a function `checkAge(int age)` that throws a string message if the age is negative.
   Call it inside a `try` block in `main()`.
5. What happens to the remaining statements of a function when it throws an exception?

**Advanced**
6. Write a class `LowBalance` and a function `withdraw(int balance, int amount)` that throws a
   `LowBalance` object (storing the shortage) when the amount is more than the balance. Catch it
   in `main()` and print the shortage.

### 55. Catching mechanism

**Basic**
1. Can one `try` block have more than one `catch` block?
2. What is `catch(...)`? Where must it be written?
3. If an `int` is thrown, will `catch (double d)` catch it?

**Intermediate**
4. Write a program with one `try` block and three `catch` blocks (for `int`, `char` and `double`).
5. Why must a `catch` for a derived class be written before the `catch` for its base class?

**Advanced**
6. Write a function that throws an `int`, a `double` or a `string` depending on its argument.
   Handle `int` and `double` with their own catch blocks and everything else with `catch(...)`.

### 56. Rethrowing an exception

**Basic**
1. What is rethrowing an exception?
2. Write the statement used to rethrow an exception.

**Intermediate**
3. Where can `throw;` (without a value) be used?
4. Is a rethrown exception caught again by the same `try-catch`? Where does it go?

**Advanced**
5. Write a program in which a function catches a division-by-zero exception, prints a message,
   and rethrows it so that `main()` handles it again.

### 57. Function template

**Basic**
1. What is a function template? Write its general syntax.
2. Is there any difference between `template <class T>` and `template <typename T>`?
3. What is generic programming?

**Intermediate**
4. Write a function template `swapValues()` and use it to swap two `int`s and two `string`s.
5. Why does `getMax(3, 4.5)` give an error for `template <class T> T getMax(T a, T b)`? How can
   you fix it?

**Advanced**
6. Write a function template with two type parameters `template <class T1, class T2>`. Also
   overload a template with a normal function of the same name and explain which one is called.

### 58. Class template

**Basic**
1. What is a class template? Write its general syntax.
2. How do you create an object of a class template `Box` that stores a `double`?

**Intermediate**
3. How is a member function of a class template defined outside the class? Write the syntax.
4. Write a class template `Pair<T1, T2>` that stores two values of different types and prints them.

**Advanced**
5. Write a class template `Stack<T>` with `push()`, `pop()` and `isEmpty()`, and use it for both
   `int` and `char`.
6. What is a non-type template parameter? Write a class template `Array<T, SIZE>` as an example.

### 59. Class template with inheritance

**Basic**
1. Can a class template be inherited? Name the three common cases.
2. How is the base class written when a derived class inherits from a class template?

**Intermediate**
3. Write a normal class `IntChild` that inherits from `Base<int>`.
4. Why do we write `this->data` inside a derived class template to use a base class member?

**Advanced**
5. Write a base class template `Shape<T>` and a derived class template `Circle<T>` that
   calculates the area. Test it with `int` and `double`.

### 60. Introduction to STL: containers, algorithms and iterators

**Basic**
1. What is STL? Name its three main parts.
2. What is a container? Name any three containers.
3. What is an iterator? What do `begin()` and `end()` return?

**Intermediate**
4. Name the three types of containers with two examples each.
5. Write a program that uses `sort()`, `reverse()` and `count()` on a vector.

**Advanced**
6. Write a program that uses `find()` to search for a number in a vector, and prints its index
   if found or "Not found" otherwise. Explain why the algorithm works on a normal array too.

### 61. Container: vector

**Basic**
1. What is a vector? Which header file is needed?
2. What do `push_back()`, `pop_back()` and `size()` do?
3. What is the difference between `v[i]` and `v.at(i)`?

**Intermediate**
4. Write a program that stores 5 numbers in a vector and prints them using an iterator.
5. Write a program using `insert()` and `erase()` on a vector.

**Advanced**
6. Write a program that stores marks in a vector, prints their sum and average, sorts them, and
   prints the lowest and highest marks.

### 62. Container: list

**Basic**
1. What is a `list` in STL? Which data structure does it use internally?
2. Name two functions that a `list` has but a `vector` does not.
3. Why can we not write `l[2]` for a `list`?

**Intermediate**
4. Write a program using `push_front()`, `push_back()`, `pop_front()` and `pop_back()` on a list.
5. What does `unique()` do? Why should the list be sorted first?

**Advanced**
6. Give four differences between `vector` and `list`. Write a program that sorts a
   `list<string>` of names and removes a given name using `remove()`.

---

# Answers

## Unit 1

1. Procedural: step-by-step functions acting on data (e.g. C). OOP: data and functions bundled
   into objects (e.g. C++, Java). OOP features: encapsulation, abstraction, inheritance,
   polymorphism. Difference: procedural has no data hiding and code reuse is hard (no
   inheritance); OOP has both.
2. Class = blueprint/template. Object = actual variable of that class type, occupying memory.
   Encapsulation = wrapping data + functions together, hiding data using `private`. Abstraction =
   showing only necessary details, hiding internal working. Inheritance = a class acquiring
   properties of another class. Polymorphism = same function name behaving differently
   (overloading/overriding). `private` in a class demonstrates **encapsulation**.
3. `<iostream>`. `cin >>` reads input from keyboard into a variable. `cout <<` prints output to
   the screen. `endl` moves the cursor to a new line (also flushes the output buffer).
4. Data member = a variable inside a class. Member function = a function inside a class. Object
   is created as `ClassName obj;`. Default access specifier of a class is `private`
   (for `struct` it is `public`).
5. Inline member function is written with its body inside the class. Non-inline (outer) is
   declared inside the class but defined outside using `ReturnType ClassName::function(){ }`.
   Writing a function inside the class only *requests* inlining — the compiler decides.
6. Static data member is shared by all objects of the class (one copy for the whole class).
   Static member function can be called using the class name, without any object, and it can only
   access other static members directly (no `this` pointer). It must also be defined once outside
   the class: `int ClassName::staticVar = 0;`.
7. `struct`: default access `public`. `union`: all members share the same memory, so its size is
   the size of its biggest member, and only one member holds a valid value at a time. `enum`: a
   set of named integer constants, e.g. `enum Day {SUN, MON, TUE};`. Struct vs class: default
   access is `public` in struct, `private` in class (otherwise they work almost the same in C++).
8. Default argument = a value already given in the function definition, used if the caller does
   not supply that argument. Rule: default values are assigned **right to left**, so
   `void f(int a = 1, int b);` is **invalid** (a non-default parameter cannot come after a default
   one).
9. Inline function: written with the `inline` keyword; the compiler copies its code at the call
   site instead of making a function call. Advantage: saves function-call overhead (faster for
   small functions). Disadvantage: increases program size if used for big functions. Compiler
   refuses loops/recursion because the code cannot be usefully "copied in place".
10. Manipulator: a function-like tool that changes how output is formatted, e.g. `setw`,
    `setprecision`, `endl`. `setw` and `setprecision` need `<iomanip>`.
11. Function overloading = same function name, different parameter list, in the same scope.
    Return type alone cannot distinguish two overloaded functions — the compiler must be able to
    tell them apart just from the call, and return type is not visible at the call. `::` is the
    scope resolution operator — used to define a member function outside the class and to access a
    global variable when a local one has the same name (`::x`).
12. Friend function: a non-member function given permission to access the class's private data,
    declared inside the class with the `friend` keyword but defined outside like a normal
    function. Friend class: a whole class given the same permission. Not a member, so it is not
    called with `.` or `->`, and it has no `this` pointer.

## Unit 2

13. Pointer: a variable that stores the address of another variable, declared as `int *p;`.
    `&` = address-of operator, `*` = dereference operator (gets the value at an address). `void*`
    = a generic pointer that can hold the address of any type, but it must be typecast before
    dereferencing. Pointer arithmetic on `p++` moves by `sizeof(datatype)` bytes, not 1 byte.
14. Pointer to pointer: a pointer that stores the address of another pointer, `int **pp;`.
    Dangling pointer: points to memory that has already been freed/deleted. Wild pointer: a
    pointer that is declared but never initialized, so it points to a random/garbage address.
    Null pointer: a pointer that points to nothing, assigned in modern C++ using `nullptr`.
15. A class "contains a pointer" when one of its data members is a pointer type. `this` is a
    hidden pointer available inside every member function, pointing to the object that called the
    function. Through a pointer to an object you access members using `->` (`.` is used through
    the object itself, not a pointer to it).
16. Array of objects: `Student s[5];`. 2-D array in `main()`: `int a[3][3];`.
17. `<string>` header. Advantages of `string` over `char[]`: no fixed size limit (it grows
    automatically), and it has built-in member functions (`length()`, `substr()`, `find()`, etc.)
    instead of separate C library functions. Length is found using `s.length()` or `s.size()`.
18. `length()`/`size()` return the number of characters in the string. `substr(pos, len)` returns
    a part of the string starting at `pos` for `len` characters. `find()` returns the special
    value `string::npos` if the text is not found.
19. Reference: an alias (another name) for an existing variable, declared as `int &ref = x;`.
    Differences: a reference must be initialized when declared and cannot be changed to refer to
    another variable later; a pointer can be declared without initializing and can be reassigned.
    A reference can never be `nullptr`; a pointer can be `nullptr`.
20. Pointer to a data member: a pointer that stores the *offset/location* of a member inside a
    class, not a fixed memory address — it only makes sense combined with an actual object.
    Declared as `Type ClassName::*ptr = &ClassName::member;`. It needs the class name because the
    same member exists at a different address in every object; the pointer only tells you *which*
    member, an object tells you *whose*.

## Unit 3

21. Header `<fstream>`. Classes: `ofstream` (write), `ifstream` (read), `fstream` (both). Two ways
    to open: using the constructor `ofstream f("a.txt");` or using `f.open("a.txt");`. `close()`
    saves all data to the disk and frees the file. Check opening with `if (!f)` or
    `f.is_open()`. `ios::out` erases old data and writes from the start; `ios::app` keeps old data
    and always writes at the end.
22. `fin >> s` reads only one word (stops at a space/new line); `getline(fin, s)` reads a full line
    with spaces. `get(ch)` reads one character (spaces too), `put(ch)` writes one character.
    `eof()` returns true (1) when the end of the file has been reached. Safe reading loop:
    `while (getline(fin, line))` or `while (fin.get(ch))`.
23. Sequential access reads the file in order from start to end; random access jumps directly to
    any position. `seekg()`/`seekp()` move the get (read) / put (write) pointer; `tellg()`/`tellp()`
    tell their current position. `ios::beg` = from the beginning, `ios::cur` = from the current
    position, `ios::end` = from the end. File size: `seekg(0, ios::end);` then `tellg()`. For
    `ABCDEFGHIJ`, `seekg(-2, ios::end)` reads `I`.
24. A binary file stores data as raw bytes exactly as in memory (a text file stores readable
    characters). Open with `ios::binary`. Syntax: `fout.write((char*)&x, sizeof(x));` and
    `fin.read((char*)&x, sizeof(x));`. The `(char*)` cast is needed because these functions work
    on bytes and take a `char*`. Item `n` (from 0) is at byte `n * sizeof(item)`, so
    `seekg(6 * sizeof(int))` jumps to the 7th `int`.
25. Whole struct/object: `fout.write((char*)&s, sizeof(s));`. Use a `char` array for text, because
    a `string` stores only a pointer to its letters, so its raw bytes do not contain the actual
    text. Read all records with `while (fin.read((char*)&s, sizeof(s)))`. Number of records =
    file size ÷ `sizeof(record)`.
26. Manager functions = functions that manage an object's life: constructors (default,
    parameterized, copy) and the destructor. Constructor: same name as the class, no return type,
    called automatically when an object is created, can be overloaded. Default constructor = one
    that can be called with no arguments; the compiler makes one only if the class has **no**
    constructor at all. `A()` and `A(int x = 0)` together make `A obj;` **ambiguous** (both can be
    called with no value), so it is a compile error.
27. Parameterized constructor = a constructor that takes arguments, so each object can start with
    different values. Implicit call: `Rectangle r(4, 5);` Explicit call:
    `Rectangle r = Rectangle(4, 5);`. If only a parameterized constructor is written, the compiler
    does not make a default constructor, so `Rectangle r;` has no matching constructor → error.
28. Copy constructor creates a new object as a copy of an existing one:
    `ClassName(const ClassName &obj)`. Called when: `B b(a);`, `B c = a;`, passing an object by value, returning an
    object by value. The parameter must be a reference, otherwise passing it by value would call
    the copy constructor again and again (infinite recursion). Shallow copy copies pointer
    addresses (both objects share the same memory); deep copy gives the copy its own new memory
    with the same value.
29. Destructor: special member function `~ClassName()`, called automatically when an object is
    destroyed, used for clean-up (free memory, close files). It takes no arguments, has no return
    type, and cannot be overloaded (only one per class). Local objects are destroyed in the
    reverse order of creation. For an object made with `new`, the destructor runs only when
    `delete` is used.
30. Initializer list: written after `:` in a constructor, e.g. `Point(int a, int b) : x(a), y(b) { }`.
    Must be used for `const` members, reference members, and member objects with no default
    constructor. Members are always initialized in the order they are **declared in the class**,
    not the order written in the list.

## Unit 4

31. Operator overloading gives an extra meaning to an existing operator so that it works with
    objects of a class, using the keyword `operator` (e.g. `Complex operator+(Complex c)`). It is
    compile-time polymorphism. Cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof`. Rules: no new
    operators can be made; at least one operand must be a class object; precedence, associativity
    and number of operands cannot change; `=`, `()`, `[]`, `->` must be member functions.
32. A unary operator works on one operand (`++`, `--`, unary `-`, `!`). As a member it takes 0
    arguments; as a friend it takes 1. Postfix is told apart by a dummy `int` parameter:
    `operator++(int)`. Prefix returns the new value, postfix returns the old value — so after
    `Counter c(5); Counter r = c++;`, `c` is 6 and `r` is 5.
33. A binary operator takes 1 argument as a member (the left object calls it: `p1.operator+(p2)`)
    and 2 arguments as a friend (`operator+(p1, p2)`). For `3 * p` the left operand is an `int`, not
    an object, so it cannot call a member function — a friend function `operator*(int, Point)` must
    be used.
34. Three kinds: basic → class, class → basic, class → class. Basic → class is done by a
    constructor with one argument (conversion constructor), e.g. `Time(int totalMinutes)`, which
    lets us write `Time t = 135;`. Writing `explicit` before such a constructor stops this automatic
    conversion (only `Time t(135);` is then allowed).
35. Class → basic is done by a casting operator function, e.g. `operator int() { return h*60+m; }`.
    Rules: it must be a member function, has no return type written, takes no arguments, and must
    return a value of the target type. Class A → class B: either a constructor `B(A a)` in class B,
    or a casting operator `operator B()` in class A (not both).
36. Inheritance makes a new class (derived/child/sub class) from an existing class (base/parent/
    super class): `class Student : public Person { };`. It is an "is-a" relation. Advantages: code
    reuse, less code, easy to extend. Not inherited: constructors, destructor, friend functions,
    overloaded `=`. Private base members exist in the object but cannot be used directly.
37. Types: single (A → B), multilevel (A → B → C), multiple (A + B → C), hierarchical (A → B, C,
    D), and hybrid (a mix of two or more types, e.g. the diamond shape). Multiple inheritance syntax:
    `class Child : public Father, public Mother { };`.
38. Modes: public, protected, private. Default: `private` for `class`, `public` for `struct`.
    `protected` members can be used in derived classes but not from `main()`; `private` members
    cannot be used in derived classes. Public mode: public → public, protected → protected. Protected
    mode: both → protected. Private mode: both → private. Private members are never directly
    accessible — use a public/protected function of the base class (like `getA()`).
39. Overriding = a derived class defines a function with the same name and same parameters as in
    the base class; the derived version is used for a derived object. Overloading: different
    parameters, same class, no inheritance needed. Overriding: same parameters, base and derived
    classes, inheritance needed. Call the base version with `obj.Base::show();` or `Base::show();`
    inside the derived class.
40. Constructors run base → derived; destructors run derived → base (reverse). In multiple
    inheritance, base constructors run in the order the bases are written after `:` — so for
    `class C : public B, public A`, the order is B, A, C. Values are passed to a base parameterized
    constructor through the initializer list: `Derived(int a, int b) : Base(a) { ... }`.
41. Ambiguity = the compiler finds two members with the same name and cannot choose. It happens in
    (1) multiple inheritance when two bases have the same member name, and (2) diamond inheritance
    where the child gets two copies of the grandparent. Resolve with the scope resolution operator
    (`m.Printer::show();`), by overriding the function in the child, or (for the diamond) with a
    virtual base class. Same name in base and derived in single inheritance is not ambiguous — it is
    overriding.
42. Diamond problem: `B` and `C` both inherit `A`, and `D` inherits both `B` and `C`, so `D` gets two
    copies of `A`. Virtual base class: `class B : virtual public A { };` (same for `C`) keeps only
    one shared copy. Without `virtual` the grandparent constructor runs twice; with `virtual` it runs
    once. It removes the ambiguity, the wasted memory and the double constructor call.
43. "is-a" = inheritance (a Dog is an Animal); "has-a" = one class contains/uses another.
    Composition: strong has-a, the part cannot live without the whole and is destroyed with it,
    written as a member object (`Engine eng;`) — e.g. Car–Engine, House–Room. Aggregation: weak
    has-a, the part lives on its own, written as a pointer/reference (`Teacher *t;`) — e.g.
    Department–Teacher, Team–Player.

## Unit 5

44. Dynamic memory allocation = taking memory at run time, from the **heap**, using `new`, and
    giving it back with `delete`. One value: `int *p = new int(5); delete p;`. Array:
    `int *a = new int[n]; delete[] a;`. Use `delete` for a single value/object and `delete[]` for
    an array — never mix them. Unlike `malloc()`/`free()`, `new`/`delete` call the constructor and
    destructor, need no typecast, and `new` throws `bad_alloc` on failure. Set the pointer to
    `NULL` after `delete` to avoid a dangling pointer.
45. Dynamic constructor = a constructor that allocates memory with `new` for a pointer data
    member, so each object gets exactly the memory it needs (e.g. `str = new char[strlen(s) + 1];`).
    The destructor must free that memory with `delete`/`delete[]`, otherwise it leaks. Since the
    class has a pointer member, copying needs a deep-copy copy constructor, otherwise two objects
    share (and both delete) the same memory.
46. Memory leak = memory taken with `new` that is never freed with `delete`; once the pointer is
    lost, the memory cannot be used or freed. Reasons: forgetting `delete`, giving the pointer a
    new address before deleting (as in `p = new int[10];` without `delete[] p;` first), no
    destructor in a class that takes memory, `delete` instead of `delete[]`, non-virtual base
    destructor. On failure, normal `new` throws `std::bad_alloc` (catch it with `try`/`catch`);
    `new(nothrow)` returns `NULL` instead. Both come from the header `<new>`.
47. Self-referential class = a class with a pointer to an object of its own class as a member,
    e.g. `class Node { int data; Node *next; };`. An object member `Node n;` is not allowed because
    its size would be infinite; a pointer has a fixed size. Used to build linked lists, stacks,
    queues, trees and graphs. The last node's `next` is `NULL` to mark the end.
48. Polymorphism = one name, many forms. Compile time (static/early binding): function
    overloading and operator overloading, decided by the compiler, faster, no inheritance needed.
    Run time (dynamic/late binding): virtual functions (overriding), decided while running, needs
    inheritance and a base pointer/reference, more flexible. Overloading = same name, different
    parameters (same class). Overriding = derived class redefines a base function with the same
    name and same parameters.
49. Binding = connecting a function call to the function body. Early binding happens at compile
    time and is used for normal (non-virtual) functions — the **pointer type** decides, so a base
    pointer to a derived object calls the **base** version. Late binding happens at run time for
    virtual functions called through a base pointer/reference — the **object type** decides, so
    the **derived** version runs. For non-virtual `f()` and virtual `g()`: `p->f()` → `Base::f`,
    `p->g()` → `Derived::g`.
50. Virtual function = a base class member function declared with `virtual` and overridden in
    the derived class; through a base pointer/reference, the actual object's version runs.
    Syntax: `virtual void show() { ... }`. Rules: same name, parameters and return type in the
    derived class; works through a pointer/reference; cannot be `static`; if not overridden, the
    base version is used; constructors cannot be virtual but destructors can. The compiler makes a
    **vtable** (table of virtual function addresses) for each such class, and each object has a
    hidden **vptr** pointing to its class's vtable; the call is looked up through it at run time.
51. Pure virtual function = a virtual function with no body in the base class:
    `virtual double area() = 0;`. Abstract class = a class with at least one pure virtual function;
    its objects cannot be created, but pointers and references to it can. Concrete class = a class
    that gives a body to all pure virtual functions; its objects can be created. If a derived
    class does not override a pure virtual function, it also becomes abstract.
52. Virtual destructor = a base class destructor declared `virtual ~Base() { }`. With it,
    `delete p;` on `Base *p = new Derived;` runs `~Derived()` first and then `~Base()`. Without it,
    normally only `~Base()` runs, so the derived part's memory leaks (officially undefined
    behaviour). Rule: a class with any virtual function should have a virtual destructor.
    Constructors cannot be virtual (the object and its vptr are not ready yet, and the exact class
    must be known to create an object); destructors can be.

## Unit 6

53. Exception: a problem (error) that happens while the program is running, e.g. division by zero,
    a file that cannot be opened, an index out of range. A compile-time error is found by the
    compiler before running; an exception happens only at run time. Keywords: `try` (holds the
    risky code), `throw` (raises the exception), `catch` (handles it). After `throw`, the rest of
    the `try` block is skipped and control jumps to the matching `catch`; then the program goes on
    after the `try-catch`. If no exception is thrown, all `catch` blocks are skipped. If no
    `catch` matches, `terminate()` is called and the program ends abnormally.
54. Syntax: `throw value;` — the value can be of any type (`int`, `char`, string literal,
    `string`, an object). Throwing an object is useful because it can carry more information about
    the error. When a function throws, the rest of the function is skipped and the exception goes
    back to the caller's `catch`. Standard exceptions in `<stdexcept>`: `runtime_error`,
    `out_of_range`, `invalid_argument` (all based on `exception`); `what()` returns the error
    message. Old `throw(int)` lists after a function are deprecated; `noexcept` means the function
    throws nothing.
55. Yes, one `try` can have many `catch` blocks; they are checked from top to bottom and only the
    first matching one runs. `catch(...)` catches an exception of any type and must be the last
    catch block. There is no automatic type conversion, so a thrown `int` is not caught by
    `catch (double)`. A base class catch also catches derived objects, so the derived class catch
    must come before the base class catch, otherwise it can never run.
56. Rethrowing: a `catch` block handles an exception partly and then passes the same exception on
    to an outer `try-catch` using `throw;` (no value). It can be used only inside a catch block
    (or a function called from it). The rethrown exception is not caught by the same `try-catch`
    again — it goes to the next outer `try` block (usually in the caller).
57. Function template: one function written with a placeholder type, e.g.
    `template <class T> T getMax(T a, T b)`. The compiler makes a separate function for each type
    used. `class` and `typename` mean the same here. Generic programming = writing code that works
    for any data type. `getMax(3, 4.5)` fails because `T` cannot be both `int` and `double`; fix it
    with `getMax<double>(3, 4.5)`. A template can have many type parameters
    (`template <class T1, class T2>`) and can be overloaded; if a normal function is an exact
    match, it is preferred over the template.
58. Class template: a class written with a placeholder type: `template <class T> class Box { T value; ... };`.
    The type must be given when creating an object: `Box<double> b(2.5);`. Member function outside
    the class: `template <class T> void Box<T>::show() { ... }`. A class template can have many
    type parameters (`Pair<T1, T2>`), default arguments (`template <class T = int>`), and non-type
    parameters (a fixed value like `int SIZE`, used as `Array<int, 5>`).
59. Yes. Three cases: template derived from template (`template <class T> class D : public Base<T>`),
    normal class derived from a fixed type (`class IntChild : public Base<int>`), and template
    derived from a normal class (`template <class T> class Square : public Shape`). The base must
    always be written with its type (`Base<T>` / `Base<int>`), and the derived constructor calls
    `Base<T>(value)` in the initializer list. Inside a derived class template, base members must be
    used as `this->data` (or `Base<T>::data`), because the compiler does not look inside a base
    that depends on `T`.
60. STL (Standard Template Library): ready-made class and function templates. Three parts:
    containers (store data — sequence: `vector`, `list`, `deque`; associative: `set`, `map`;
    adapters: `stack`, `queue`), algorithms (functions in `<algorithm>` like `sort`, `reverse`,
    `find`, `count`, working on a range `[begin, end)`), and iterators (pointer-like objects that
    connect algorithms to containers; `*it` gives the element, `++it` moves ahead). `begin()`
    points to the first element; `end()` points one past the last. `find()` returns the end
    iterator if not found. Algorithms work on arrays too because a pointer works like an iterator:
    `sort(arr, arr + n)`.
61. Vector: a dynamic array that grows/shrinks by itself; header `<vector>`. `push_back(x)` adds at
    the end, `pop_back()` removes the last element, `size()` gives the number of elements. Other
    functions: `front()`, `back()`, `insert(it, x)`, `erase(it)`, `clear()`, `empty()`. `v[i]`
    does no range check; `v.at(i)` checks and throws `out_of_range` for a wrong index. Random
    access is fast; insert/delete in the middle or front is slow (elements shift).
62. List: an STL container that works as a doubly linked list; header `<list>`. It has
    `push_front()` and `pop_front()` (vector does not), plus its own `sort()`, `reverse()`,
    `remove(x)` (removes all elements equal to `x`) and `unique()` (removes consecutive
    duplicates, so sort first to remove all duplicates). There is no index (`l[2]` does not exist)
    because nodes are not next to each other in memory; you must walk with an iterator. Vector vs
    list: array vs linked list; random access vs none; slow vs fast insert/delete in the middle;
    `sort(v.begin(), v.end())` vs `l.sort()`.
