# Artificial Intelligence Lab — Python, Search Algorithms & Knowledge Representation

**Author:** Muhammad Mehrab Ali

A practical collection of Artificial Intelligence (AI) lab experiments covering Python programming, search algorithms, heuristic problem-solving, adversarial search, logic programming, expert systems, and knowledge representation.

This repository documents hands-on academic work designed to build a foundation in classical AI techniques. The experiments progress from Python fundamentals to search-based problem-solving, game-playing strategies, Prolog, logical reasoning, and structured knowledge representation.

The goal is to understand how AI techniques work, how problems can be represented computationally, and how intelligent systems explore possibilities, make decisions, and reason from available information.

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Experiments Included](#experiments-included)
- [Core Concepts Covered](#core-concepts-covered)
- [Technologies and Tools](#technologies-and-tools)
- [Getting Started](#getting-started)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Who Is This Repository For?](#who-is-this-repository-for)
- [Author](#author)

---

## Overview

Artificial Intelligence combines algorithms, logical reasoning, search strategies, and knowledge representation to solve problems that require intelligent decision-making.

This repository contains **14 AI lab experiments** based on the *AI Lab — Version 2.0, Revised Summer 2023* manual.

The experiments cover several foundational areas:

- Python programming and object-oriented concepts
- Uninformed search algorithms
- Heuristic search and informed problem-solving
- Adversarial search and game-playing procedures
- The Wumpus World environment
- Prolog and first-order logic
- Unification, recursion, and expert systems
- File handling and regular expressions
- AND/OR graphs, constraint satisfaction, and knowledge representation

Together, these topics provide a foundation for understanding classical AI approaches and implementing them through practical programming exercises.

## Learning Objectives

By studying and implementing these experiments, students can develop the ability to:

- Write Python programs using functions, loops, control structures, and data collections.
- Apply object-oriented programming concepts, including classes and inheritance.
- Understand and implement Depth-First Search (DFS) and Breadth-First Search (BFS).
- Explore state-space search through the Romanian problem.
- Understand heuristic evaluation and informed search strategies.
- Apply minimax reasoning to adversarial games such as Nim.
- Explore intelligent-agent environments through Wumpus World.
- Represent facts and rules using Prolog.
- Understand unification, recursion, and first-order logic.
- Explore forward chaining, backward chaining, and expert-system reasoning.
- Process files and patterns using regular expressions.
- Understand AND/OR graphs and constraint satisfaction techniques.
- Represent relationships and concepts using semantic networks and conceptual graphs.

---

## Experiments Included

The following table summarizes the 14 experiments and their principal learning objectives.

| # | Experiment | Key Concepts Covered |
|---|---|---|
| 01 | Introduction to Python | Basic functions, control structures, loops, functions |
| 02 | Python Data Structures, OOP & Modules | Lists, tuples, sets, dictionaries, classes, inheritance, modules |
| 03 | Depth-First Search (DFS) | Graph traversal, depth-oriented exploration, visited states |
| 04 | Breadth-First Search (BFS) | Graph traversal, queue-based exploration, level-wise search |
| 05 | Uninformed Searching on the Romanian Problem | State-space representation, search strategies, Romanian route-finding problem |
| 06 | Heuristics | Heuristic functions, informed search, A* search as listed in the marks table |
| 07 | Minimax Procedure on Nim | Game trees, adversarial decision-making, minimax search |
| 08 | Wumpus World | Intelligent agents, environment representation, logical reasoning |
| 09 | Introduction to Prolog and SWI-Prolog | Logic programming, Prolog installation, facts, rules, queries, first-order logic |
| 10 | Unification, Recursion, First-Order Logic & Expert Systems | Unification, recursive rules, forward chaining, backward chaining, expert systems |
| 11 | File Handling & Regular Expressions | File operations, text processing, pattern matching |
| 12 | AND/OR Graphs | Problem decomposition, alternative solution paths, constraint satisfaction as listed in the marks table |
| 13 | Semantic Networks & Conceptual Graphs | Knowledge representation, concepts, relationships, constraint satisfaction as listed in the marks table |
| 14 | Revision of Concepts & Project Work | Review of AI fundamentals, integration of concepts, practical project work |

**Documentation note:** Some experiment headings differ from the corresponding entries in the marks table. For example, Experiment 05 is titled around uninformed searching in the experiment list, while the marks table mentions Hill Climbing and Beam Search. Experiment 08 is titled Wumpus World, while the marks table mentions Alpha-Beta Pruning. The table above preserves these distinctions instead of assuming that the alternative topics were implemented in the same experiment.

---

## Core Concepts Covered

### 1. Python Programming Fundamentals

**Related experiments:** 01–02

- Functions and reusable code
- Conditional statements and loops
- Lists, tuples, sets, and dictionaries
- Classes and inheritance
- Modules and code organization

**Learning focus:** Build the programming foundation needed to implement AI algorithms and organize their supporting code.

### 2. Search Algorithms

**Related experiments:** 03–06

- Depth-First Search (DFS)
- Breadth-First Search (BFS)
- State-space representation
- Uninformed search
- Heuristic functions
- Informed search and A* concepts

**Learning focus:** Understand how search algorithms explore possible states and how heuristics can guide the search toward a goal.

### 3. Adversarial Search and Intelligent Environments

**Related experiments:** 07–08

- Game-state representation
- Minimax decision-making
- Game trees
- Nim as a game-playing problem
- Wumpus World and intelligent-agent environments

**Learning focus:** Explore decision-making in environments where actions, rules, and possible outcomes determine an agent's behavior.

*Alpha-beta pruning is listed in the marks table for Experiment 08. Its implementation should be documented separately if it exists in the corresponding source files.*

### 4. Logic Programming and Expert Systems

**Related experiments:** 09–10

- Prolog facts and rules
- Queries and logical inference
- Unification
- Recursion
- First-order logic
- Forward chaining and backward chaining
- Expert-system fundamentals

**Learning focus:** Represent knowledge as facts and rules, and understand how logical systems derive conclusions from available information.

### 5. File Handling and Pattern Matching

**Related experiment:** 11

- File reading and writing
- Text processing
- Regular expressions
- Pattern matching and validation

**Learning focus:** Process external data and identify patterns using Python's file-handling capabilities and regular-expression tools.

### 6. Problem Decomposition and Knowledge Representation

**Related experiments:** 12–13

- AND/OR graph structures
- Constraint satisfaction concepts
- Semantic networks
- Conceptual graphs
- Relationships between entities and concepts

**Learning focus:** Understand how problems and domain knowledge can be represented in structured forms that support reasoning and problem-solving.

### 7. Revision and Project Work

**Related experiment:** 14

- Revision of foundational AI concepts
- Applying previously studied techniques
- Integrating programming and problem-solving skills
- Developing and documenting practical project work

**Learning focus:** Consolidate individual concepts and apply them in a broader practical context.

---

## Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| Python | Implementing programming exercises and AI algorithms |
| Prolog | Logic programming, facts, rules, and inference |
| SWI-Prolog | Executing and testing Prolog programs |
| Regular Expressions | Pattern matching and text processing |
| Git | Version control and change tracking |
| GitHub | Source-code hosting and project documentation |

The specific libraries and tools used may vary between experiments.

---

## Getting Started

### Prerequisites

Before running the experiments, ensure that you have the relevant tools installed:

- Python 3
- A code editor, such as Visual Studio Code or PyCharm
- SWI-Prolog for Prolog-based experiments
- Git, if you want to clone and manage the repository locally

### Step 1: Verify Python Installation

Open a terminal or command prompt:

```bash
python --version
```

On some systems, use:

```bash
python3 --version
```

### Step 2: Clone the Repository

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your actual GitHub username and repository name.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### Step 3: Navigate to an Experiment

Open the folder containing the experiment you want to run.

```bash
cd path/to/experiment
```

Replace the example path with the actual directory name.

### Step 4: Run a Python Program

For a Python source file:

```bash
python main.py
```

If your system uses `python3`, run:

```bash
python3 main.py
```

Replace `main.py` with the actual filename.

### Step 5: Run a Prolog Program

Open SWI-Prolog and load the relevant `.pl` file. From the SWI-Prolog interpreter, you can use:

```prolog
?- [filename].
```

Replace `filename` with the source filename without the `.pl` extension. You can then execute the queries defined by the experiment.

**Note:** These are general execution examples. The actual filenames, dependencies, input formats, and run commands may differ between experiments.

---

## Suggested Repository Structure

A numbered folder structure makes the experiments easier to navigate and helps beginners find relevant implementations.

```text
artificial-intelligence-lab/
├── README.md
├── Experiment-01-Python-Fundamentals/
├── Experiment-02-Python-Data-Structures-OOP/
├── Experiment-03-Depth-First-Search/
├── Experiment-04-Breadth-First-Search/
├── Experiment-05-Romanian-Problem-Search/
├── Experiment-06-Heuristic-Search/
├── Experiment-07-Minimax-Nim/
├── Experiment-08-Wumpus-World/
├── Experiment-09-Prolog-SWI-Prolog/
├── Experiment-10-Logic-and-Expert-Systems/
├── Experiment-11-File-Handling-Regular-Expressions/
├── Experiment-12-AND-OR-Graphs/
├── Experiment-13-Semantic-Networks-Conceptual-Graphs/
└── Experiment-14-Revision-and-Project/
```

*This is a suggested layout, not a claim about the current contents of the repository. Adjust it to match your actual files and folders.*

---

## Who Is This Repository For?

- **Students learning Artificial Intelligence:** Explore foundational AI concepts through practical lab exercises.
- **Python beginners:** Strengthen programming fundamentals before moving to algorithmic problem-solving.
- **Students studying search algorithms:** Review graph traversal, state-space exploration, and heuristic techniques.
- **Learners exploring logic programming:** Understand Prolog, unification, recursion, and rule-based reasoning.
- **Students preparing for lab assessments:** Use the experiment index as a structured revision guide.
- **Developers revisiting classical AI:** Review fundamental approaches to search, decision-making, and knowledge representation.

---

## Author

**Muhammad Mehrab Ali**

Computer Science Student | Python | Artificial Intelligence | Search Algorithms

This repository documents academic laboratory work and supports continued learning in AI programming, logical reasoning, algorithm design, and knowledge representation.

---

## Final Note

Artificial Intelligence is best learned by implementing algorithms, testing their behavior, and examining the decisions they make.

As you work through these experiments:

- Trace DFS and BFS step by step on small graphs.
- Compare search behavior using different starting states and goal nodes.
- Examine how heuristic values influence informed search.
- Test minimax decisions using different Nim configurations.
- Represent Prolog knowledge using facts and rules, then test queries.
- Investigate how unification and recursion affect logical inference.
- Test file-processing programs with different inputs and edge cases.
- Represent a problem as an AND/OR graph and identify alternative solution paths.
- Build small knowledge representations using semantic networks or conceptual graphs.

**Learning objective:** Develop a practical understanding of classical AI by implementing, testing, debugging, and analyzing algorithms rather than relying only on theoretical definitions.

---

*Maintained by Muhammad Mehrab Ali | Artificial Intelligence Lab Manual*
