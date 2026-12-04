# Data Structures & Algorithms — Java Lab Manual

**Author:** Muhammad Mehrab Ali

A practical collection of Java lab experiments covering programming fundamentals, linear data structures, trees, hashing, heaps, graphs, and memory management.

This repository documents hands-on laboratory work designed to develop a strong foundation in Data Structures and Algorithms (DSA). The experiments progress from Java fundamentals and arrays to linked lists, stacks, queues, trees, hash tables, heaps, and graph representations.

The goal is to understand how data structures work internally, how operations are implemented, and how different approaches affect program organization, efficiency, and problem-solving.

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Lab Tasks](#lab-tasks)
- [Core Concepts Covered](#core-concepts-covered)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Who Is This Repository For?](#who-is-this-repository-for)
- [Author](#author)

---

## Overview

Data Structures and Algorithms are fundamental to writing efficient, organized, and scalable programs. Understanding them requires more than knowing their definitions; it requires implementing operations, testing edge cases, and analyzing their behavior.

This repository contains **15 numbered lab tasks** covering the following areas:

- Java programming fundamentals and execution-time measurement
- Static, dynamic, and multidimensional arrays
- Stack and queue implementations using arrays
- Circular queues, priority queues, and deque implementation
- Singly and doubly linked lists
- Semester project proposal and planning
- Binary trees, tree traversals, and binary search trees
- Balanced trees and hashing-based dictionaries
- Hash tables and heap data structures
- Graph representations, graph traversals, and memory management

Each experiment serves as a practical reference for students learning how to implement and reason about fundamental data structures.

## Learning Objectives

By studying and implementing these lab tasks, students can develop the ability to:

- Write and execute Java programs while measuring execution time.
- Understand static, dynamic, and multidimensional arrays.
- Implement stack and queue operations using arrays.
- Understand circular queue behavior and deque operations.
- Create and manipulate singly and doubly linked lists.
- Represent hierarchical data using binary trees.
- Implement binary search trees and understand balanced trees.
- Explore dictionaries and hash tables for key-based data access.
- Understand heap structures and their fundamental operations.
- Represent graphs using adjacency lists and adjacency matrices.
- Explore graph traversal techniques.
- Investigate memory allocation, references, and resource management in Java.
- Analyze data structure behavior through practical testing and experimentation.

---

## Lab Tasks

The following table summarizes the experiments and their principal concepts.

| Lab Task | Experiment | Key Concepts Covered |
|---|---|---|
| 01 | Overview of Java Language and Measuring Execution Time | Java fundamentals, program execution, execution-time measurement |
| 02 | Arrays: Static, Dynamic and Multidimensional | Array declaration, initialization, traversal, dynamic arrays, multidimensional arrays |
| 03 | Array-Based Stack Implementation | LIFO principle, `push`, `pop`, `peek`, overflow and underflow |
| 04 | Array-Based Queue Implementation | FIFO principle, `enqueue`, `dequeue`, front and rear management |
| 05 | Circular and Priority Queues | Circular queue operations, priority-based processing, deque using a circular array |
| 06 | Singly Linked List | Nodes, references, insertion, deletion, traversal |
| 07 | Doubly Linked List | Previous and next references, bidirectional traversal, insertion and deletion |
| 08 | Semester Project Proposal | Project guidelines, problem definition, objectives, scope and planning |
| 09 | Binary Trees and Tree Traversals | Binary tree structure, preorder, inorder, postorder, level-order traversal |
| 10 | Binary Search Trees | Ordered tree structure, searching, insertion, deletion |
| 11 | Balanced Trees | Tree balance, height, efficient searching and insertion |
| 12 | Dictionary Using Hashing | Dictionary concepts, key-value mapping, hashing fundamentals |
| 13 | Dictionary Using Hashing and HashTable | Hash tables, key-based access, collision-handling concepts |
| 14 | Heap | Heap properties, insertion, deletion, minimum and maximum elements |
| 15 | Graphs, Graph Traversals and Memory Management | Adjacency lists, adjacency matrices, graph traversal, memory management |

**Note:** The original lab numbering has been preserved. Lab Task 12 was listed in the marks table but its detailed task section was not provided. Lab Tasks 05, 08, and 15 also had alternative titles in the supplied material; the table combines the relevant topics without claiming a particular implementation that has not been verified.

---

## Core Concepts Covered

### 1. Java Fundamentals and Arrays

**Related labs:** 01–02

- Java program structure and execution
- Measuring program execution time
- Static and dynamic array concepts
- Multidimensional arrays
- Array initialization, traversal, and element access

**Learning focus:** Understand how Java programs execute and how arrays store and organize collections of elements.

### 2. Linear Data Structures

**Related labs:** 03–07

- **Stack:** A Last-In, First-Out (LIFO) structure.
- **Queue:** A First-In, First-Out (FIFO) structure.
- **Circular Queue:** A queue that reuses array positions by wrapping around.
- **Priority Queue:** A queue that processes elements according to priority.
- **Deque:** A double-ended queue that supports operations at both ends.
- **Singly Linked List:** A sequence of nodes connected through next references.
- **Doubly Linked List:** A sequence of nodes connected through previous and next references.

**Learning focus:** Understand how data is stored, accessed, inserted, and removed using different linear data structures.

### 3. Project Planning

**Related lab:** 08

- Identifying a problem
- Defining project objectives
- Establishing project scope
- Planning implementation and deliverables

**Learning focus:** Develop a structured approach to planning a semester project before implementation begins.

### 4. Trees and Tree Traversals

**Related labs:** 09–11

- Binary tree structure
- Preorder, inorder, and postorder traversal
- Level-order traversal
- Binary search tree properties
- Searching and updating tree elements
- Balanced tree concepts and height

**Learning focus:** Understand hierarchical data representation, traversal strategies, and how tree structure affects operation efficiency.

### 5. Hashing and Dictionaries

**Related labs:** 12–13

- Dictionary data structures
- Key-value relationships
- Hash functions and index calculation
- Hash table fundamentals
- Collision-handling concepts

**Learning focus:** Understand how hashing supports efficient key-based data access and why collision handling matters.

### 6. Heap Data Structures

**Related lab:** 14

- Heap structure and ordering properties
- Min-heap and max-heap concepts
- Insertion and removal operations
- Retrieving minimum or maximum elements

**Learning focus:** Understand how heaps organize elements for priority-based processing.

### 7. Graphs and Memory Management

**Related lab:** 15

- Graph vertices and edges
- Adjacency matrix representation
- Adjacency list representation
- Graph traversal concepts
- Java references and object lifetime
- Memory management fundamentals

**Learning focus:** Explore how relationships between entities are represented and traversed, while understanding how Java manages objects and memory.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Implementing and testing data structures and algorithms |
| JDK | Compiling and executing Java programs |
| Git | Tracking changes to source code |
| GitHub | Hosting the repository and documenting lab work |

---

## Getting Started

### Prerequisites

Before running the experiments, make sure you have:

- A Java Development Kit (JDK) installed.
- A code editor or Java IDE, such as Visual Studio Code, IntelliJ IDEA, or Eclipse.
- Basic familiarity with Java syntax and command-line operations.

### Step 1: Verify Java Installation

Open a terminal or command prompt and run:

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

### Step 3: Navigate to a Lab

Open the directory containing the Java source file you want to execute.

```bash
cd path/to/lab
```

Replace the example path with the actual directory in your repository.

### Step 4: Compile the Program

For a standalone Java source file:

```bash
javac Main.java
```

Replace `Main.java` with the actual source filename.

### Step 5: Run the Program

```bash
java Main
```

Use the appropriate class name and compilation procedure for your implementation. Programs involving packages or multiple source files may require additional compilation steps.

---

## Suggested Repository Structure

A numbered directory structure helps beginners navigate the experiments and makes the repository easier to maintain.

```text
java-data-structures-lab/
├── README.md
├── Lab-01-Java-Introduction/
├── Lab-02-Arrays/
├── Lab-03-Array-Based-Stack/
├── Lab-04-Array-Based-Queue/
├── Lab-05-Circular-and-Priority-Queues/
├── Lab-06-Singly-Linked-List/
├── Lab-07-Doubly-Linked-List/
├── Lab-08-Semester-Project-Proposal/
├── Lab-09-Binary-Trees-and-Traversals/
├── Lab-10-Binary-Search-Trees/
├── Lab-11-Balanced-Trees/
├── Lab-12-Dictionary-Using-Hashing/
├── Lab-13-HashTable/
├── Lab-14-Heap/
└── Lab-15-Graphs-and-Memory-Management/
```

*This is a suggested directory layout. Update it to reflect the actual files and folders in your GitHub repository.*

---

## Who Is This Repository For?

- **Beginners learning Java:** Build familiarity with arrays, references, and core programming concepts.
- **Students studying Data Structures and Algorithms:** Review fundamental data structures and their operations.
- **Students preparing for lab assessments:** Use the numbered experiment list as a revision guide.
- **Developers strengthening problem-solving skills:** Explore how different data structures organize and process information.
- **Learners preparing for technical interviews:** Revise foundational concepts that frequently appear in programming discussions.

---

## Author

**Muhammad Mehrab Ali**

Computer Science Student | Java | Data Structures & Algorithms

This repository documents practical academic work and supports continued learning in programming, data organization, algorithmic thinking, and software development.

---

## Final Note

Understanding a data structure means knowing more than its definition. It means understanding how its operations work, what happens in edge cases, and how the choice of structure affects performance.

As you work through these experiments:

- Test empty and full stack and queue conditions.
- Handle edge cases when inserting or deleting linked-list nodes.
- Compare different tree traversal orders.
- Test searches for both existing and missing tree elements.
- Investigate hash collisions and their resolution.
- Verify heap ordering after insertion and deletion.
- Compare adjacency lists and adjacency matrices for different graph structures.
- Measure program execution time carefully and recognize that results depend on input size, JVM behavior, and the measurement method.

**Learning objective:** Build a practical understanding of fundamental data structures through implementation, testing, debugging, and analysis—not just memorization.

---

*Maintained by Muhammad Mehrab Ali | Data Structures & Algorithms — Java Lab Manual*
