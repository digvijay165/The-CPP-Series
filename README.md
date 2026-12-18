<p align="center">
  <img src="assets/banner.svg" alt="The C++ Series" width="100%">
</p>

<p align="center">
  <a href="https://github.com/digvijay165/The-CPP-Series/actions/workflows/build.yml"><img src="https://github.com/digvijay165/The-CPP-Series/actions/workflows/build.yml/badge.svg" alt="Build"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/programs-24-7FB3E6" alt="24 programs">
  <img src="https://img.shields.io/badge/warnings-0-brightgreen" alt="0 warnings">
</p>

<p align="center">
  <b>24 C++ programs from ten assignments</b>: loops, strings, functions, classes, overloading, inheritance,<br>
  destructors, exceptions, file handling, pointers and the STL. Each one comes with a screenshot of it running.
</p>

<p align="center">
  <a href="#-assignments">Assignments</a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-a-quick-look">A quick look</a> ·
  <a href="#-what-i-learned">What I learned</a> ·
  <a href="#-more-series">More series</a>
</p>

> [!NOTE]
> Every push compiles all 24 programs with `-Wall -Wextra -pedantic -Werror`, so the code stays warning-free.

---

## 📂 Assignments

| # | Topic | Programs |
|:-:|---|---|
| [02](assignment-02) | 🔁 **Loops** | Natural numbers 1 to 10 · perfect numbers up to 500 · GCD with the Euclidean algorithm |
| [03](assignment-03) | 🔤 **Strings** | Duplicate characters · a character's position · vowels and consonants |
| [04](assignment-04) | 🧩 **Functions** | Voting eligibility · calculator with + − × ÷ and ^ · `max_two` |
| [05](assignment-05) | 🏗️ **Structs and classes** | `Student` struct · reverse a number · factorial with a class |
| [06](assignment-06) | ➕ **Overloading** | `sum()` function overloading · operators on a `Complex` class |
| [07](assignment-07) | 🧬 **Inheritance** | A derived pointer aimed at a base object · `private` members a derived class can't reach |
| [08](assignment-08) | 🧹 **Destructors and abstract classes** | Destructor on scope exit · `Shape` area for a rectangle and a triangle |
| [09](assignment-09) | 🚨 **Exception handling** | Division by zero · `int` and `char` exceptions |
| [10](assignment-10) | 📄 **File handling** | Write a student's details to a file and read them back |
| [11](assignment-11) | 📍 **Pointers and the STL** | Every position of a substring with pointers · a linked list with `std::list` |

Each folder holds the `.cpp` files, a screenshot of every program running, and a short README with the questions.

## 🚀 Quick start

You need a C++17 compiler such as g++ (on Windows, MinGW or MSYS2).

```bash
git clone https://github.com/digvijay165/The-CPP-Series.git
cd The-CPP-Series/assignment-06
g++ -std=c++17 Question2.cpp -o Question2
./Question2
```

In Windows PowerShell, run `.\Question2.exe` instead of `./Question2`.

## 👀 A quick look

Operator overloading on a `Complex` class ([assignment 6](assignment-06)):

```text
First complex number  (c1): 5 + 3i
Second complex number (c2): 2 + 7i

Using overloaded + operator, c1 + c2 = 7 + 10i
Using overloaded - operator, c1 - c2 = 3 - 4i
Using overloaded == operator, c1 == c2 is: false
```

Destructors ([assignment 8](assignment-08)): `obj2` is destroyed the moment its block ends, `obj1` only when `main()` returns.

```text
Entering main()
Constructor called: object 'obj1' created with value 10
Object 'obj1' holds value 10

Entering inner block
Constructor called: object 'obj2' created with value 20
Object 'obj2' holds value 20
Leaving inner block
Destructor called: object 'obj2' destroyed

Back in main(), about to end the program
Destructor called: object 'obj1' destroyed
```

## 🎓 What I learned

<table>
<tr>
<td valign="top" width="50%">

- `for` and `while` loops, and the Euclidean algorithm
- Treating a string as an array: frequency tables and search
- Splitting a program into small functions with clear returns
- `struct` vs `class`, and keeping data `private`
- Overloading functions, and operators like `+`, `-` and `==`

</td>
<td valign="top" width="50%">

- Why a `Derived*` can't point at a `Base`, and when to use `protected`
- Destructors, `virtual` functions and abstract classes
- `throw`, `try` and `catch` with standard and built-in types
- Writing and reading files with `ofstream` and `ifstream`
- Walking a string with pointers, `std::list` and `std::vector`

</td>
</tr>
</table>

## 📚 More series

| | Series | What's inside |
|---|---|---|
| 🐍 | [The Python Series](https://github.com/digvijay165/The-Python-Series) | Nine projects: basics, Tkinter, PostgreSQL, Flask, Django REST, scraping, OpenCV, Selenium, sockets |
| ⚙️ | **The C++ Series** | You are here |
| ☕ | [The Java Series](https://github.com/digvijay165/The-Java-Series) | Systems built from scratch in plain Java, starting with a Redis-compatible server |

---

<p align="center">
  Made by <a href="https://github.com/digvijay165"><b>Digvijay Singh</b></a> · B.Tech AI &amp; Data Science<br>
  <sub>If this helped you, a ⭐ is always appreciated.</sub>
</p>
