# 📘 DAY 2 — FULL DETAILED NOTES
## Database Languages | DBA | Database Users | 3-Schema Architecture
### Subject: DBMS | Inspiration: Dr. Rajiv Chopra's *"Database Management Systems"*

---

> 💡 **How to use these notes:** Read each section carefully. Don't just memorize — **understand the WHY**. After every section, close the notes and try to reproduce the concept in your own words. That is how Dr. Chopra's approach works — build intuition, not rote memory.

---

# 🗂️ TABLE OF CONTENTS

1. [What is a Database Language?](#1-what-is-a-database-language)
2. [DDL — Data Definition Language](#2-ddl--data-definition-language)
3. [DML — Data Manipulation Language](#3-dml--data-manipulation-language)
4. [DCL — Data Control Language](#4-dcl--data-control-language)
5. [TCL — Transaction Control Language](#5-tcl--transaction-control-language)
6. [DBA — Database Administrator](#6-dba--database-administrator)
7. [Types of Database Users](#7-types-of-database-users)
8. [Data Dictionary (System Catalog)](#8-data-dictionary-system-catalog)
9. [Schema Level Mappings](#9-schema-level-mappings)
10. [Full Answers to All Practice Questions](#10-full-answers-to-all-practice-questions)

---

# 1. What is a Database Language?

## 🔍 The Problem First (Why do we even need a language?)

Imagine you have a huge filing cabinet with thousands of folders. You want to:
- **Add** a new folder
- **Find** a specific document
- **Change** some information in a document
- **Delete** an old folder
- **Restrict** who can open certain drawers

You need instructions — a **language** — to tell the filing clerk (DBMS) exactly what to do.

A **Database Language** is a set of commands/instructions that users and programmers use to communicate with the DBMS.

## 📌 Classification of Database Languages

```
                  Database Languages
                         │
       ┌─────────────────┼──────────────────┬─────────────────┐
       │                 │                  │                 │
      DDL               DML               DCL               TCL
(Define Structure) (Manipulate Data) (Control Access) (Transactions)
```

| Language | Full Form | Main Job |
|----------|-----------|----------|
| **DDL** | Data Definition Language | Create/modify/delete structure (schema) |
| **DML** | Data Manipulation Language | Insert/update/delete/retrieve actual data |
| **DCL** | Data Control Language | Grant/revoke user permissions |
| **TCL** | Transaction Control Language | Manage transaction operations |

> 📖 **Dr. Chopra's Perspective:** "Think of a DBMS as a bank vault. DDL builds the vault and its compartments. DML puts money in and takes money out. DCL decides who gets a key. TCL ensures that every transaction (deposit/withdrawal) is either fully completed or completely undone — never half done."

---

# 2. DDL — Data Definition Language

## 🔍 What is DDL?

**DDL (Data Definition Language)** is used to define and manage the **structure (schema)** of the database. It does NOT deal with the actual data stored — only the blueprint/skeleton.

When you issue a DDL command, the DBMS stores the resulting schema definition in the **Data Dictionary (System Catalog)**.

> **Key Insight:** DDL commands are **auto-committed** — they cannot be rolled back in most DBMS systems (like MySQL). Be very careful with DROP and TRUNCATE!

---

## 📌 DDL Commands — Deep Dive

### 2.1 CREATE

**Purpose:** Creates new database objects — tables, databases, indexes, views.

**Syntax:**
```sql
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    ...
);
```

**Real Example — Creating a Student Table:**
```sql
CREATE TABLE Student (
    StudentID    INT          PRIMARY KEY,
    Name         VARCHAR(50)  NOT NULL,
    Age          INT          CHECK (Age >= 18 AND Age <= 60),
    Email        VARCHAR(100) UNIQUE,
    CourseID     INT          FOREIGN KEY REFERENCES Course(CourseID),
    EnrollDate   DATE         DEFAULT GETDATE()
);
```

**What happens internally when you run CREATE:**
```
User runs CREATE TABLE → DBMS parses the command → 
DBMS checks for naming conflicts → DBMS allocates storage → 
DBMS records schema in Data Dictionary → Table is created (empty)
```

---

### 2.2 ALTER

**Purpose:** Modifies the structure of an **existing** table — add/drop/modify columns, add/drop constraints.

**Types of ALTER operations:**

| Operation | Syntax | Example |
|-----------|--------|---------|
| Add column | `ALTER TABLE t ADD col datatype` | `ALTER TABLE Student ADD Phone VARCHAR(15);` |
| Drop column | `ALTER TABLE t DROP COLUMN col` | `ALTER TABLE Student DROP COLUMN Phone;` |
| Modify column | `ALTER TABLE t MODIFY col datatype` | `ALTER TABLE Student MODIFY Age SMALLINT;` |
| Add constraint | `ALTER TABLE t ADD CONSTRAINT c ...` | `ALTER TABLE Student ADD CONSTRAINT chk_age CHECK(Age>0);` |
| Drop constraint | `ALTER TABLE t DROP CONSTRAINT c` | `ALTER TABLE Student DROP CONSTRAINT chk_age;` |

**Real Scenario:**
```
A university database has a Student table.
The administration decides all students must now provide their Aadhaar number.
The DBA runs:

ALTER TABLE Student ADD AadhaarNo VARCHAR(12) NOT NULL;

This ADDS a new column to the schema without touching any existing rows.
```

---

### 2.3 DROP

**Purpose:** **Permanently deletes** a database object (table, database, view, index).

```sql
-- Drop a table
DROP TABLE Student;

-- Drop a database
DROP DATABASE UniversityDB;

-- Drop a view
DROP VIEW StudentView;
```

> ⚠️ **CRITICAL WARNING:** DROP removes **both the structure AND all data** permanently. There is NO undo. A DBA should always take a backup before running DROP.

**What gets deleted with DROP TABLE (everything is permanently gone):**
- All rows of data 🗑️
- Table structure/schema 🗑️
- All indexes on the table 🗑️
- All triggers on the table 🗑️
- All constraints 🗑️

---

### 2.4 TRUNCATE

**Purpose:** Removes **all rows** from a table but **preserves the table structure**.

```sql
TRUNCATE TABLE Student;
```

**After TRUNCATE:**
- Table still exists ✓
- All columns and constraints still exist ✓
- All data is gone (wiped clean) ✗
- Auto-increment counter is reset back to 1 ✓ *(counter restarts from beginning)*

---

### 2.5 RENAME

**Purpose:** Renames a database object.

```sql
-- MySQL syntax
RENAME TABLE Student TO Learner;

-- Oracle/SQL Server syntax
ALTER TABLE Student RENAME TO Learner;
```

---

## 🔑 Critical Comparison: DELETE vs TRUNCATE vs DROP

This is one of the **most asked exam questions**. Understand deeply:

| Feature | DELETE | TRUNCATE | DROP |
|---------|--------|----------|------|
| **Category** | DML | DDL | DDL |
| **What it removes** | Specific rows | All rows | Entire table |
| **Structure preserved?** | ✅ Yes | ✅ Yes | ❌ No |
| **Data preserved?** | Partially (uses WHERE) | ❌ No | ❌ No |
| **Can use WHERE?** | ✅ Yes | ❌ No | ❌ No |
| **Rollback possible?** | ✅ Yes (DML) | ❌ No (DDL, auto-commit) | ❌ No |
| **Triggers fired?** | ✅ Yes | ❌ No | ❌ No |
| **Speed** | Slower (logs each row) | Faster (deallocates pages) | Fastest |
| **Auto-increment reset?** | ❌ No | ✅ Yes | N/A (table gone) |

**Memory Trick:**
- `DELETE` = "Delete some things carefully" (surgical)
- `TRUNCATE` = "Empty the glass but keep the glass" (bulk wipe)
- `DROP` = "Smash the glass entirely" (nuclear)

---

# 3. DML — Data Manipulation Language

## 🔍 What is DML?

**DML (Data Manipulation Language)** is used to **manipulate the actual data** stored inside database tables. While DDL works on the structure/blueprint, DML works on the content — the rows and values.

## 📌 Types of DML

DML is categorized into two philosophically different approaches:

```
            DML
           /    \
    Procedural    Non-Procedural
         |              |
   "WHAT + HOW"      "WHAT only"
         |              |
  Relational        SQL SELECT
  Algebra           statements
```

### 3.1 Procedural DML

The user specifies **WHAT data is needed AND HOW to retrieve it** (the procedure/algorithm).

**Example:** Relational Algebra (used in theory)
```
To find students with age > 20:
σ(age > 20)(Student)      ← sigma = select condition
π(Name)(σ(age > 20)(Student))  ← pi = project (choose columns)
```

The user explicitly defines the steps to get the data.

### 3.2 Non-Procedural DML (Declarative)

The user specifies only **WHAT data is needed** — the DBMS figures out HOW to get it.

**Example:** SQL
```sql
SELECT Name FROM Student WHERE Age > 20;
```

You just declared what you want. The DBMS's **query optimizer** finds the best way to retrieve it.

> 📖 **Dr. Chopra's insight:** "Non-procedural DML was a revolutionary advancement. Before it, even analysts had to write step-by-step procedures. SQL's 'say what you want, not how to get it' philosophy made databases accessible to millions."

---

## 📌 DML Commands — Deep Dive

### 3.3 SELECT (Retrieve)

**The most powerful and complex DML command.**

```sql
-- Basic
SELECT * FROM Student;

-- Select specific columns
SELECT Name, Age FROM Student;

-- With condition
SELECT Name, Age FROM Student WHERE Age > 20;

-- With sorting
SELECT Name, Age FROM Student WHERE Age > 20 ORDER BY Age DESC;

-- With aggregation
SELECT CourseID, COUNT(*) AS TotalStudents 
FROM Student 
GROUP BY CourseID
HAVING COUNT(*) > 10;

-- With JOIN
SELECT s.Name, c.CourseName
FROM Student s
JOIN Course c ON s.CourseID = c.CourseID
WHERE s.Age > 18;
```

**SELECT Clause Execution Order (very important for exams!):**
```
1. FROM      → Which table(s)?
2. JOIN      → Combine tables?
3. WHERE     → Filter rows
4. GROUP BY  → Group rows
5. HAVING    → Filter groups
6. SELECT    → Choose columns
7. ORDER BY  → Sort results
8. LIMIT     → How many rows?
```

---

### 3.4 INSERT (Add Data)

```sql
-- Insert one row (all columns)
INSERT INTO Student VALUES (101, 'Raju', 20, 'raju@email.com', 1, '2026-01-01');

-- Insert one row (specific columns)
INSERT INTO Student (StudentID, Name, Age) VALUES (102, 'Priya', 21);

-- Insert multiple rows
INSERT INTO Student (StudentID, Name, Age) VALUES 
    (103, 'Rahul', 22),
    (104, 'Sneha', 19),
    (105, 'Karan', 23);

-- Insert from another table
INSERT INTO GraduatedStudents
SELECT * FROM Student WHERE Year = 4;
```

---

### 3.5 UPDATE (Modify Existing Data)

```sql
-- Update one column for all rows
UPDATE Student SET Age = Age + 1;

-- Update specific rows
UPDATE Student SET Age = 21 WHERE StudentID = 101;

-- Update multiple columns
UPDATE Student 
SET Age = 21, Email = 'new@email.com' 
WHERE StudentID = 101;
```

> ⚠️ **Common Mistake:** Forgetting the `WHERE` clause in UPDATE updates **ALL rows**! Always double-check.

---

### 3.6 DELETE (Remove Data)

```sql
-- Delete specific rows
DELETE FROM Student WHERE Age < 18;

-- Delete all rows (but keep structure)
DELETE FROM Student;

-- Delete with subquery
DELETE FROM Student 
WHERE StudentID IN (SELECT StudentID FROM Expelled);
```

---

# 4. DCL — Data Control Language

## 🔍 What is DCL?

**DCL (Data Control Language)** manages **who can do what** in the database. It controls access rights, permissions, and privileges. Security is a critical responsibility of the DBA, and DCL is the tool for it.

## 📌 DCL Commands

### 4.1 GRANT

**Purpose:** Give specific privileges to a user.

```sql
-- Syntax
GRANT privilege_type ON object TO user;

-- Examples:

-- Give SELECT permission on Student table to user 'teacher'
GRANT SELECT ON Student TO teacher;

-- Give all permissions on Student
GRANT ALL PRIVILEGES ON Student TO admin_user;

-- Give multiple privileges
GRANT SELECT, INSERT, UPDATE ON Student TO data_entry_user;

-- Give privilege to all users
GRANT SELECT ON Student TO PUBLIC;

-- Give with option to further grant
GRANT SELECT ON Student TO teacher WITH GRANT OPTION;
```

### 4.2 REVOKE

**Purpose:** Remove previously granted privileges.

```sql
-- Revoke one privilege
REVOKE SELECT ON Student FROM teacher;

-- Revoke all privileges
REVOKE ALL PRIVILEGES ON Student FROM data_entry_user;

-- Revoke grant option (but keep the permission itself)
REVOKE GRANT OPTION FOR SELECT ON Student FROM teacher;
```

### Types of Privileges:

| Privilege | Meaning |
|-----------|---------|
| `SELECT` | Can read/query data |
| `INSERT` | Can add new rows |
| `UPDATE` | Can modify existing rows |
| `DELETE` | Can remove rows |
| `ALTER` | Can change table structure |
| `DROP` | Can delete table |
| `ALL PRIVILEGES` | Has every permission |

---

# 5. TCL — Transaction Control Language

## 🔍 What is a Transaction?

Before understanding TCL, understand **transactions**.

A **transaction** is a **logical unit of work** — a sequence of one or more SQL operations that must all succeed or all fail together.

**Classic Example — Bank Transfer:**
```
Transfer ₹5000 from Raju's account to Priya's account:

  Step 1: UPDATE Account SET Balance = Balance - 5000 WHERE ID = 'Raju';
  Step 2: UPDATE Account SET Balance = Balance + 5000 WHERE ID = 'Priya';
```

What if the system crashes after Step 1 but before Step 2? Raju loses ₹5000 but Priya gets nothing! This is a **data inconsistency disaster**.

**Solution:** Wrap both steps in a transaction. Either BOTH complete, or NEITHER does.

---

## 📌 ACID Properties of Transactions

| Property | Meaning | Example |
|----------|---------|---------|
| **A — Atomicity** | All or nothing | Either full transfer happens or none |
| **C — Consistency** | DB moves from one valid state to another | Total bank balance stays the same |
| **I — Isolation** | Concurrent transactions don't interfere | Two people withdrawing simultaneously don't corrupt each other |
| **D — Durability** | Committed changes are permanent | Even if power cuts, committed data is safe |

---

## 📌 TCL Commands

### 5.1 COMMIT

**Purpose:** Permanently saves all changes made during the current transaction.

```sql
BEGIN TRANSACTION;

UPDATE Account SET Balance = Balance - 5000 WHERE ID = 'Raju';
UPDATE Account SET Balance = Balance + 5000 WHERE ID = 'Priya';

COMMIT;   -- ✅ Both changes are now permanent
```

### 5.2 ROLLBACK

**Purpose:** Undoes all changes made since the last COMMIT or SAVEPOINT. Used when something goes wrong.

```sql
BEGIN TRANSACTION;

UPDATE Student SET Age = -5 WHERE StudentID = 101;  -- Oops! Wrong value

ROLLBACK;  -- Undo! Student.Age is back to original value
```

### 5.3 SAVEPOINT

**Purpose:** Creates a checkpoint within a transaction. You can roll back to this point without undoing the entire transaction.

```sql
BEGIN TRANSACTION;

INSERT INTO Student VALUES (201, 'Test1', 20, ...);
SAVEPOINT sp1;   -- Checkpoint after first insert

INSERT INTO Student VALUES (202, 'Test2', 21, ...);
SAVEPOINT sp2;   -- Checkpoint after second insert

INSERT INTO Student VALUES (203, 'BadData', -5, ...);  -- Bad!

ROLLBACK TO sp2;  -- Undo only last insert, keep first two

COMMIT;  -- Commit the first two inserts
```

**Visual Flow:**
```
BEGIN ──→ op1 ──→ SAVEPOINT A ──→ op2 ──→ SAVEPOINT B ──→ op3 ──→ problem!
                     ↑                        ↑
                     │                        │
             ROLLBACK TO A            ROLLBACK TO B
          (undoes op2, op3)          (undoes only op3)
```

---

# 6. DBA — Database Administrator

## 🔍 Who is a DBA?

The **DBA (Database Administrator)** is the **most important person** in any organization that uses a database. They are responsible for the **entire lifecycle** of the database — from design to maintenance to security to performance.

> 📖 **Dr. Chopra says:** "The DBA is like the Chief Architect + Security Guard + Maintenance Engineer of a building. They don't just build it — they protect it, maintain it, and ensure everyone can use it safely."

---

## 📌 Roles and Responsibilities of a DBA — Detailed

### 6.1 Schema Definition

The DBA creates the **original database schema** — defining tables, relationships, constraints, data types.

```
DBA Tasks:
- Analyze business requirements
- Design ER diagram
- Normalize the schema (1NF, 2NF, 3NF)
- Write DDL scripts to create tables
- Define all constraints (PK, FK, CHECK, UNIQUE, NOT NULL)
```

**Why is this important?** A poorly designed schema causes problems forever — redundancy, inconsistency, poor performance. Good schema design is foundational.

---

### 6.2 Storage Structure and Access Method Definition

The DBA decides **how data is physically stored** on disk:
- Which file organization to use (heap, sequential, hash, B-tree)
- Where to place data files and log files
- How much disk space to allocate
- When to add more storage

```
Physical Storage Decisions:
├── File placement (which disk, which partition)
├── Block size and buffer pool configuration
├── Index placement (clustered vs non-clustered)
└── Tablespace management
```

---

### 6.3 Access Authorization (Security Management)

One of the **most critical** DBA responsibilities. The DBA decides:
- **Who** can access the database
- **What** they can do (SELECT, INSERT, UPDATE, DELETE)
- **Which tables** they can access
- **When** they can access (time-based restrictions)

```sql
-- DBA creates user accounts
CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'pass123';
CREATE USER 'analyst'@'localhost' IDENTIFIED BY 'securepass';

-- DBA grants appropriate permissions
GRANT SELECT ON Hospital.Patient TO 'receptionist'@'localhost';
GRANT SELECT, INSERT, UPDATE ON Hospital.Patient TO 'analyst'@'localhost';

-- DBA restricts sensitive data
-- (The doctor's salary table is never accessible to receptionists)
```

---

### 6.4 Routine Maintenance

#### a) Backup and Recovery

```
Backup Types:
├── Full Backup       → Complete copy of entire database (weekly)
├── Incremental Backup → Only changes since last backup (daily)
└── Differential Backup → Changes since last full backup

Recovery Scenarios:
├── Hardware failure → Restore from backup
├── Human error (accidental DELETE) → Point-in-time recovery
├── Ransomware attack → Restore from offline backup
└── Corruption → Use transaction logs to replay
```

#### b) Performance Tuning

The DBA constantly monitors and optimizes:
```
Performance Issues and Solutions:
├── Slow queries          → Add indexes, rewrite queries
├── High memory usage     → Tune buffer pool size
├── Table lock contention → Optimize transaction logic
├── I/O bottleneck        → Use SSDs, distribute load
└── Index fragmentation   → REBUILD or REORGANIZE indexes
```

```sql
-- DBA creates an index to speed up Student name searches
CREATE INDEX idx_student_name ON Student(Name);

-- DBA checks query execution plan
EXPLAIN SELECT * FROM Student WHERE Name = 'Raju';

-- DBA rebuilds fragmented index
ALTER INDEX idx_student_name ON Student REBUILD;
```

#### c) Database Monitoring

```
Things a DBA monitors:
├── Active connections (are too many users connected?)
├── Query execution times (which queries are slow?)
├── Lock waits (are transactions blocking each other?)
├── Disk space (is the DB running out of space?)
├── Error logs (any crashes or warnings?)
└── Replication status (in distributed systems)
```

---

### 6.5 Integrity Constraints Definition

The DBA ensures data **validity and consistency** through constraints:

```sql
-- Primary Key: Uniquely identifies each row
PRIMARY KEY (StudentID)

-- Foreign Key: Maintains referential integrity
FOREIGN KEY (CourseID) REFERENCES Course(CourseID)

-- Check Constraint: Business rule enforcement
CHECK (Age >= 18 AND Age <= 60)

-- Not Null: Mandatory fields
Name VARCHAR(50) NOT NULL

-- Unique: No duplicates allowed
Email VARCHAR(100) UNIQUE

-- Default: Auto-fill if not provided
Status VARCHAR(10) DEFAULT 'Active'
```

When these constraints are violated, the DBMS **automatically rejects** the operation — protecting data integrity without writing any application code.

---

### 6.6 Complete DBA Responsibility Tree

```
DBA
├── 1. Design & Architecture
│   ├── Schema Definition (DDL)
│   ├── Normalization
│   └── ER Modeling
│
├── 2. Security Management
│   ├── User Account Management
│   ├── Access Control (GRANT/REVOKE)
│   └── Audit Logging
│
├── 3. Physical Storage Management
│   ├── Storage Structure Definition
│   ├── File Organization
│   └── Capacity Planning
│
├── 4. Routine Maintenance
│   ├── Backup & Recovery
│   ├── Performance Tuning
│   └── Database Monitoring
│
├── 5. Data Integrity
│   ├── Constraint Definition
│   └── Data Validation Rules
│
└── 6. Advanced Operations
    ├── Replication Setup
    ├── Clustering
    └── Database Migration
```

---

# 7. Types of Database Users

## 🔍 Overview

Not everyone interacts with a database the same way. Dr. Chopra classifies database users based on their **technical knowledge**, **mode of interaction**, and **purpose**.

---

## 📌 User Types — Detailed Description

### 7.1 Naive Users (End Users / Unsophisticated Users)

**Who are they?**
Ordinary people who use the database through a **pre-built application** without knowing anything about databases or SQL.

**How they interact:**
- Through Graphical User Interfaces (GUIs)
- Through mobile apps and web applications
- By filling forms, clicking buttons, selecting from menus

**What they know:**
- Nothing about SQL, tables, or schema
- They just know how to use the app

**Examples:**
| Scenario | Naive User | What they do |
|----------|-----------|--------------|
| Banking | ATM user | Insert card, select amount, get cash |
| E-commerce | Online shopper | Search product, add to cart, checkout |
| Hospital | Receptionist | Click "Register Patient", fill the form |
| University | Student | Check attendance on student portal |
| Railway | Traveler | Book ticket on IRCTC |

**Behind the scenes:**
```
Naive User clicks "Book Ticket"
        ↓
Application runs SQL:
INSERT INTO Booking VALUES (bookingID, passengerID, trainNo, date, ...);
UPDATE Seat SET Status='Booked' WHERE SeatNo=... AND TrainNo=...;
        ↓
Confirmation shown to user
```

---

### 7.2 Application Programmers / Parametric Users

**Who are they?**
Software developers and programmers who write the **applications** that naive users interact with. They embed SQL queries inside their programs.

**How they interact:**
- Write SQL embedded in Java, Python, PHP, Node.js, etc.
- Use APIs, ORMs (like Hibernate, SQLAlchemy), JDBC/ODBC
- Build the forms, buttons, and interfaces for naive users

**What they know:**
- Strong knowledge of SQL and programming languages
- Understand database schema
- Know how to handle query results in code

**Example — Python Code:**
```python
import mysql.connector

def register_student(name, age, email):
    conn = mysql.connector.connect(host='localhost', user='root', password='pass', database='UniversityDB')
    cursor = conn.cursor()
    
    query = "INSERT INTO Student (Name, Age, Email) VALUES (%s, %s, %s)"
    values = (name, age, email)
    
    cursor.execute(query, values)
    conn.commit()
    
    print(f"Student {name} registered with ID: {cursor.lastrowid}")
    cursor.close()
    conn.close()
```

The naive user sees a simple "Register" form — the programmer wrote the SQL behind the scenes.

---

### 7.3 Sophisticated Users (Power Users / Analysts)

**Who are they?**
Scientists, engineers, business analysts, and data analysts who **directly write SQL queries** to extract, analyze, and interpret data.

**How they interact:**
- Write complex SQL queries directly
- Use tools like MySQL Workbench, pgAdmin, SQL Server Management Studio
- Use Business Intelligence tools (Power BI, Tableau, Looker) that generate SQL
- Write stored procedures, functions, views

**What they know:**
- Deep SQL knowledge (JOINs, subqueries, window functions, CTEs)
- Understanding of schema and data relationships
- Statistical and analytical thinking

**Examples:**
```sql
-- Business Analyst: "Which courses have more than 50 students enrolled this semester?"
SELECT c.CourseName, COUNT(e.StudentID) AS Enrolled
FROM Course c
JOIN Enrollment e ON c.CourseID = e.CourseID
WHERE e.Semester = 'Sem4-2026'
GROUP BY c.CourseName
HAVING COUNT(e.StudentID) > 50
ORDER BY Enrolled DESC;

-- Data Scientist: "What is the average age of students per course?"
SELECT c.CourseName, AVG(s.Age) as AvgAge, MIN(s.Age) as MinAge, MAX(s.Age) as MaxAge
FROM Student s
JOIN Enrollment e ON s.StudentID = e.StudentID
JOIN Course c ON e.CourseID = c.CourseID
GROUP BY c.CourseName;
```

---

### 7.4 Specialized Users

**Who are they?**
Highly technical users who build **non-conventional, specialized database applications** — particularly expert systems, AI-based applications, multi-media databases, and knowledge bases.

**How they interact:**
- Build custom database engines
- Work with graph databases, spatial databases, time-series databases
- Develop expert systems with inference engines
- Build GIS (Geographic Information Systems) applications

**Examples:**
- A developer building a **medical diagnosis expert system** where the database stores disease-symptom rules
- A researcher building a **spatial database** for mapping earthquake zones
- An engineer building a **time-series database** for IoT sensor data
- A data scientist building a **graph database** for social network analysis

---

### 7.5 DBA (Database Administrator)

Already covered in Section 6. The DBA is the most technically powerful user with **full control** over the entire DBMS.

---

## 📌 Summary Comparison Table

| User Type | Technical Level | Access Method | Example |
|-----------|----------------|---------------|---------|
| **Naive User** | Very Low | Pre-built GUI apps | ATM user, IRCTC ticket booker |
| **Application Programmer** | High | Embedded SQL in code | Java developer, web developer |
| **Sophisticated User** | Very High | Direct SQL queries | Data analyst, scientist |
| **Specialized User** | Expert | Custom DB systems | Expert system builder, GIS developer |
| **DBA** | Highest | Full system access | Database administrator |

---

## 📌 Real World Example — Hospital Database System

Let's map all users to a hospital database:

```
Hospital Database System
        │
        ├── Naive User → Receptionist
        │   "Can you tell me if Dr. Mehta has slots available tomorrow?"
        │   → Clicks on appointment calendar app
        │
        ├── Naive User → Patient
        │   "I want to book an appointment"
        │   → Uses hospital's web portal form
        │
        ├── Application Programmer → Web Developer (Rahul)
        │   Wrote the hospital portal in PHP + MySQL
        │   INSERT INTO Appointments (PatientID, DoctorID, Date) VALUES (...)
        │
        ├── Sophisticated User → Hospital Administrator (Dr. Sharma)
        │   "Which wards have patients with COVID-19 this month?"
        │   SELECT Ward, COUNT(*) FROM Patient WHERE Diagnosis='COVID-19'...
        │
        ├── Specialized User → Medical Research Team
        │   Building an AI diagnostic system that queries symptom-disease database
        │
        └── DBA → Kiran (Database Administrator)
            Created the schema, manages backups at 2AM, monitors disk space,
            grants doctors access to patient records, restricts billing data
```

---

# 8. Data Dictionary (System Catalog)

## 🔍 What is a Data Dictionary?

A **Data Dictionary** (also called **System Catalog** or **Metadata Repository**) is a special database maintained **by the DBMS itself** that stores **metadata** — information about the database structure, not the actual data.

> **Simple Analogy:** If the database is a library, the data dictionary is the **card catalog** — it tells you what books exist, where they are, how they're organized, and who can access them.

```
Database = Library
Data Dictionary = Card Catalog
    ↓
Card Catalog stores:
- Title of each book (table name)
- Location (storage details)
- Subject (column names)
- Access rules (who can borrow)
```

---

## 📌 What Does the Data Dictionary Store?

### Category 1: Schema Information
```
Tables:
- Table names
- Column names and data types
- Column sizes and precisions
- NULL/NOT NULL constraints

Example entry:
Table: Student
Columns: StudentID (INT, PK), Name (VARCHAR 50, NOT NULL), 
         Age (INT), Email (VARCHAR 100, UNIQUE)
```

### Category 2: Constraint Information
```
Constraints:
- Primary keys and their columns
- Foreign key relationships
- Check constraint expressions
- Default values
- Unique constraints
```

### Category 3: Access Control Information
```
Security:
- User accounts
- Roles and role assignments
- Privilege assignments (who can SELECT/INSERT/etc on what)
- Password hashes (in some systems)
```

### Category 4: Physical Storage Information
```
Storage:
- Table space locations
- Index structure and type
- Partition information (if partitioned)
- Storage engine used (InnoDB, MyISAM, etc.)
```

### Category 5: Statistical Information
```
Statistics (used by query optimizer):
- Number of rows in each table
- Distribution of data (how many distinct values)
- Index statistics
- Table size on disk
```

---

## 📌 How DBMS Uses the Data Dictionary

When you run any SQL command, the DBMS **first consults the data dictionary**:

```
User runs: SELECT Name FROM Student WHERE Age > 20;

DBMS Step 1: Check data dictionary → Does table "Student" exist?
DBMS Step 2: Check data dictionary → Is column "Name" in Student?
DBMS Step 3: Check data dictionary → Does this user have SELECT privilege?
DBMS Step 4: Read statistics → How many rows? Best execution plan?
DBMS Step 5: Execute the query on actual data
DBMS Step 6: Return results
```

If Step 1, 2, or 3 fails → **Error thrown, query rejected**.

---

## 📌 Querying the Data Dictionary (System Tables)

In MySQL, you can query the data dictionary like a regular database:

```sql
-- See all tables in a database
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES 
WHERE TABLE_SCHEMA = 'UniversityDB';

-- See all columns of a table
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE 
FROM INFORMATION_SCHEMA.COLUMNS 
WHERE TABLE_NAME = 'Student';

-- See all constraints
SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_NAME = 'Student';

-- See user privileges
SELECT GRANTEE, PRIVILEGE_TYPE, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES;
```

---

# 9. Schema Level Mappings

## 🔍 Recall: The 3-Level Architecture (from Day 1)

```
        ┌──────────────────────────────────────┐
Level 1 │  EXTERNAL LEVEL (View Level)         │  ← Different users see different views
        │  View A | View B | View C            │
        └──────────────────┬───────────────────┘
                           │  External/Conceptual Mapping
        ┌──────────────────┴───────────────────┐
Level 2 │  CONCEPTUAL LEVEL (Logical Level)    │  ← Full logical schema (all tables)
        │  Full database schema                │
        └──────────────────┬───────────────────┘
                           │  Conceptual/Internal Mapping
        ┌──────────────────┴───────────────────┐
Level 3 │  INTERNAL LEVEL (Physical Level)     │  ← How data is physically stored
        │  Files, blocks, indexes on disk      │
        └──────────────────────────────────────┘
```

---

## 📌 Mapping 1: External/Conceptual Mapping

**What it does:** Translates between a user's **external view** (what they see) and the **full conceptual schema** (all the tables).

**Why it's needed:** Different users need different views of the data.

**Example:**
```
Conceptual Schema has these tables:
- Student(StudentID, Name, Age, Email, CourseID, CGPA, Address, Aadhaar)
- Course(CourseID, CourseName, Credits)
- Fees(StudentID, Amount, DueDate, PaidDate)

External View for Teacher:
- Teacher_View = Student(StudentID, Name, Age, CGPA)  ← Only academic info

External View for Accounts Department:
- Accounts_View = Student(StudentID, Name) + Fees(Amount, DueDate)  ← Only fee info

External View for Admin:
- Admin_View = Student(Name, Email, Address)  ← Only contact info
```

The **mapping** tells the DBMS how to translate queries on the view to queries on the real tables:
```
Teacher queries: SELECT * FROM Teacher_View WHERE CGPA > 8.0
DBMS translates: SELECT StudentID, Name, Age, CGPA FROM Student WHERE CGPA > 8.0
```

---

## 📌 Mapping 2: Conceptual/Internal Mapping

**What it does:** Translates between the **conceptual schema** (logical tables) and the **internal schema** (physical storage).

**Why it's needed:** The way we think about data (tables, rows, columns) is very different from how it's actually stored on disk (files, pages, bytes).

**Example:**
```
Conceptual level (what we see):
Table: Student
┌────────────┬──────────┬─────┐
│ StudentID  │ Name     │ Age │
├────────────┼──────────┼─────┤
│ 101        │ Raju     │ 20  │
│ 102        │ Priya    │ 21  │
└────────────┴──────────┴─────┘

Internal level (actual storage):
File: /var/lib/mysql/UniversityDB/Student.ibd
Page 1, Offset 0:  00000065 52616A75 000014   (101, Raju, 20 in binary)
Page 1, Offset 20: 00000066 5072697961 000015  (102, Priya, 21 in binary)
Index file: Student_PK.index → B-tree on StudentID
```

The **mapping** tells the DBMS how to convert logical operations to physical read/write operations.

---

## 📌 Data Independence (Key Insight!)

The whole **point** of these mappings is to achieve **data independence** — the ability to change one level without affecting the others.

### Logical Data Independence

> **Definition:** The ability to change the **conceptual schema** without changing external schemas (user views or application programs).

**Scenario:**
```
DBA adds a new table PaymentDetails to the database (conceptual change).
→ Teacher's view (external schema) is UNCHANGED.
→ Teacher's application doesn't break.
→ This is Logical Data Independence.
```

**Another example:**
```
DBA adds a column 'Scholarship' to the Student table.
→ Applications that don't use Scholarship are not affected.
→ The External/Conceptual mapping is updated.
→ This is Logical Data Independence.
```

### Physical Data Independence

> **Definition:** The ability to change the **internal schema** (physical storage) without changing the conceptual schema.

**Scenario:**
```
DBA migrates database from HDD to SSD.
DBA changes index from B-tree to Hash index.
DBA moves data files to a different disk partition.
→ Conceptual schema (tables, columns) is UNCHANGED.
→ All applications work exactly the same.
→ This is Physical Data Independence.
```

**Summary:**
| Type | Change at | Impact on |
|------|-----------|-----------|
| **Logical Data Independence** | Conceptual level | External level is isolated |
| **Physical Data Independence** | Internal level | Conceptual level is isolated |

Physical data independence is **easier to achieve**. Logical data independence is **harder** because changing the logical schema (like splitting a table) may fundamentally change what queries return.

---

# 10. Full Answers to All Practice Questions

## ✅ Easy Questions

---

### Q1. What is the difference between DDL and DML? Give 2 examples of each.

**Answer:**

| Aspect | DDL (Data Definition Language) | DML (Data Manipulation Language) |
|--------|-------------------------------|----------------------------------|
| **Purpose** | Defines and manages the **structure/schema** of the database | Manages and manipulates the **actual data** in tables |
| **Works on** | Schema (tables, columns, constraints) | Data (rows and values) |
| **Rollback** | Usually NOT possible (auto-committed) | Possible (part of transactions) |
| **Stored where?** | Results go in Data Dictionary | Results go in actual tables |
| **Triggers fired?** | Generally NO | YES |

**DDL Examples:**
```sql
-- Example 1: Creating a table (defines structure)
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Age INT
);

-- Example 2: Adding a new column to existing table
ALTER TABLE Student ADD COLUMN Email VARCHAR(100) UNIQUE;
```

**DML Examples:**
```sql
-- Example 1: Inserting actual data into the table
INSERT INTO Student VALUES (101, 'Raju', 20);

-- Example 2: Updating existing data
UPDATE Student SET Age = 21 WHERE StudentID = 101;
```

---

### Q2. What is the role of a DBA? List any 5 responsibilities.

**Answer:**

The **DBA (Database Administrator)** is the person responsible for the complete management, security, and performance of the database system.

**5 Key Responsibilities:**

1. **Schema Definition**
   - Creates the original database schema using DDL
   - Defines tables, columns, data types, Primary Keys, Foreign Keys, and checks constraints
   - Ensures the schema is normalized and follows best practices

2. **Access Authorization**
   - Creates user accounts and assigns roles
   - Uses GRANT and REVOKE to control what each user can do
   - Ensures sensitive data is protected from unauthorized access

3. **Backup and Recovery**
   - Schedules regular full and incremental backups
   - Maintains disaster recovery plans
   - Restores data in case of hardware failure, human error, or ransomware attack

4. **Performance Tuning**
   - Identifies and resolves slow queries using EXPLAIN plans
   - Creates and maintains indexes for fast data retrieval
   - Tunes memory, buffer pools, caching settings

5. **Integrity Constraints Definition**
   - Defines all business rules as database constraints
   - Ensures data validity (e.g., age must be positive, employee salary must be > 0)
   - Maintains referential integrity using Foreign Keys

---

### Q3. What is a Data Dictionary? What does it store?

**Answer:**

The **Data Dictionary** (also called System Catalog) is a special repository maintained by the DBMS that stores **metadata** — information about the database structure, not the actual users' data.

**Analogy:** Just as a library card catalog tells you about books (title, author, location, availability) without containing the book content itself, the Data Dictionary tells you about database objects without containing the actual data.

**What it stores:**

1. **Schema Information:** Names of all tables, column names, data types, column sizes, NULL/NOT NULL constraints
2. **Constraint Information:** Primary keys, foreign keys, check constraints, unique constraints, default values
3. **User and Security Information:** User accounts, privileges (who can access what), roles
4. **Physical Storage Information:** File locations, index structures, tablespaces, storage engine
5. **Statistical Information:** Row counts, data distribution (used by query optimizer to choose best execution plan)

**How it's used:** Every SQL query the DBMS processes first consults the data dictionary to validate table names, column names, user permissions, and then uses statistics to plan optimal query execution.

---

### Q4. List 4 types of database users with examples.

**Answer:**

| # | User Type | Description | Real-World Example |
|---|-----------|-------------|-------------------|
| 1 | **Naive User** | Ordinary person using pre-built application, no SQL knowledge, interacts through GUI | ATM user withdrawing cash; IRCTC user booking train ticket; Hospital receptionist registering a patient |
| 2 | **Application Programmer** | Software developer who writes programs embedding SQL queries; builds the interfaces naive users use | Java developer at Zomato who wrote the order placement system; PHP developer who built a college portal |
| 3 | **Sophisticated User** | Technical users (analysts, scientists) who write complex SQL queries directly to analyze data | Business analyst at a bank running: `SELECT branch, SUM(amount) FROM transactions GROUP BY branch` |
| 4 | **DBA** | Database Administrator — most powerful user with full system access; responsible for schema, security, backups, performance | The IT person at your college who creates the student database, manages user accounts, takes nightly backups |

---

## ✅ Medium Questions

---

### Q5. A bank has 500 tellers, 10 SQL analysts, and 3 DBAs. Classify each.

**Answer:**

**500 Bank Tellers → Naive Users**

*Justification:*
- Bank tellers do not write SQL
- They use a **pre-built banking software** (like Finacle or BankFlex)
- They click buttons like "Open Account", "Deposit", "Withdraw"
- The underlying SQL is hidden inside the application
- They do not need to know that `INSERT INTO Transaction ...` runs when they process a deposit
- They fit perfectly in the naive user category — "uses database indirectly through applications"

**10 SQL Analysts → Sophisticated Users**

*Justification:*
- These analysts directly write SQL queries
- They analyze data: "Which branch has the highest bad loan rate this quarter?"
- They write complex JOINs, aggregations, subqueries
- They use tools like Power BI, SQL Server Management Studio, or Python with pandas
- They have deep knowledge of the schema and can query any table they need
- They do NOT build applications — they directly query and analyze

**3 DBAs → Database Administrators**

*Justification:*
- These are the database administrators
- They created the bank's schema (Accounts, Customers, Transactions, Loans tables)
- They manage security: only loan officers can access loan tables
- They run backups every night (banking data CANNOT be lost)
- They tune performance: thousands of teller transactions must process in milliseconds
- They have the highest level of access and responsibility

---

### Q6. `DROP TABLE Student;` — Is this DDL or DML? What happens to the data?

**Answer:**

**Classification: DDL (Data Definition Language)**

*Reason:* `DROP` is a DDL command because it modifies the **structure/schema** of the database, not just the data. It removes the entire table definition from the Data Dictionary.

**What happens when `DROP TABLE Student;` executes:**

1. **DBMS checks Data Dictionary** → Verifies table "Student" exists
2. **DBMS checks permissions** → Verifies user has DROP privilege on Student
3. **DBMS checks dependencies** → Are there other tables with FOREIGN KEY referencing Student? If yes, error thrown (unless CASCADE is specified)
4. **All rows of data are permanently deleted** → Every student record is gone
5. **Table structure is deleted** → Column definitions, data types, all removed
6. **All indexes are dropped** → All B-tree/hash indexes on Student are removed
7. **All constraints are removed** → Primary keys, unique keys, check constraints gone
8. **Data Dictionary updated** → Student table entry removed from system catalog
9. **Disk space deallocated** → Storage blocks used by Student are returned to free pool

**Result:** The Student table no longer exists in any form. There is no way to undo this (no ROLLBACK possible since DDL is auto-committed).

**Exam Tip:** This is why DBAs always say: "Never run DROP in production without a backup!"

---

### Q7. What is the difference between DELETE, TRUNCATE, and DROP?

**Answer:**

| Feature | DELETE | TRUNCATE | DROP |
|---------|--------|----------|------|
| **Category** | DML | DDL | DDL |
| **Removes** | Specific or all rows (data only) | All rows (data only) | Entire table (data + structure) |
| **Table structure after** | ✅ Still exists | ✅ Still exists | ❌ Table is gone |
| **WHERE clause** | ✅ Can filter specific rows | ❌ Cannot — removes all | ❌ N/A |
| **ROLLBACK** | ✅ Yes (DML transaction) | ❌ No (auto-commit DDL) | ❌ No (auto-commit DDL) |
| **Triggers** | ✅ Row-level triggers fire | ❌ Triggers do NOT fire | ❌ Triggers do NOT fire |
| **Logging** | Each row deletion logged (slow) | Minimal logging (fast) | Minimal (fastest) |
| **Auto-increment reset** | ❌ No — counter continues | ✅ Yes — resets to 1 | N/A |
| **Speed** | Slowest | Very Fast | Fastest |

**Real-world scenarios:**

```sql
-- DELETE: Remove only failed students
DELETE FROM Student WHERE CGPA < 4.0;
-- ✅ Can be rolled back if mistake, triggers fire (for audit logging)

-- TRUNCATE: Clear all test data before production deployment
TRUNCATE TABLE Student;
-- ✅ Quick, auto-increment resets, but NO rollback!

-- DROP: Database restructuring, removing obsolete table
DROP TABLE OldStudentArchive2010;
-- ✅ Removes everything, no turning back
```

---

## ✅ Hard (Exam Level) Questions

---

### Q8. DBA adds email column to student table without affecting apps — which data independence?

**Full Answer:**

**The type of data independence involved is: LOGICAL DATA INDEPENDENCE**

**Step-by-Step Explanation:**

**Step 1: Current State of the Database**
```
Conceptual Schema:
  Student(StudentID, Name, Age, CourseID)

External View (what student portal app sees):
  Portal_View = Student(StudentID, Name, Age)

External/Conceptual Mapping says:
  Portal_View.StudentID ← Student.StudentID
  Portal_View.Name      ← Student.Name
  Portal_View.Age       ← Student.Age
```

**Step 2: DBA Makes the Structural Change**
```sql
ALTER TABLE Student ADD Email VARCHAR(100) UNIQUE;
```

**Step 3: Conceptual Schema Changes**
```
New Conceptual Schema:
  Student(StudentID, Name, Age, Email, CourseID)  ← Email added
```

**Step 4: DBA Updates the Mapping (Not the External View)**
```
Updated External/Conceptual Mapping:
  Portal_View.StudentID ← Student.StudentID
  Portal_View.Name      ← Student.Name
  Portal_View.Age       ← Student.Age
  (Email is in conceptual schema but NOT exposed in this view)
```

**Step 5: Application is Unaffected**
```
The student portal application still queries:
  SELECT StudentID, Name, Age FROM Portal_View WHERE ...

This works exactly as before. The Email column exists in the database
but is invisible to the portal because the External/Conceptual mapping
simply doesn't include it in Portal_View.
```

**Why is this Logical Data Independence?**
- The **conceptual schema changed** (new column added)
- The **external schema (user view) did NOT change**
- The application programs did NOT need modification
- The **External/Conceptual mapping** was updated to bridge the gap
- This is the definition of Logical Data Independence

**Important Note:** This is also why applications should query through **views** rather than directly querying tables. Views act as a stable interface even when the underlying table structure changes.

---

### Q9. Naive user denied from running raw SQL — What DBMS feature prevents this? Which language sets it up?

**Full Answer:**

**DBMS Feature that prevents this: ACCESS CONTROL / AUTHORIZATION MECHANISM**

More specifically, the feature is the **DBMS's Privilege Management System**, which checks user privileges stored in the **Data Dictionary (System Catalog)** before executing any operation.

**Which language sets it up: DCL (Data Control Language)** — specifically the `GRANT` and `REVOKE` commands.

**How it works — Step by Step:**

**Step 1: DBA Sets Up Access Control (DCL)**
```sql
-- DBA creates account for the naive user (receptionist)
CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'password123';

-- DBA grants ONLY access to a specific stored procedure (the pre-built form)
GRANT EXECUTE ON PROCEDURE RegisterPatient TO 'receptionist'@'localhost';

-- DBA does NOT grant direct table access
-- No: GRANT SELECT ON Patient TO 'receptionist'@'localhost';
-- The privilege to run raw SQL on tables is simply NEVER granted
```

**Step 2: Naive User Tries to Run Raw SQL**
```sql
-- Naive user (receptionist) attempts:
SELECT * FROM Patient;

-- DBMS Process:
-- 1. DBMS receives the query from receptionist's session
-- 2. DBMS checks Data Dictionary: 
--    "Does receptionist have SELECT privilege on Patient table?"
-- 3. Data Dictionary: "NO — only EXECUTE on RegisterPatient stored procedure"
-- 4. DBMS throws ERROR:
ERROR 1142 (42000): SELECT command denied to user 'receptionist'@'localhost' 
for table 'Patient'
```

**Step 3: Why this is the right design approach**

```
Design Principle: Principle of Least Privilege
→ Every user should have ONLY the minimum permissions needed for their job
→ Receptionist needs to "register patients" → Only give EXECUTE on RegisterPatient
→ Receptionist does NOT need raw SELECT on Patient table → Don't give it
→ This prevents: Unauthorized data viewing, accidental deletion, security breaches
```

**Additional DBMS Features that can enforce this:**

1. **Views (instead of tables):** Give receptionist access to a VIEW that only shows non-sensitive columns
2. **Stored Procedures:** Give execute-only access to procedures; the procedure handles all SQL
3. **Row-Level Security:** Restrict which rows a user can see (e.g., a doctor can only see their own patients)
4. **Connection Controls:** Restrict from which IP addresses the user can connect
5. **Audit Logs:** Record every attempt (even failed ones) for security monitoring

**Complete DCL Setup:**
```sql
-- Complete access control setup by DBA:
CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'securepass';

-- Create a view that shows only safe columns
CREATE VIEW Patient_Receptionist_View AS
SELECT PatientID, Name, AppointmentDate, DoctorID 
FROM Patient;  -- Excludes Diagnosis, MedicalHistory, etc.

-- Grant view access (not table access)
GRANT SELECT ON Patient_Receptionist_View TO 'receptionist'@'localhost';
GRANT EXECUTE ON PROCEDURE RegisterPatient TO 'receptionist'@'localhost';

-- Revoke any accidental table-level grants
REVOKE ALL PRIVILEGES ON Patient FROM 'receptionist'@'localhost';
```

---

# 📌 QUICK REVISION CHEAT SHEET

```
╔══════════════════════════════════════════════════════════════╗
║                    DAY 2 CHEAT SHEET                        ║
╠══════════════════════════════════════════════════════════════╣
║  DDL: CREATE, ALTER, DROP, TRUNCATE, RENAME                  ║
║  DML: SELECT, INSERT, UPDATE, DELETE                         ║
║  DCL: GRANT, REVOKE                                          ║
║  TCL: COMMIT, ROLLBACK, SAVEPOINT                            ║
╠══════════════════════════════════════════════════════════════╣
║  DELETE vs TRUNCATE vs DROP:                                 ║
║  DELETE  = DML, WHERE ✅, ROLLBACK ✅, triggers ✅           ║
║  TRUNCATE = DDL, WHERE ❌, ROLLBACK ❌, fast ✅              ║
║  DROP    = DDL, removes structure too, no undo              ║
╠══════════════════════════════════════════════════════════════╣
║  DBA Responsibilities (5 Main):                              ║
║  1. Schema Definition  2. Storage Structure                  ║
║  3. Access Authorization  4. Backup & Recovery               ║
║  5. Integrity Constraints                                    ║
╠══════════════════════════════════════════════════════════════╣
║  User Types:                                                 ║
║  Naive → App forms only (ATM user)                          ║
║  App Programmer → Writes SQL in code (Dev)                  ║
║  Sophisticated → Direct SQL queries (Analyst)               ║
║  Specialized → Expert/AI systems (Researcher)               ║
║  DBA → Full control                                          ║
╠══════════════════════════════════════════════════════════════╣
║  Data Dictionary = Metadata store (schema + security + stats)║
║  Logical Data Independence = Change conceptual, views safe   ║
║  Physical Data Independence = Change physical, schema safe   ║
╚══════════════════════════════════════════════════════════════╝
```

---

*Notes inspired by Dr. Rajiv Chopra's "Database Management Systems" — Oxford University Press*
*Enhanced with examples, diagrams, and exam-level answers for BCA Sem 4*
