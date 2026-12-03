# Database Management Systems (DBMS) Lab Solutions

A structured collection of Database Management Systems lab exercises completed using **Microsoft SQL Server and SQL Server Management Studio (SSMS)**. This repository documents practical work in relational database design, ER modeling, SQL queries, integrity constraints, joins, views, and stored procedures.

Designed as both a record of academic lab work and a learning reference, this repository helps beginners understand how database concepts are translated into relational schemas and executable SQL statements.

## Table of Contents

- [Course Information](#course-information)
- [Technologies and Tools](#technologies-and-tools)
- [Repository Structure](#repository-structure)
- [Lab Exercises](#lab-exercises)
- [Prerequisites](#prerequisites)
- [How to Run the SQL Scripts](#how-to-run-the-sql-scripts)
- [Learning Outcomes](#learning-outcomes)
- [About the Author](#about-the-author)
- [Academic Integrity](#academic-integrity)

## Course Information

| Item                  | Details                              |
| --------------------- | ------------------------------------ |
| **Author**            | Muhammad Mehrab Ali                  |
| **Course**            | Database Management Systems Lab      |
| **Database Platform** | Microsoft SQL Server                 |
| **Development Tool**  | SQL Server Management Studio (SSMS)  |
| **Query Language**    | SQL / Transact-SQL (T-SQL)           |
| **Lab Coverage**      | Labs 01–12, excluding Lab 03         |
| **Sample Database**   | Northwind (for applicable exercises) |

## Technologies and Tools

- **Microsoft SQL Server** — Relational database management system.
- **SQL Server Management Studio (SSMS)** — Tool for creating databases, managing tables, and executing SQL queries.
- **SQL** — Language for defining, querying, and manipulating relational data.
- **Transact-SQL (T-SQL)** — SQL Server's procedural SQL extension.
- **Entity-Relationship Diagrams (ERDs)** — Visual representation of entities, relationships, and cardinalities.
- **Northwind Sample Database** — Sample dataset used for applicable query and aggregation exercises.

## Repository Structure

```text
DBMS-Labs-1-to-12/
├── README.md
├── DBMS ALL LABS Solutions.pdf
└── SQL_Scripts/
    ├── Lab02_ERD_Schemas.sql
    ├── Lab05_Constraints_DML.sql
    ├── Lab06_Basic_Queries.sql
    ├── Lab07_Aggregates_Subqueries.sql
    ├── Lab08_Cascading_Integrity.sql
    ├── Lab09_Library_Management.sql
    ├── Lab10_Joins_And_Case.sql
    ├── Lab11_Database_Views.sql
    └── Lab12_Stored_Procedures.sql
```

*The structure above reflects the documented repository layout. Update the filenames if your actual GitHub repository differs.*

## Lab Exercises

### Lab 01 — Introduction to Database Management Systems

**Focus:** Understanding database systems and their advantages over traditional file-based approaches.

Topics covered:

- File processing systems versus Database Management Systems (DBMS).
- Spreadsheets versus relational databases.
- Data redundancy and data consistency.
- Concurrent access to shared data.
- Database security and controlled access.
- The role of a DBMS in organizing and managing information.

**Learning objective:** Understand why database systems are used to store, organize, retrieve, and protect structured data.

### Lab 02 — Entity-Relationship Modeling and Relational Schema Design

**Focus:** Translating real-world requirements into conceptual data models and relational schemas.

Topics covered:

- Identifying entities and their attributes.
- Defining relationships between entities.
- Understanding relationship cardinality.
- Translating business rules into database structures.
- Mapping ER models to relational schemas.
- Designing schemas involving `Customer`, `Orders`, `Supplier`, `Item`, `Shipment`, `Product`, and `Company`.

**Learning objective:** Develop a foundation in database modeling and understand how conceptual designs map to relational structures.

### Lab 04 — Database Creation and SQL Server Management Studio

**Focus:** Setting up a database environment using Microsoft SQL Server.

Topics covered:

- Connecting to a SQL Server instance through SSMS.
- Understanding server connections and authentication.
- Creating databases through the SSMS graphical interface.
- Navigating database objects and management features.

**Learning objective:** Become familiar with the SQL Server environment and the basic workflow for managing databases.

### Lab 05 — Data Definition, Data Manipulation, and Constraints

**Focus:** Creating relational tables, inserting records, and enforcing data integrity.

Topics covered:

- Creating tables with `CREATE TABLE`.
- Inserting records using `INSERT`.
- Defining primary keys and foreign keys.
- Applying integrity constraints.
- Using the `LEN()` function.
- Testing entity integrity and domain constraints.

**Learning objective:** Build tables with appropriate constraints and understand how SQL Server prevents invalid or inconsistent data.

### Lab 06 — Basic SQL Queries and Data Filtering

**Focus:** Retrieving, filtering, sorting, and presenting relational data.

Topics covered:

- Selecting data with `SELECT`.
- Filtering records using `WHERE`.
- Pattern matching with `LIKE`.
- Range-based filtering with `BETWEEN`.
- Sorting results with `ORDER BY`.
- Creating computed columns, including annual salary calculations.

**Learning objective:** Write SQL queries that retrieve relevant information and present results in a meaningful order.

### Lab 07 — Aggregate Functions and Subqueries

**Focus:** Summarizing data and using nested queries to solve more complex retrieval problems.

Topics covered:

- Counting records with `COUNT()`.
- Finding maximum and minimum values using `MAX()` and `MIN()`.
- Calculating averages with `AVG()`.
- Grouping records using `GROUP BY`.
- Writing nested and scalar subqueries.
- Using the `ALL` operator in comparisons.
- Working with the applicable Northwind and Employee schemas.

**Learning objective:** Analyze relational data using aggregate functions, grouping, and subqueries.

### Lab 08 — Referential Integrity and Cascading Actions

**Focus:** Managing relationships between parent and child records.

Topics covered:

- Defining foreign key relationships.
- Understanding referential integrity.
- Using `ON DELETE SET NULL`.
- Using `ON UPDATE CASCADE`.
- Examining how changes to referenced records affect related data.
- Applying cascading rules to the `Albums` and `Tracks` schema.

**Learning objective:** Understand how foreign key actions preserve valid relationships and influence data modification behavior.

### Lab 09 — Library Management System

**Focus:** Designing and implementing a database for a practical library management scenario.

Topics covered:

- Analyzing requirements and identifying entities.
- Defining attributes and relationships.
- Establishing business rules.
- Designing an Entity-Relationship Diagram (ERD).
- Mapping the ERD to relational tables.
- Creating the database schema using SQL.
- Implementing the design through SQL statements.

**Learning objective:** Apply database design principles to a complete case study, from requirement analysis to SQL implementation.

### Lab 10 — SQL Joins and Conditional Updates

**Focus:** Combining related data and applying conditional changes to records.

Topics covered:

- Retrieving matching records with `INNER JOIN`.
- Preserving unmatched left-side records with `LEFT JOIN`.
- Using self-joins to represent hierarchical relationships.
- Modeling Employee–Manager relationships.
- Grouping joined results with `GROUP BY`.
- Applying conditional updates using `UPDATE` and `CASE`.

**Learning objective:** Retrieve related information across tables and implement conditional data modifications.

### Lab 11 — Database Views

**Focus:** Creating reusable query-based database views.

Topics covered:

- Creating views from a single table.
- Creating views from multiple tables using joins.
- Retrieving data through views.
- Updating records through eligible views.
- Examining how view-based updates propagate to underlying tables.
- Understanding practical considerations when modifying data through views.

**Learning objective:** Understand how views simplify data access and how changes through updatable views affect base tables.

### Lab 12 — Stored Procedures and T-SQL Variables

**Focus:** Encapsulating database operations in reusable T-SQL procedures.

Topics covered:

- Creating stored procedures with `CREATE PROCEDURE`.
- Defining and passing procedure parameters.
- Declaring local variables with `DECLARE`.
- Using `MIN()` and `MAX()` aggregate functions.
- Combining related tables with joins.
- Displaying messages using `PRINT`.
- Executing parameterized database operations.

**Learning objective:** Build reusable database logic and understand the fundamentals of procedural programming in T-SQL.

> **Lab numbering:** Lab 03 is omitted from the supplied lab sequence. The numbering is preserved rather than renumbering the remaining exercises.

## Prerequisites

Before running the practical exercises, ensure that you have:

- Microsoft SQL Server installed and running.
- SQL Server Management Studio (SSMS) installed.
- Access to a SQL Server instance with permission to create databases and tables.
- The repository cloned or downloaded to your local machine.
- The Northwind Sample Database installed for the exercises that depend on it.

## How to Run the SQL Scripts

### 1. Clone the Repository

Open a terminal and execute:

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd DBMS-Labs-1-to-12
```

Replace `<YOUR-GITHUB-REPOSITORY-URL>` with your actual repository URL.

### 2. Connect to SQL Server

1. Open SQL Server Management Studio.
2. Connect to your SQL Server instance.
3. Verify that your account has the required database permissions.

### 3. Create a Practice Database

For exercises designed to run independently, create a dedicated practice database:

```sql
CREATE DATABASE DBMS_Labs_Practice;
GO

USE DBMS_Labs_Practice;
GO
```

**Important:** The `USE` statement selects the database only for the current connection. If a script opens a new connection or specifies a different database, verify its execution context before running it.

### 4. Open and Execute a Script

1. Navigate to the `SQL_Scripts/` directory.
2. Open the relevant `.sql` file in SSMS.
3. Read the script and identify its database dependencies.
4. Execute the table-creation and sample-data statements first, where applicable.
5. Execute the remaining queries and inspect the Results and Messages panes.
6. Verify the output against the intended query behavior.

### 5. Check Dependencies Before Execution

- **Lab 02:** Review the schema definitions and modeling exercises.
- **Lab 05:** Ensure tables and required constraints are created before inserting dependent records.
- **Lab 07:** Select the correct database and confirm that the required Northwind or Employee tables exist.
- **Lab 08:** Check foreign key dependencies and test cascading behavior using controlled sample data.
- **Lab 09:** Create the library schema before executing queries that reference its tables.
- **Lab 10–12:** Confirm that the relevant tables, columns, and sample records exist before executing joins, views, or stored procedures.

**Best practice:** Run exercises in a dedicated practice environment. Review `UPDATE`, `DELETE`, and cascading operations before execution, especially when working with non-test data.

## Learning Outcomes

By completing these exercises, learners can develop practical familiarity with:

- Relational database fundamentals and the role of a DBMS.
- Entity-Relationship modeling, cardinality, and relational schema design.
- Database creation and management in SQL Server.
- DDL, DML, primary keys, foreign keys, and integrity constraints.
- Data retrieval, filtering, sorting, and computed columns.
- Aggregate functions, grouping, and nested subqueries.
- Referential integrity and cascading foreign key actions.
- Database design through a Library Management System case study.
- Inner joins, left joins, self-joins, and conditional updates.
- Creating views and examining their interaction with base tables.
- Writing parameterized stored procedures and using T-SQL variables.

## About the Author

**Muhammad Mehrab Ali**
Computer Science Undergraduate | Interested in Systems, Networking, and Database Engineering

This repository documents my DBMS lab work and practical learning with relational database design and SQL Server. It serves as a structured reference for reviewing core database concepts, practicing SQL queries, and understanding how database theory translates into implementation.

## Academic Integrity

This repository is intended for educational reference, revision, and demonstration of practical learning. Students using these materials should follow their institution's academic integrity policies, understand the underlying concepts, and develop their own solutions where required.

---

**Repository purpose:** Documenting practical DBMS coursework while building a stronger foundation in relational database design, SQL, and backend data management.
