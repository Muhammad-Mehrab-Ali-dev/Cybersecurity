# Programming Fundamentals Lab — C++

A structured collection of C++ programming lab solutions, exercises, and practice problems covering the fundamentals of procedural programming, from basic syntax and input/output to functions, arrays, strings, structures, pointers, and file processing.

This repository documents my practical learning journey through **Labs 01–16** for the Programming Fundamentals Lab (`CSC 102L`) at Foundation University. It is organized to help students understand the progression of programming concepts, explore example implementations, and practise problem-solving through hands-on coding.

## 📌 Course Information

| Detail | Information |
|---|---|
| **Course** | Programming Fundamentals Lab |
| **Course Code** | CSC 102L |
| **Institution** | Foundation University |
| **Department** | Department of Software Engineering |
| **Author** | Muhammad Mehrab Ali |
| **Programming Language** | C++ |
| **Development Environment** | Dev-C++ (TDM-GCC / MinGW) |
| **Repository Coverage** | Labs 01–16 |

## 🎯 Repository Objectives

The goal of this repository is to document practical programming exercises, reinforce fundamental concepts, and provide a structured reference for beginners learning C++.

- **Build strong programming fundamentals:** Practise variables, data types, operators, input/output, and control flow.
- **Develop logical thinking:** Solve numerical problems, generate patterns, implement algorithms, and work with conditions and loops.
- **Understand modular programming:** Use functions, parameters, return values, function overloading, and recursion.
- **Work with data structures:** Practise arrays, matrices, strings, and structures.
- **Explore memory concepts:** Understand pointers, memory addresses, dereferencing, and pointer arithmetic.
- **Learn file handling:** Read, write, append, and process data using C++ file streams.
- **Maintain a structured learning record:** Organize practical work into clearly named folders for easy navigation and review.

## 📚 Lab-by-Lab Overview

### Module 1 — Introduction and Building Blocks

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **01** | Introduction to Dev-C++ IDE | Creating source files, editing code, compiling, linking, debugging, and running C++ programs. |
| **02** | C++ Building Blocks — I | Variables, data types (`int`, `float`, `double`, `char`, `string`, `bool`), `cin`, `cout`, arithmetic operators, escape sequences, numerical tables, and ASCII patterns. |
| **03** | C++ Building Blocks — II | Character input, ASCII values, operator precedence, temperature conversion, digit separation, and algebraic expressions. |

### Module 2 — Control Structures and Iteration

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **04** | Control Structures — I | `if`, `if-else`, `else-if`, nested conditions, `switch`, comparison operators, discount calculations, age classification, and menu-driven programs. |
| **05** | Control Structures — II | `for`, `while`, and `do-while` loops; even numbers, summation, factorials, multiplication tables, prime-number exercises, and character classification. |
| **06** | Control Structures — III | Nested loops, star and diamond patterns, nested multiplication tables, four-digit sequences, and power-series exercises. |

### Module 3 — Functions and Recursion

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **07** | Functions — I | Function declarations and definitions, parameters, return values, `void` functions, Fibonacci series, factorials, perfect numbers, and prime-number ranges. |
| **08** | Functions — II | Function overloading, function prototypes, argument passing, and swapping values. |
| **09** | Functions — III | Recursion, base cases, terminating conditions, recursive number series, power calculations, and factorials. |

### Module 4 — Arrays and Matrices

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **10** | One-Dimensional Arrays | Array declaration, initialization, indexing, attendance records, minimum and maximum values, sums, averages, and element positions. |
| **11** | Two-Dimensional Arrays — I | Matrix initialization, row and column indexing, nested-loop traversal, element searching, and matrix addition and multiplication. |
| **12** | Two-Dimensional Arrays — II and Sorting | Random number generation, array searching, minimum and maximum positions, sorting arrays and strings, matrix transposition, matrix comparison, row and column sums, and even/odd separation. |

### Module 5 — Strings and Structures

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **13** | Strings | String concatenation, length and size, indexing, swapping, character counting, insertion, replacement, and palindrome checking. |
| **14** | Structures | User-defined structures, nested structures, arrays of structures, record sorting, and library book records with author-based searching. |

### Module 6 — Pointers and File Processing

| Lab | Topic | Concepts and Practice |
|---|---|---|
| **15** | Pointers | Pointer declaration, address-of (`&`) and dereference (`*`) operators, pointer sizes, pointer arithmetic, and passing pointers to functions. |
| **16** | File Processing | `<fstream>`, `ifstream`, `ofstream`, `fstream`, file-opening modes, text file input/output, and binary file operations using `read()` and `write()`. |

## 🗂️ Repository Structure

Each lab is organized into its own directory to keep the source code and exercises easy to find.

```text
Programming-Fundamentals-Lab/
│
├── Lab-01-DevCPP-Introduction/
├── Lab-02-Building-Blocks-I/
├── Lab-03-Building-Blocks-II/
├── Lab-04-Control-Structures-I/
├── Lab-05-Control-Structures-II/
├── Lab-06-Control-Structures-III/
├── Lab-07-Functions-I/
├── Lab-08-Functions-II/
├── Lab-09-Functions-III/
├── Lab-10-Arrays-1D/
├── Lab-11-Arrays-2D-I/
├── Lab-12-Arrays-2D-II/
├── Lab-13-Strings/
├── Lab-14-Structures/
├── Lab-15-Pointers/
├── Lab-16-File-Processing/
│
└── README.md
```

*Note: The directory names above represent the intended organization. Ensure they match the actual folder names in your repository.*

## ⚙️ Getting Started

### Prerequisites

To compile and run the programs, you will need:

- A C++ compiler, such as GCC or MinGW.
- An IDE or code editor, such as Dev-C++ or Visual Studio Code.
- Basic familiarity with navigating folders and opening source files.

### Running a Program

**Option 1 — Using Dev-C++**

1. Clone or download this repository.
2. Open the folder for the lab you want to study.
3. Open the relevant `.cpp` source file in Dev-C++.
4. Compile the program and review any compiler errors.
5. Run the program and test it with different inputs.

**Option 2 — Using GCC or MinGW**

Open a terminal in the directory containing the source file and run:

```bash
g++ program.cpp -o program
```

Execute the compiled program:

**Windows:**

```bash
program.exe
```

**Linux:**

```bash
./program
```

Replace `program.cpp` with the actual filename of the source file you want to compile.

## 🧠 Key Learning Outcomes

Working through these labs provides practical exposure to:

- **Procedural programming:** Writing programs using statements, expressions, conditions, and loops.
- **Problem decomposition:** Breaking problems into smaller functions and reusable operations.
- **Algorithmic thinking:** Applying searching, sorting, iteration, recursion, and numerical logic.
- **Data organization:** Representing and processing data using arrays, matrices, strings, and structures.
- **Memory fundamentals:** Exploring addresses, pointers, dereferencing, and pointer-based function arguments.
- **Persistent data handling:** Reading from and writing to files using C++ streams.

These outcomes describe the concepts covered by the lab sequence; individual proficiency develops through implementation, debugging, and independent practice.

## 👨‍💻 About the Author

**Muhammad Mehrab Ali**

BS Computer Science student at Foundation University, documenting practical coursework and developing programming fundamentals through hands-on implementation.

This repository represents a structured record of my work in C++ and my progression through core programming concepts.

## 🤝 Contributions and Learning

This repository is primarily a personal academic learning resource. Beginners are encouraged to use the examples to understand the concepts, experiment with the code, and develop their own solutions.

If you identify an error or have a constructive suggestion, feel free to open an issue or propose an improvement.

**Learning tip:** Try to understand the logic behind each program before copying or modifying it. Experiment with different inputs, predict the output, and debug your own mistakes to strengthen your problem-solving skills.

## 📄 Academic Context

This repository is associated with the Programming Fundamentals Lab (`CSC 102L`) at Foundation University. It is intended for educational and reference purposes.

---

**Maintained by Muhammad Mehrab Ali**

*Learning C++ one lab, one concept, and one problem at a time.*
