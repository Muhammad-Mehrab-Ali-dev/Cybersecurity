# Database Systems, SQL & Smart Contracts Lab Manual

**Author:** Muhammad Mehrab Ali

A practical collection of university lab experiments covering relational database design, Microsoft SQL Server, advanced SQL programming, Power BI reporting, and smart contract development using Remix.

This repository documents hands-on exercises focused on database implementation, data retrieval, automation, reporting, and blockchain fundamentals. Each lab introduces practical concepts that help students understand how databases are designed, queried, maintained, and connected with reporting and smart contract technologies.

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Lab Experiments](#lab-experiments)
- [Technologies Used](#technologies-used)
- [Core Concepts Covered](#core-concepts-covered)
- [Getting Started](#getting-started)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Who Is This Repository For?](#who-is-this-repository-for)
- [Author](#author)

---

## Overview

This repository contains practical lab work spanning three major areas:

1. **Database Management:** Relational database design, entity relationships, SQL queries, views, triggers, stored procedures, and cursors.
2. **Data Reporting and Analytics:** Using SQL data with Power BI to explore registrations, courses, instructors, student credits, and related records.
3. **Blockchain and Smart Contracts:** Compiling, deploying, interacting with, and recording deployed smart contract addresses using Remix.

The experiments emphasize practical implementation and help build a foundation for working with structured data, database automation, reporting workflows, and blockchain-based applications.

## Learning Objectives

Through these lab experiments, students can develop practical familiarity with:

- Designing relational databases using Entity-Relationship Diagrams (ERDs).
- Selecting appropriate SQL Server data types and applying database constraints.
- Retrieving and analyzing related records using SQL joins and aggregate functions.
- Creating reusable SQL views for frequently used queries.
- Implementing triggers to record database deletion and update operations.
- Developing parameterized stored procedures.
- Iterating through query results using SQL cursors.
- Preparing SQL-based reports and visualizations with Power BI.
- Compiling and deploying smart contracts using Remix.
- Interacting with smart contract functions and recording deployment information.

---

## Lab Experiments

| Lab | Experiment | Key Concepts and Practical Work |
|---|---|---|
| 01 | Basic Introduction | Introduction to the lab environment and foundational concepts |
| 02 | Implementing an ERD in MS SQL Server | ERD implementation, data types, constraints, database diagram generation |
| 03 | SQL Joins & Aggregation Queries | School deans, professor counts by department, and combined professor, class, room, course, and department details |
| 04 | SQL Views | Creating views from Lab 03 queries and retrieving data through views |
| 05 | SQL Triggers | `FOR DELETE` and `FOR UPDATE` triggers, action logging in `DeletedLogs` |
| 06 | Stored Procedures | `CREATE PROCEDURE`, `EXEC`, parameters, dean lookup by school, professor counts, course and professor details |
| 07 | SQL Cursors | `EmployeeCursor`, row-by-row processing, calculating basic salary as 45% of gross salary |
| 09 | Power BI & SQL Reporting | Course registration counts, courses per instructor, student credits, registration details |
| 11 | Smart Contracts in Remix | `UserRegistry`, compilation, deployment, `addUser`, `getUser`, `calculateAverage` |
| 13 | Smart Contract Deployment & Verification | Recording deployed contract addresses and documenting deployment information |

**Note:** Lab numbers follow the numbering supplied for the original coursework. Labs 08, 10, and 12 are not included in this repository overview because their details were not provided.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Relational database implementation and SQL execution |
| SQL | Data retrieval, aggregation, database objects, and procedural operations |
| Power BI | Data reporting and visualization |
| Remix IDE | Smart contract development, compilation, and deployment |
| Solidity | Smart contract programming, where applicable to the Remix experiments |

*Solidity is listed as the likely smart contract language for Remix-based work. Confirm that the contracts in this repository are written in Solidity before treating it as a verified implementation detail.*

---

## Core Concepts Covered

### 1. Relational Database Design

**Related lab:** Lab 02

- Entity-Relationship Diagrams (ERDs)
- Database schema implementation
- SQL Server data types
- Database constraints
- Visual database diagrams

**Learning focus:** Translating a database design into a working relational schema while considering data integrity and relationships between entities.

### 2. SQL Queries, Joins & Aggregation

**Related lab:** Lab 03

- Retrieving related records from multiple tables
- Joining school, department, professor, class, room, and course data
- Using aggregate functions to count professors by department
- Applying SQL queries to practical academic database scenarios

**Learning focus:** Understanding how relational data can be combined and summarized to answer meaningful questions.

### 3. Views and Database Automation

**Related labs:** Labs 04–05

- Creating reusable views with `CREATE VIEW`
- Querying views to retrieve stored query results
- Implementing `FOR DELETE` and `FOR UPDATE` triggers
- Recording database operations in a logging table

**Learning focus:** Improving query reusability and exploring automated responses to database changes.

**Important distinction:** A SQL view generally stores a query definition rather than a separate copy of its result data. A trigger executes in response to a relevant database event.

### 4. Stored Procedures & Cursors

**Related labs:** Labs 06–07

- Creating and executing stored procedures
- Passing parameters to procedures
- Retrieving information about schools, departments, courses, and professors
- Iterating over employee records using a cursor
- Calculating basic salary from gross salary

**Learning focus:** Understanding procedural SQL, parameterized database operations, and row-by-row processing.

### 5. Data Reporting with Power BI

**Related lab:** Lab 09

- Analyzing course registration counts
- Examining courses associated with instructors
- Reviewing student credit information
- Displaying registration-related data
- Connecting database information with reporting workflows

**Learning focus:** Turning structured database records into reports that support analysis and interpretation.

### 6. Smart Contract Development & Deployment

**Related labs:** Labs 11 and 13

- Compiling a `UserRegistry` contract in Remix
- Deploying a smart contract
- Calling functions such as `addUser`, `getUser`, and `calculateAverage`
- Recording deployed contract addresses
- Documenting deployment and verification information

**Learning focus:** Understanding the basic development lifecycle of a smart contract, from compilation and deployment to function interaction.

---

## Getting Started

### Prerequisites

Install or access the tools required for the experiments you want to run:

- Microsoft SQL Server
- SQL Server Management Studio (SSMS), if used for database management
- Power BI Desktop for reporting experiments
- Remix IDE for smart contract experiments
- A compatible Solidity compiler version for the smart contracts, if applicable

### Working with SQL Server Labs

1. Open SQL Server Management Studio and connect to your SQL Server instance.
2. Open the SQL script associated with the experiment.
3. Review the database schema, tables, and relationships required by the script.
4. Execute the SQL statements in the appropriate order.
5. Inspect the results and test the queries with different inputs or database records.

For triggers, stored procedures, and cursors, examine the code carefully and verify the resulting database changes before proceeding.

### Working with Power BI

1. Open Power BI Desktop.
2. Connect to the relevant SQL Server database or use the supplied dataset, if available.
3. Load the required tables or query results.
4. Reproduce the registration, instructor, course, and student-credit reports.
5. Validate the report values against the underlying SQL data.

### Working with Remix

1. Open Remix IDE.
2. Load the smart contract source file.
3. Select a Solidity compiler version compatible with the contract's pragma declaration.
4. Compile the contract and inspect any warnings or errors.
5. Deploy it using an appropriate development environment.
6. Test the available functions and record the resulting contract address.

**Safety note:** Use a local or test environment for practice. Never publish private keys, seed phrases, credentials, or other secrets in this repository.

---

## Suggested Repository Structure

Organizing experiments by lab number makes the repository easier to navigate.

```text
database-sql-smart-contracts-labs/
├── README.md
├── Lab-01-Basic-Introduction/
├── Lab-02-ERD-SQL-Server/
├── Lab-03-SQL-Joins-Aggregation/
├── Lab-04-SQL-Views/
├── Lab-05-SQL-Triggers/
├── Lab-06-Stored-Procedures/
├── Lab-07-SQL-Cursors/
├── Lab-09-PowerBI-SQL-Reporting/
├── Lab-11-Smart-Contracts-Remix/
└── Lab-13-Contract-Deployment-Verification/
```

*This is a suggested structure, not a claim about the current contents of the repository. Adapt the directory names and file paths to match your actual files.*

---

## Who Is This Repository For?

- **Database students:** Practice relational database design and SQL programming.
- **Beginners learning SQL:** Explore joins, aggregation, views, triggers, procedures, and cursors.
- **Students learning data analytics:** Understand how SQL data can support Power BI reporting.
- **Blockchain beginners:** Follow introductory smart contract compilation, deployment, and interaction exercises.
- **Students revising laboratory work:** Use the experiment index as a structured reference for coursework and revision.

---

## Author

**Muhammad Mehrab Ali**

Computer Science Student | Database Systems | SQL | Data Analytics | Smart Contracts

This repository documents practical academic exercises and supports continued learning in database development, data reporting, and blockchain technologies.

---

## Final Note

The purpose of these experiments is not merely to execute SQL statements or deploy a contract. It is to understand how each component works, why it is used, and how its behavior can be tested.

As you explore the labs:

- Modify queries and compare the results.
- Test database constraints with valid and invalid inputs.
- Verify trigger behavior using controlled updates and deletions.
- Compare stored procedure outputs with direct SQL queries.
- Validate cursor calculations using sample employee records.
- Cross-check Power BI reports against their source data.
- Test smart contract functions with different inputs and inspect their outcomes.

**Learning goal:** Build a practical foundation in relational databases, SQL programming, reporting, and smart contract workflows through implementation, testing, and analysis.

---

*Maintained by Muhammad Mehrab Ali | Database, SQL & Smart Contracts Lab Manual*
