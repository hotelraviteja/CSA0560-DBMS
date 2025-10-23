# 📚 CSA0560-DBMS — Database Management Systems Repository

[![Subject](https://img.shields.io/badge/Course-CSA0560--DBMS-blue)]()
[![SQL](https://img.shields.io/badge/SQL-MySQL%2FPostgreSQL-orange)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

## 📖 Introduction

This repository contains assignments, lab programs, notes, and mini-projects for the course **CSA0560 — Database Management Systems (DBMS)**. It demonstrates core database concepts including relational modeling, SQL queries, normalization, transactions, indexing, and database design using ER diagrams.

The goal of this repo is to provide a structured, practical collection that helps students and developers understand how to design and implement relational databases for real-world applications.

## ✨ Contents / Features

- ER Diagrams and relational schema design
- DDL scripts (CREATE, ALTER, DROP)
- DML scripts (INSERT, UPDATE, DELETE)
- Complex SQL queries with JOINs, GROUP BY, HAVING, subqueries, set ops
- Constraints: PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL
- Views, Indexes, and Stored Procedures/Functions
- Triggers for enforcing business logic
- Transaction management and ACID properties demo
- Normalization examples (1NF → BCNF)
- Sample datasets and practice questions

## 🛠️ Technologies Used

- SQL (MySQL / PostgreSQL)
- ER Modeling tools (draw.io / Lucidchart)
- Optional: PL/pgSQL or MySQL Procedures
- Git / GitHub for version control

## 🧩 Repository Structure

```
CSA0560-DBMS/
├── schemas/            # DDL scripts (tables, constraints)
├── data/               # Sample CSV/SQL data for seeding
├── queries/            # Practice and assessment SQL queries
├── procedures/         # Stored procedures and functions
├── triggers/           # Trigger definitions and examples
├── views/              # Database views
├── er-diagrams/        # ERD images and source files
├── normalization/      # Normal forms with examples
├── mini-projects/      # End-to-end database design examples
└── README.md           # Documentation
```

## 📦 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/hotelraviteja/CSA0560-DBMS.git
   cd CSA0560-DBMS
   ```
2. Choose your DBMS (MySQL or PostgreSQL) and create a database:
   ```sql
   -- MySQL
   CREATE DATABASE college_db;
   USE college_db;

   -- PostgreSQL
   CREATE DATABASE college_db;
   \c college_db;
   ```
3. Run the DDL scripts from `schemas/` to create tables and constraints
4. Load sample data from `data/`
5. Execute queries from `queries/` to validate learning outcomes

## 🚀 Usage Examples

- Run complex JOINs to analyze relationships across entities
- Create indexes to optimize query performance
- Use transactions to ensure atomic updates (COMMIT/ROLLBACK)
- Implement triggers for auditing and constraints

## 📸 Screenshots / Visuals

- ER Diagram examples (see `er-diagrams/`)
- Sample query outputs (add screenshots for reports)

## 🎯 Real-World Value

- Learn how to design scalable, normalized database schemas
- Understand how to optimize queries and enforce data integrity
- Build a foundation for backend development and data engineering

## 👨‍💻 My Role

- Designed relational schemas and ER diagrams
- Authored SQL scripts and optimization strategies
- Implemented triggers, views, and stored procedures
- Documented best practices and learning notes

## 🔗 Helpful Links

- My Portfolio: https://hotelraviteja.github.io/Portfolio
- GitHub Profile: https://github.com/hotelraviteja
- MySQL Docs: https://dev.mysql.com/doc/
- PostgreSQL Docs: https://www.postgresql.org/docs/

## 🤝 Contributing

Contributions and suggestions are welcome. Feel free to open issues or submit PRs with additional examples, corrections, or enhancements.

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 📧 Contact

Ravi Teja  
Email: hotelraviteja@example.com  
LinkedIn: https://linkedin.com/in/hotelraviteja
