# Object-Oriented Programming Lab Manual — Java

**Author:** Muhammad Mehrab Ali

A structured collection of Java lab experiments covering programming fundamentals, object-oriented programming (OOP), graphical user interfaces, exception handling, and file I/O.

This repository documents my practical learning journey through Java, with each experiment focused on understanding core concepts and applying them through code. It is organized to help students revise fundamental topics, explore OOP principles, and practice Java programming through progressively advanced lab exercises.

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Lab Experiments](#lab-experiments)
- [Core Concepts Covered](#core-concepts-covered)
- [How to Run the Programs](#how-to-run-the-programs)
- [Repository Structure](#repository-structure)
- [Who Is This Repository For?](#who-is-this-repository-for)
- [Author](#author)

---

## Overview

Object-Oriented Programming is a fundamental programming paradigm used to design modular, reusable, and maintainable software.

This lab manual contains **15 Java experiments**, progressing from basic syntax and control structures to object-oriented design, Swing-based GUI development, exception handling, and file operations.

The experiments provide a foundation for understanding how Java programs are structured, how objects interact, how inheritance and polymorphism work, and how Java applications handle user input, errors, and files.

## Learning Objectives

By working through these experiments, students can develop an understanding of how to:

- Write, compile, and execute basic Java programs.
- Work with primitive data types, variables, expressions, arrays, and loops.
- Design methods with parameters, return types, and different invocation styles.
- Create classes and objects using encapsulation and constructors.
- Model relationships between classes through association and aggregation.
- Apply inheritance, method overloading, and method overriding.
- Understand shallow copying and deep copying of objects.
- Design abstract classes and implement interfaces.
- Organize code using user-defined Java packages.
- Build basic graphical interfaces using Java Swing.
- Handle exceptions and perform file input/output operations.

---

## Lab Experiments

The following table summarizes all 15 experiments and their principal learning outcomes.

| # | Experiment | Key Concepts Covered |
|---|---|---|
| 01 | Introduction to Java | Primitive data types, default values, arithmetic expressions, console output |
| 02 | Control Structures, Arrays & Loops | `Scanner` input, string handling, arrays, `for` loops |
| 03 | Methods | Static and instance methods, parameters, return types, array arguments |
| 04 | Classes & Objects | Encapsulation, constructors, getters and setters, `toString()` |
| 05 | Association | HAS-A relationships, aggregation between classes |
| 06 | Inheritance | `extends`, `super()`, hierarchical inheritance, static counters |
| 07 | Method Overloading | Compile-time polymorphism, overloaded methods |
| 08 | Method Overriding | Runtime polymorphism, overriding methods, `super` invocation |
| 09 | Object Copying | Shallow copy vs. deep copy using copy constructors |
| 10 | Abstraction | Abstract classes and abstract methods |
| 11 | Interfaces | Interface contracts, implementation, multiple interface types |
| 12 | Java Packages | User-defined packages, `package` and `import` |
| 13 | GUI Using Swing | `JFrame`, `JLabel`, `JTextField`, `JButton`, `JTextArea`, `ActionListener` |
| 14 | Exception Handling | `try`, `catch`, `finally`, exception handling |
| 15 | File I/O | `FileWriter`, `FileReader`, `BufferedWriter`, `BufferedReader` |

---

## Core Concepts Covered

### 1. Java Fundamentals

Experiments 01–03 establish the foundation for writing Java programs.

- Primitive data types and variables
- Default values and arithmetic expressions
- Console input and output
- Conditional and iterative control structures
- Arrays and string handling
- Method declarations, parameters, and return values
- Static and instance methods

### 2. Object-Oriented Programming

Experiments 04–11 focus on object-oriented design and the relationships between classes and objects.

- **Encapsulation:** Protecting object state through controlled access.
- **Association and Aggregation:** Representing relationships between independent objects.
- **Inheritance:** Reusing and extending functionality from existing classes.
- **Polymorphism:** Understanding compile-time method overloading and runtime method overriding.
- **Object Copying:** Exploring the differences between shallow and deep copies.
- **Abstraction:** Defining essential behavior through abstract classes and methods.
- **Interfaces:** Establishing behavioral contracts and supporting multiple interface implementations.

### 3. Java Organization and Application Development

Experiments 12–15 introduce practical features used in larger Java programs.

- **Packages:** Organizing classes into namespaces and managing imports.
- **GUI Development:** Creating graphical interfaces and responding to user actions with Swing.
- **Exception Handling:** Managing exceptional conditions with `try`, `catch`, and `finally`.
- **File I/O:** Reading and writing data using character streams and buffered readers and writers.

---

## How to Run the Programs

You need a Java Development Kit (JDK) installed on your system.

### Step 1: Verify Java Installation

Open a terminal or command prompt and execute:

```bash
java -version
javac -version
```

Both commands should display the installed Java runtime and compiler versions.

### Step 2: Clone the Repository

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your actual GitHub username and repository name.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### Step 3: Navigate to an Experiment

Open the directory containing the Java source file you want to run.

```bash
cd path/to/experiment
```

Replace the example path with the actual directory name in your repository.

### Step 4: Compile the Java Program

```bash
javac Main.java
```

Replace `Main.java` with the actual source filename. If the program uses packages or multiple source files, compile it according to its package structure and dependencies.

### Step 5: Execute the Program

```bash
java Main
```

Use the fully qualified class name when executing a packaged Java class. Swing applications may open a graphical window instead of displaying all output in the terminal.

**Note:** The commands above are examples. Actual filenames, class names, directory paths, and compilation requirements may differ between experiments.

---

## Repository Structure

The repository contains 15 lab experiments. A numbered directory structure can make the programs easier to navigate and maintain.

```text
java-oop-lab-manual/
├── README.md
├── 01-introduction-to-java/
├── 02-control-structures-arrays-loops/
├── 03-methods/
├── 04-classes-and-objects/
├── 05-association/
├── 06-inheritance/
├── 07-method-overloading/
├── 08-method-overriding/
├── 09-object-copying/
├── 10-abstraction/
├── 11-interfaces/
├── 12-java-packages/
├── 13-gui-using-swing/
├── 14-exception-handling/
└── 15-file-io/
```

*The structure above is a suggested organization. Adjust it to match the directories and files that actually exist in your repository.*

---

## Who Is This Repository For?

This repository is intended for:

- **Beginners learning Java:** Follow the experiments in sequence to build a programming foundation.
- **Students studying OOP:** Review important concepts and their practical implementation.
- **Students preparing for lab assessments:** Use the experiment list as a topic-by-topic revision guide.
- **Developers revisiting Java fundamentals:** Refresh concepts such as inheritance, polymorphism, interfaces, exceptions, and file handling.

---

## Author

**Muhammad Mehrab Ali**

Computer Science Student | Java Programming | Object-Oriented Programming

This repository represents practical work with Java programming concepts and serves as a reference for continued learning and development.

---

## Final Note

The best way to learn object-oriented programming is to write the code, execute it, inspect the output, investigate errors, and modify the examples to understand their behavior.

Use these experiments as a starting point for hands-on practice. Try changing the implementation, testing different inputs, and exploring edge cases rather than simply copying the source code.

**Learning objective:** Understand not only how the code works, but also why the concepts are used and when they are appropriate.

---

*Maintained by Muhammad Mehrab Ali | Java Object-Oriented Programming Lab Manual*
