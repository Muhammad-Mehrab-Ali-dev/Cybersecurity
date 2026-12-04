# 8086 Assembly Language Programming Lab Manual

**Author:** Muhammad Mehrab Ali  
**Domain:** Computer Architecture | Assembly Language | Low-Level Programming  
**Platform:** Intel 8086 / x86 Architecture  
**Repository Type:** Academic Laboratory Work

---

## 📌 About This Repository

This repository contains my practical laboratory work in **8086 Assembly Language Programming**, covering fundamental concepts of processor architecture, registers, memory organization, arithmetic operations, bitwise logic, conditional execution, and looping constructs.

The experiments are organized into nine labs, progressing from basic machine architecture and introductory assembly programs to arithmetic algorithms and control-flow implementation.

The primary objective is to develop a strong understanding of how programs interact with processor registers, flags, memory, and instructions at the hardware level.

This repository is intended to help students, beginners, and anyone exploring low-level programming understand the concepts through structured laboratory exercises.

## 🎯 Learning Objectives

Through these laboratory exercises, I aim to develop practical understanding of:

- Intel processor architecture and register organization.
- The differences between 32-bit and 64-bit Intel machine configurations.
- Basic 8086 assembly program structure and execution.
- Data declaration using `DB` and `DW` directives.
- Binary arithmetic, multiplication, and division.
- Signed arithmetic and sign-extension instructions.
- Processor flags and conditional execution.
- Bitwise logical operations and bit masking.
- Character input/output and ASCII case conversion.
- Loops, counters, conditional branches, and repeated calculations.
- Number conversion, factorial calculation, and multiplication tables.
- Memory addressing and code segment offsets.

## 🛠️ Tools and Technologies

- **Assembly Language:** Intel 8086 Assembly
- **Assembler / Emulator:** EMU8086, where applicable
- **Architecture Concepts:** Intel x86 registers, memory, flags, and instruction execution
- **Core Instructions:** `MOV`, `ADD`, `SUB`, `MUL`, `DIV`, `NEG`, `AND`, `OR`, `XOR`, `NOT`, `TEST`, `CMP`, `CBW`, `CWD`, and loop/branch instructions

> **Note:** The 32-bit and 64-bit machine schematic exercise provides architectural context. The instruction-level programming exercises focus on 8086 assembly concepts and should not be interpreted as native 32-bit or 64-bit assembly programs.

---

## 📚 Laboratory Experiments

### LAB 1 — Register Set and Processor Architecture

**Coverage:** Exercises 1.1–1.2

- Introduction to register sets in Intel processors.
- Study of 32-bit and 64-bit Intel machine schematics.
- Understanding processor organization and the role of registers.

**Learning focus:** Building an architectural foundation for understanding how processors store and manipulate data.

### LAB 2 — Introduction to Assembly Programming

**Coverage:** Activity 2.1; Exercises 2.1–2.3

- Writing and executing a Hello World program.
- Displaying personal information, including name and date of birth.
- Exploring introductory EMU8086 programming examples.

**Learning focus:** Understanding basic program structure, execution, and introductory output operations.

### LAB 3 — Binary Arithmetic, Loops, and Character Operations

**Coverage:** Activities 3.1–3.4; Tasks 3.1–3.3

- Performing binary addition.
- Implementing loops and repeated execution.
- Working with character input/output.
- Converting character case.
- Displaying the alphabet.

**Learning focus:** Connecting arithmetic instructions and control flow with character-based operations.

### LAB 4 — Multi-Digit Arithmetic and Memory Offsets

**Coverage:** Activities 4.3–4.4; Exercises 4.1–4.3

- Single-digit and multi-digit addition.
- Formatting program output.
- Calculating the sum of five integers.
- Exploring code segment offsets.

**Learning focus:** Developing arithmetic logic while understanding output formatting and address-related concepts.

### LAB 5 — Data Directives, Flags, and Initial Values

**Coverage:** Activity 5.1; Exercises 5.1–5.3

- Declaring data using `DB` and `DW`.
- Observing processor flags after `ADD` operations.
- Exploring number ranges and data representation.
- Understanding initial values in assembly programs.

**Learning focus:** Understanding how data is declared, represented, and processed, including the effects of arithmetic on processor flags.

### LAB 6 — Multiplication, Division, and Arithmetic Expressions

**Coverage:** Activities 6.1–6.3; Exercises 6.1–6.2

- Performing multiplication and division.
- Exploring sign extension with `CBW` and `CWD`.
- Converting Celsius to Fahrenheit.
- Evaluating arithmetic expressions.
- Calculating the surface area of a box.

**Learning focus:** Applying arithmetic instructions and understanding signed values, operand sizes, and expression evaluation.

### LAB 7 — Logical Operations, Comparisons, and Bit Masking

**Coverage:** Activity 7.1; Exercises 7.1–7.5

- Performing negation with `NEG`.
- Applying bitwise operations using `AND`, `OR`, `XOR`, and `NOT`.
- Testing bits using `TEST`.
- Comparing operands using `CMP`.
- Applying bit masks to the `AX` register.

**Learning focus:** Understanding bit-level data manipulation, comparison results, and the role of flags in logical operations.

### LAB 8 — Series, Selection, and Repeated Calculations

**Coverage:** Activity 8.1; Exercises 8.1–8.5

- Printing numerical series.
- Calculating the sum of a series.
- Finding the smallest of three integers.
- Computing repeated sums and averages.
- Checking whether a value falls within a specified range.
- Converting integers into words.

**Learning focus:** Developing algorithmic thinking through iteration, comparisons, selection, accumulation, and number conversion.

### LAB 9 — Loops, Factorial, and Multiplication Tables

**Coverage:** Activity 9.1; Exercises 9.1–9.4

- Printing numerical series.
- Calculating the sum of the first ten numbers.
- Implementing conditional `while`-style loops.
- Calculating factorials.
- Generating multiplication tables.

**Learning focus:** Applying loop conditions, counters, arithmetic operations, and branching to solve common programming problems.

---

## 🧠 Concepts Practiced Across the Labs

| Concept | Practical Application |
|---|---|
| Registers | Storing operands and intermediate results |
| Data directives | Declaring byte and word-sized data |
| Arithmetic instructions | Addition, multiplication, division, and negation |
| Processor flags | Understanding arithmetic and comparison outcomes |
| Logical instructions | Manipulating individual bits |
| Conditional branching | Making decisions based on comparisons and flags |
| Loops | Repeating operations and processing sequences |
| Character handling | Displaying characters and converting letter case |
| Memory addressing | Understanding code segment offsets |
| Algorithm implementation | Solving problems such as factorial and series summation |

## 📂 Repository Structure

The repository is organized by laboratory number to make individual experiments easy to locate.

```text
8086-Assembly-Lab/
├── README.md
├── LAB-01/
├── LAB-02/
├── LAB-03/
├── LAB-04/
├── LAB-05/
├── LAB-06/
├── LAB-07/
├── LAB-08/
└── LAB-09/
```

*The directory names above are a suggested structure. Adjust them to match the actual filenames and folders in your repository.*

## 🚀 How to Explore the Experiments

1. Clone or download the repository.
2. Open the relevant lab folder.
3. Review the source code and identify the instructions being used.
4. Run compatible 8086 programs in EMU8086 or an appropriate 8086 emulator.
5. Observe register values, flags, output, and execution flow where supported.
6. Modify input values or instructions and investigate how program behavior changes.

## 🔍 Learning Approach

The goal of these experiments is not merely to reproduce assembly code, but to understand **why each instruction is used and how it affects program execution**.

For deeper practice, consider tracing register values after arithmetic instructions, examining relevant processor flags, testing boundary values, and comparing alternative implementations of the same problem.

## 👨‍💻 Author

**Muhammad Mehrab Ali**  
BS Computer Science Student

Interested in computer architecture, low-level programming, systems fundamentals, and cybersecurity.

---

*This repository documents academic laboratory exercises intended to strengthen foundational knowledge of assembly language and processor-level programming.*
