# 📘 DAY 3 — FULL DETAILED NOTES
## ER Model: Entities, Attributes & Relationships
### Subject: DBMS | Inspiration: Dr. Rajiv Chopra's *"Database Management Systems"*

---

> 💡 **Mindset for today:** The ER Model is the **language of database design**. Before writing a single line of SQL, professionals draw an ER diagram to plan the database. Master this, and you'll design databases like a professional.

---

# 🗂️ TABLE OF CONTENTS

1. [What is the ER Model?](#1-what-is-the-er-model)
2. [Entity and Entity Set](#2-entity-and-entity-set)
3. [Strong vs Weak Entity](#3-strong-vs-weak-entity)
4. [Attributes — All Types in Detail](#4-attributes--all-types-in-detail)
5. [ER Diagram Notation — Complete Reference](#5-er-diagram-notation--complete-reference)
6. [Relationship Sets](#6-relationship-sets)
7. [Degree of Relationship](#7-degree-of-relationship)
8. [Mapping Cardinality (Ratios)](#8-mapping-cardinality-ratios)
9. [Participation Constraints](#9-participation-constraints)
10. [Complete ER Diagram Examples](#10-complete-er-diagram-examples)
11. [Full Answers to All Practice Questions](#11-full-answers-to-all-practice-questions)

---

# 1. What is the ER Model?

## 🔍 The Big Picture First

Before you build a house, you need a **blueprint**. Before you build a database, you need an **ER Diagram**.

The **Entity-Relationship (ER) Model** is a **high-level conceptual data model** used to describe the structure of a database in a visual, easy-to-understand way — using real-world concepts like objects, their properties, and the connections between them.

> 📖 **Dr. Chopra says:** "The ER Model acts as a bridge between the real world and the database. It helps us capture the requirements of a system in a form that is easy for both business users (non-technical) and database designers (technical) to understand."

## 📌 Why ER Model?

| Problem Without ER Model | Solution With ER Model |
|--------------------------|------------------------|
| We don't know what tables to create | ER → each entity becomes a table |
| We don't know which columns belong where | ER → each attribute becomes a column |
| We don't know how to link tables | ER → each relationship becomes a foreign key |
| Design errors found late (expensive to fix) | ER catches issues at planning stage (cheap to fix) |

## 📌 Steps in Database Design Using ER Model

```
Step 1: Requirements Analysis
        → Understand what data needs to be stored
        → Interview stakeholders, read documents
        ↓
Step 2: ER Diagram Design (Conceptual Design)
        → Identify Entities, Attributes, Relationships
        → Assign Cardinalities and Constraints
        ↓
Step 3: Convert ER to Relational Schema (Logical Design)
        → Each Entity → Table
        → Each Attribute → Column
        → Each Relationship → Foreign Key or Junction Table
        ↓
Step 4: Physical Design
        → Choose storage, indexes, file organization
        ↓
Step 5: Implementation
        → Write SQL CREATE TABLE statements
```

---

# 2. Entity and Entity Set

## 🔍 What is an Entity?

An **Entity** is a **real-world object, person, place, event, or concept** that:
1. Has a distinct and independent existence
2. Has data that we want to store

> **Simple rule:** If you can ask "how many of these exist?", it is likely an entity.

**Examples:**
| Category | Entity Examples |
|----------|----------------|
| **Person** | Student, Employee, Doctor, Customer, Teacher |
| **Place** | Branch, Department, City, Hospital Ward |
| **Object** | Book, Car, Product, Equipment |
| **Event** | Exam, Transaction, Appointment, Order |
| **Concept** | Course, Project, Account, Loan |

**NOT an entity (just a property):**
- Age, Name, Salary, Email — these are **attributes** of an entity, not entities themselves

---

## 🔍 What is an Entity Set?

An **Entity Set** is a **collection of entities of the same type** that share the same properties/attributes.

```
Entity = One specific object
         (e.g., the student Raju with RollNo 101)

Entity Set = All objects of the same type
             (e.g., ALL students in the university)
```

**Real-world analogy:**
```
Entity Set "STUDENT" is like a classroom register:
┌─────────────────────────────────────────────────┐
│ STUDENT entity set                              │
├──────────┬──────────────┬─────┬─────────────────┤
│ RollNo   │ Name         │ Age │ Email           │
├──────────┼──────────────┼─────┼─────────────────┤
│ 101      │ Raju Sharma  │ 20  │ raju@mail.com   │  ← entity 1
│ 102      │ Priya Patel  │ 21  │ priya@mail.com  │  ← entity 2
│ 103      │ Rahul Gupta  │ 19  │ rahul@mail.com  │  ← entity 3
└──────────┴──────────────┴─────┴─────────────────┘
      ↑            ↑         ↑          ↑
  Key Attr    Simple Attr  Simple   Simple Attr
```

**In ER Diagrams:**
```
Entity Set = Rectangle  →  [STUDENT]   [COURSE]   [EMPLOYEE]
```

---

# 3. Strong vs Weak Entity

## 📌 Strong Entity

A **Strong Entity** is an entity that:
- Has its **own primary key** (can uniquely identify itself)
- **Exists independently** — doesn't need any other entity to exist
- Represented by a **single rectangle** in ER diagrams

**Examples:**
```
[STUDENT]    → can be identified by RollNo alone
[EMPLOYEE]   → can be identified by EmployeeID alone
[PRODUCT]    → can be identified by ProductID alone
[COURSE]     → can be identified by CourseID alone
```

---

## 📌 Weak Entity

A **Weak Entity** is an entity that:
- Has **no primary key of its own**
- **Cannot exist without** its associated strong entity (called the **owner entity** or **identifying entity**)
- Uses a **Partial Key** (discriminator) combined with the owner entity's primary key to be uniquely identified
- Represented by a **double rectangle** in ER diagrams

**The relationship connecting a weak entity to its owner is called an Identifying Relationship** — drawn as a **double diamond** ◇◇

---

### Deep Example: EMPLOYEE and DEPENDENT

```
EMPLOYEE (Strong Entity)
├── EmployeeID  (Primary Key)
├── Name
└── Salary

DEPENDENT (Weak Entity)
├── DependentName  (Partial Key — not unique on its own)
├── Relationship (to employee)
└── DateOfBirth
```

**Why DEPENDENT is a Weak Entity:**
- Can a "DEPENDENT" record exist in the database if the EMPLOYEE is deleted? **No!**
- Is "DependentName" unique across all dependents? **No!** (Many employees might have a child named "Rohan")
- But is (EmployeeID=101, DependentName="Rohan") unique? **Yes!** (Rohan belonging to employee 101 is unique)

**Full Key of DEPENDENT = EmployeeID (from EMPLOYEE) + DependentName (Partial Key)**

```
ER Diagram notation:
═══════════ (double rectangle) = Weak Entity
◇◇ (double diamond) = Identifying Relationship

  [EMPLOYEE] ════◇ HAS ◇════ ╔DEPENDENT╗
       1              1:N         (DependentName)
                                   (DOB)
                                   (Relation)
```

---

### More Weak Entity Examples

| Weak Entity | Owner (Strong Entity) | Partial Key | Reason |
|-------------|----------------------|-------------|--------|
| `DEPENDENT` | `EMPLOYEE` | DependentName | Dependent can't exist without employee |
| `ORDER_ITEM` | `ORDER` | ItemNo | Line item can't exist without the order |
| `ROOM` | `HOTEL` | RoomNo | Room 101 only makes sense in context of a hotel |
| `QUESTION` | `EXAM` | QuestionNo | Question only belongs to a specific exam |

---

### Key Comparison:

| Feature | Strong Entity | Weak Entity |
|---------|--------------|-------------|
| **Primary Key** | ✅ Has its own | ❌ No own primary key |
| **Existence** | Independent | Depends on owner |
| **ER Symbol** | Single rectangle | Double rectangle ▭▭ |
| **Relationship** | Normal diamond | Double diamond (Identifying) ◇◇ |
| **Identifier** | Primary Key alone | Partial Key + Owner's PK |
| **If owner deleted** | Unaffected | Also deleted (CASCADE) |

---

# 4. Attributes — All Types in Detail

## 🔍 What is an Attribute?

An **Attribute** is a **property, characteristic, or quality** that describes an entity.

> **Analogy:** If STUDENT is a person, then attributes are answers to questions about that person — "What is their name?" → Name, "How old are they?" → Age, "What is their contact?" → Phone.

```
STUDENT entity attributes:
- RollNo       (key attribute)
- Name         (composite: FirstName + LastName)
- Age          (derived: from DateOfBirth)
- PhoneNumbers (multi-valued: can have multiple)
- Email        (simple, single-valued)
```

**In ER Diagrams: Attributes are drawn as Ellipses (ovals) ○ connected to their entity**

---

## 📌 Type 1: Simple (Atomic) Attribute

**Definition:** An attribute that **cannot be divided further** into meaningful sub-parts.

- It is the **basic, indivisible** building block
- When stored in a database, goes into a **single column**

**Examples:**
```
Age          → just a number, cannot be split
RollNo       → just an ID, cannot be split
Salary       → just a number
Gender       → M/F/Other — atomic
StudentID    → atomic identifier
```

**ER Diagram:**
```
STUDENT
   │
   ○ Age       ← simple, single oval
   ○ RollNo    ← simple, single oval
   ○ Gender    ← simple, single oval
```

---

## 📌 Type 2: Composite Attribute

**Definition:** An attribute that can be **meaningfully divided** into smaller sub-attributes, each with independent meaning.

**Why is this useful?**
Sometimes users want to search by part of an attribute (e.g., search by city, or by last name). Storing as composite allows this.

**Examples:**

**Address:**
```
Address
├── HouseNo    (e.g., 42B)
├── Street     (e.g., MG Road)
├── City       (e.g., Pune)
├── State      (e.g., Maharashtra)
└── PinCode    (e.g., 411001)
```

**Name:**
```
Name
├── FirstName  (e.g., Raju)
├── MiddleName (e.g., Kumar)
└── LastName   (e.g., Sharma)
```

**Why Address can't be simple:**
- If stored as one string: "42B MG Road, Pune, Maharashtra 411001"
- You can NOT easily query: `WHERE City = 'Pune'`
- So split it → Address becomes composite

**ER Diagram:**
```
         ┌── HouseNo
         ├── Street
 STUDENT ○ Address ──┼── City
         ├── State
         └── PinCode
```

**In Database (becomes multiple columns):**
```sql
CREATE TABLE Student (
    StudentID INT,
    FirstName VARCHAR(30),
    LastName VARCHAR(30),
    HouseNo VARCHAR(10),
    Street VARCHAR(50),
    City VARCHAR(30),
    State VARCHAR(30),
    PinCode VARCHAR(6)
);
```

---

## 📌 Type 3: Single-Valued Attribute

**Definition:** An attribute that holds **exactly one value** per entity at any given time.

**Examples:**
```
Age         → A person has only one age
StudentID   → A student has only one ID
DateOfBirth → One birth date
BloodGroup  → One blood group per person
```

Most attributes are single-valued by default. This is the **normal case**.

---

## 📌 Type 4: Multi-Valued Attribute

**Definition:** An attribute that can hold **more than one value** for a single entity.

**Examples:**
```
PhoneNumbers   → A person can have home, office, mobile numbers
Skills         → An employee can know Java, Python, SQL
EmailAddresses → Can have personal, work email
Hobbies        → Reading, Coding, Gaming etc.
ColorsOfCar    → A car can be two-toned (black and silver)
```

**ER Diagram:** Multi-valued attribute = **Double Ellipse ◎**
```
EMPLOYEE ◎ PhoneNumbers    ← double oval
         ◎ Skills          ← double oval
```

**How is this handled in a Database?**

Multi-valued attributes **cannot** be stored as a single column. They require a **separate table**:

```sql
-- Wrong approach (violates 1NF):
Employee(EmpID, Name, Phone1, Phone2, Phone3)  -- what if 4 phones?

-- Correct approach (separate table):
Employee(EmpID, Name, Salary)
EmployeePhone(EmpID, PhoneNumber)   -- one row per phone number

-- Data:
EmployeePhone:
EmpID | PhoneNumber
------+--------------
101   | 9876543210
101   | 9812345678    ← Raju has two numbers
102   | 9900112233
```

---

## 📌 Type 5: Derived Attribute

**Definition:** An attribute whose value **can be computed/derived** from another attribute or multiple attributes already stored in the database.

**Key insight:** You do NOT need to store this in the database — you can calculate it whenever needed.

**Examples:**

| Derived Attribute | Derived From | Formula |
|-------------------|-------------|---------|
| `Age` | `DateOfBirth` | `CURRENT_DATE - DateOfBirth` |
| `TotalMarks` | Individual subject marks | `Math + Physics + Chemistry + ...` |
| `TotalSalary` | `BasicSalary + HRA + DA - Tax` | Sum formula |
| `AverageRating` | All individual ratings | `SUM(ratings) / COUNT(ratings)` |
| `ExperienceYears` | `JoiningDate` | `CURRENT_DATE - JoiningDate` |
| `BMI` | Weight and Height | `Weight / (Height)²` |

**ER Diagram:** Derived attribute = **Dashed Ellipse**
```
STUDENT  - - -Age- - -    ← dashed oval (derived from DOB)
         ○ DateOfBirth     ← actual stored attribute
```

**In Database:**
```sql
-- Don't store Age — calculate it when needed:
SELECT Name, TIMESTAMPDIFF(YEAR, DateOfBirth, CURDATE()) AS Age
FROM Student;

-- Or use a computed/virtual column:
ALTER TABLE Student ADD COLUMN Age INT 
    GENERATED ALWAYS AS (YEAR(CURDATE()) - YEAR(DateOfBirth))  VIRTUAL;
```

**Why not always store derived attributes?**
- Storage waste (Age changes every year — you'd need to update millions of records every birthday!)
- Risk of inconsistency (stored Age might not match actual DateOfBirth)
- Just calculate when needed — much cleaner

---

## 📌 Type 6: Key Attribute (Identifier)

**Definition:** An attribute that **uniquely identifies** each entity in an entity set. No two entities in the set can have the same value for this attribute.

**Properties:**
- Must be **unique** for every entity in the set
- Must be **NOT NULL** (every entity must have a value)
- Should be **stable** (shouldn't change over time)
- Should be **minimal** (use as few attributes as possible)

**Examples:**

| Entity Set | Key Attribute | Why it's a good key |
|-----------|--------------|---------------------|
| STUDENT | RollNo | Unique per student, assigned by institution |
| EMPLOYEE | EmployeeID | Unique company-assigned ID |
| PRODUCT | ProductID | Manufacturer's unique code |
| VEHICLE | LicensePlate | Government-issued unique identifier |
| BANK_ACCOUNT | AccountNumber | Unique per account |

**Why Name is NOT a key:**
```
Multiple students can have the same name:
RollNo | Name          | Age
101    | Raju Sharma   | 20
102    | Raju Sharma   | 21   ← same name! Not unique.
103    | Priya Patel   | 19

So Name cannot be a key attribute.
```

**ER Diagram:** Key attribute = **Underlined name inside its ellipse**
```
STUDENT
  │
  ○ [RollNo]     ← underlined = key attribute
  ○ Name
  ○ Age
```

---

## 📌 Composite Key

Sometimes **one attribute alone** is not enough to uniquely identify an entity. We combine two or more attributes to form a **Composite Key**.

**Example:**
```
EXAM_RESULT(StudentID, CourseID, Marks)
            ──────────────────
Key = (StudentID + CourseID) together
→ One student can appear in many exams
→ One course can have many students
→ But one student in one course = exactly one result
```

---

## 📌 Complete Attribute Type Summary

```
Attributes
├── Based on Structure
│   ├── Simple (Atomic)     → Age, RollNo, Gender — indivisible
│   └── Composite           → Name → {FirstName, LastName}
│
├── Based on Number of Values
│   ├── Single-Valued       → Age, DOB, BloodGroup — one value
│   └── Multi-Valued        → PhoneNumbers, Skills — many values ◎
│
├── Based on How Value is Obtained
│   ├── Stored              → DateOfBirth, Salary — physically stored
│   └── Derived             → Age, TotalMarks — computed from stored - - -
│
└── Based on Role
    └── Key Attribute       → Uniquely identifies entity (underlined)
```

---

# 5. ER Diagram Notation — Complete Reference

## 📌 Full Symbol Table

| ER Element | Symbol | Description |
|-----------|--------|-------------|
| **Strong Entity Set** | `[NAME]` Rectangle | Box with entity name |
| **Weak Entity Set** | `╔NAME╗` Double Rectangle | Double-bordered box |
| **Attribute** | `○ name` Single Ellipse | Oval connected to entity |
| **Key Attribute** | `○ [name]` Underlined name | Oval with underlined name |
| **Multi-Valued Attribute** | `◎ name` Double Ellipse | Double oval |
| **Derived Attribute** | `- -name- -` Dashed Ellipse | Dashed oval |
| **Composite Attribute** | Oval with sub-ovals branching | Oval with children |
| **Relationship Set** | `◇ Name ◇` Diamond | Diamond with name |
| **Identifying Relationship** | `◈ Name ◈` Double Diamond | Double-bordered diamond |
| **Total Participation** | `════` Double Line | Double line to entity |
| **Partial Participation** | `────` Single Line | Single line to entity |
| **Cardinality** | `1`, `N`, `M` labels on lines | Numbers near entities |

---

## 📌 Reading an ER Diagram — Step by Step

```
Example: Library System

    BookID   Title   ISBN
      │        │      │
   [MEMBER] ────◇ BORROWS ◇──── [BOOK]
      │          M : N           │
   MemberID                    Author
   Name
   PhoneNos◎  ← multi-valued
```

**How to read this:**
1. `[MEMBER]` and `[BOOK]` are entity sets (rectangles)
2. `BORROWS` is the relationship (diamond)
3. M:N means many members can borrow many books
4. `PhoneNos` with double oval = multi-valued attribute
5. `MemberID` and `BookID` with underline = key attributes

---

# 6. Relationship Sets

## 🔍 What is a Relationship?

A **Relationship** is an **association or connection** between two or more entity sets.

> **Real world analogy:** Just as in a sentence we have "Raju **works in** IT Department" — "works in" is the relationship connecting two entities (Raju and IT Department).

## 📌 Defining a Relationship

A relationship is characterized by:
1. **Name** (a verb phrase): "enrolls in", "works for", "manages", "borrows"
2. **Participating entities**: Which entity sets it connects
3. **Cardinality**: How many of each can participate
4. **Participation**: Is it mandatory or optional?
5. **Attributes** (sometimes): The relationship itself can have attributes

---

## 📌 Relationship with Attributes

Sometimes the **relationship itself has properties** that belong to neither entity alone, but to the association.

**Example — STUDENT enrolls in COURSE:**

```
What is the grade? It belongs to neither Student nor Course alone.
It belongs to the enrollment (the relationship between a specific student and a specific course).

[STUDENT] ─── ◇ ENROLLS IN ◇ ─── [COURSE]
                     │
                   Grade          ← Attribute of the RELATIONSHIP
                   EnrollDate     ← Attribute of the RELATIONSHIP
                   Semester
```

If we stored `Grade` in the Student table: Which grade for which course?
If we stored `Grade` in the Course table: Which grade for which student?
→ It logically belongs to the **ENROLLS IN** relationship.

**In database implementation:**
```sql
-- Relationship with attributes becomes a junction table
CREATE TABLE Enrollment (
    StudentID  INT,
    CourseID   INT,
    Grade      CHAR(2),         ← relationship attribute
    EnrollDate DATE,             ← relationship attribute
    Semester   VARCHAR(20),      ← relationship attribute
    PRIMARY KEY (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Student(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Course(CourseID)
);
```

---

# 7. Degree of Relationship

**Degree** = the **number of entity sets** that participate in a relationship.

## 📌 Binary Relationship (Degree 2)

**Most common** — connects **2 entity sets**.

```
[EMPLOYEE] ──◇ WORKS IN ◇── [DEPARTMENT]
[STUDENT]  ──◇ ENROLLS  ◇── [COURSE]
[DOCTOR]   ──◇ TREATS   ◇── [PATIENT]
[CUSTOMER] ──◇ PLACES   ◇── [ORDER]
```

**In SQL:** Becomes a foreign key in one table or a junction table.

---

## 📌 Ternary Relationship (Degree 3)

Connects **3 entity sets** simultaneously.

**Example — Supplier, Part, Project:**
```
A supplier supplies a specific part to a specific project.

[SUPPLIER] ──┐
             ◇ SUPPLIES ◇──── (Quantity)
[PART]     ──┤
             │
[PROJECT]  ──┘
```

This relationship **cannot be broken into two binary relationships** without losing information!

**Why?** We need to know WHICH supplier supplies WHICH part to WHICH project all at once.

**In Database:**
```sql
CREATE TABLE Supplies (
    SupplierID  INT,
    PartID      INT,
    ProjectID   INT,
    Quantity    INT,           ← ternary relationship attribute
    PRIMARY KEY (SupplierID, PartID, ProjectID),
    FOREIGN KEY (SupplierID) REFERENCES Supplier(SupplierID),
    FOREIGN KEY (PartID) REFERENCES Part(PartID),
    FOREIGN KEY (ProjectID) REFERENCES Project(ProjectID)
);
```

---

## 📌 Unary (Recursive) Relationship (Degree 1)

An entity set in a relationship **with itself**.

**Example — EMPLOYEE manages EMPLOYEE:**
```
[EMPLOYEE]
    │   └──── ◇ MANAGES ◇ ───→ to another EMPLOYEE
    │
(Every employee has a manager who is also an employee)
```

**Real scenario:**
```
EmpID | Name     | ManagerID
------+----------+----------
101   | Raju     | 103        ← Raju reports to Amit
102   | Priya    | 103        ← Priya reports to Amit
103   | Amit     | NULL       ← Amit is top-level manager
```

**In Database (self-referencing foreign key):**
```sql
CREATE TABLE Employee (
    EmpID     INT PRIMARY KEY,
    Name      VARCHAR(50),
    ManagerID INT,
    FOREIGN KEY (ManagerID) REFERENCES Employee(EmpID)  ← self-reference
);
```

---

# 8. Mapping Cardinality (Ratios)

## 🔍 What is Cardinality?

**Cardinality** (also called **Mapping Ratio / Cardinality Ratio**) specifies the **number of entity instances** in one entity set that can be associated with entity instances in another entity set through a relationship.

> 📖 **Dr. Chopra:** "Cardinality is like a rule of the real world captured in the database. If a department can have many employees but each employee belongs to only one department — that is a cardinality constraint. Violating it would mean the database allows impossible real-world states."

---

## 📌 Type 1: One-to-One (1:1)

**Rule:** One entity in A is associated with **at most one** entity in B, and vice versa.

```
A ──────────────── B
One A →  One B
One B →  One A
```

**Real Examples:**
```
EMPLOYEE manages DEPARTMENT
→ Each employee manages at most one department
→ Each department has at most one manager

PERSON has PASSPORT
→ Each person has at most one passport
→ Each passport belongs to exactly one person

HUSBAND is married to WIFE (in monogamous marriage)
→ Each husband has at most one wife
→ Each wife has at most one husband
```

**ER Diagram:**
```
[EMPLOYEE] ─ 1 ─◇ MANAGES ◇─ 1 ─ [DEPARTMENT]
```

**In Database:**
```sql
-- Option 1: FK in one table
CREATE TABLE Department (
    DeptID    INT PRIMARY KEY,
    DeptName  VARCHAR(50),
    ManagerID INT UNIQUE,          ← UNIQUE ensures 1:1
    FOREIGN KEY (ManagerID) REFERENCES Employee(EmpID)
);

-- UNIQUE constraint enforces 1:1 (one manager per dept, one dept per manager)
```

---

## 📌 Type 2: One-to-Many (1:N)

**Rule:** One entity in A can be associated with **many** entities in B, but each entity in B is associated with **at most one** entity in A.

```
A ──────────────── B B B B
One A → Many B's
One B → One A
```

**Real Examples:**
```
DEPARTMENT has EMPLOYEES
→ One department has many employees
→ Each employee belongs to exactly one department

CUSTOMER places ORDERS
→ One customer can place many orders
→ Each order belongs to exactly one customer

MOTHER has CHILDREN
→ One mother can have many children
→ Each child has exactly one biological mother

TEACHER teaches STUDENTS (in a single subject class)
→ One teacher, many students
→ Each student (in that class) has one teacher
```

**ER Diagram:**
```
[DEPARTMENT] ─ 1 ─◇ HAS ◇─ N ─ [EMPLOYEE]
```

**In Database:**
```sql
-- FK goes in the "Many" side:
CREATE TABLE Employee (
    EmpID  INT PRIMARY KEY,
    Name   VARCHAR(50),
    DeptID INT,                    ← FK in Employee (the "many" side)
    FOREIGN KEY (DeptID) REFERENCES Department(DeptID)
);
```

**Rule: In 1:N, the foreign key always goes in the "N" (many) side table.**

---

## 📌 Type 3: Many-to-One (N:1)

**Rule:** Many entities in A relate to one entity in B.

This is just **1:N viewed from the other direction**.

```
A A A A ──────────────── B
Many A's → One B
One B → Many A's
```

**Examples:**
```
EMPLOYEES work in DEPARTMENT (many employees → one department)
STUDENTS attend UNIVERSITY (many students → one university)
BOOKS belong to AUTHOR (many books → one author, simplified)
```

N:1 and 1:N are **mathematically the same** — just named from different perspectives.

---

## 📌 Type 4: Many-to-Many (M:N)

**Rule:** One entity in A can be associated with **many** entities in B, AND one entity in B can be associated with **many** entities in A.

```
A A A ──────────────── B B B
Many A's → Many B's
Many B's → Many A's
```

**Real Examples:**
```
STUDENT enrolls in COURSE
→ One student takes many courses (Maths, Physics, CS)
→ One course has many students (100 students in Maths)

ACTOR appears in MOVIE
→ One actor appears in many movies
→ One movie has many actors

DOCTOR treats PATIENT
→ One doctor treats many patients (over the years)
→ One patient may be treated by many doctors (specialists)

EMPLOYEE works on PROJECT
→ One employee works on multiple projects
→ One project has multiple team members
```

**ER Diagram:**
```
[STUDENT] ─ M ─◇ ENROLLS IN ◇─ N ─ [COURSE]
```

**In Database — Requires a Junction Table (Bridge Table):**

M:N relationships **cannot be represented with a simple FK**. We need an intermediate table.

```sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50)
);

CREATE TABLE Course (
    CourseID INT PRIMARY KEY,
    CourseName VARCHAR(100)
);

-- Junction table for M:N relationship:
CREATE TABLE Enrollment (
    StudentID  INT,
    CourseID   INT,
    Grade      CHAR(2),        ← relationship attribute
    Semester   VARCHAR(20),    ← relationship attribute
    PRIMARY KEY (StudentID, CourseID),  ← Composite PK
    FOREIGN KEY (StudentID) REFERENCES Student(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Course(CourseID)
);
```

---

## 📌 Cardinality Summary Table

| Type | Notation | Real Example | FK Placement |
|------|----------|-------------|--------------|
| **One-to-One** | 1:1 | Person ↔ Passport | FK in either table (use UNIQUE) |
| **One-to-Many** | 1:N | Department → Employees | FK in the "many" (N) side table |
| **Many-to-One** | N:1 | Employees → Department | FK in the "many" (N) side table |
| **Many-to-Many** | M:N | Students ↔ Courses | Junction table needed |

---

# 9. Participation Constraints

## 🔍 What is a Participation Constraint?

A **Participation Constraint** specifies whether the **existence of an entity depends on it being related** to another entity via a relationship.

It answers: "**Must** every entity in this set participate in the relationship, or is it optional?"

---

## 📌 Total Participation (Mandatory / Existence Dependency)

**Definition:** **Every** entity in the entity set must participate in at least one instance of the relationship. No entity is allowed to exist without being part of the relationship.

**ER Symbol: Double Line (═════)**

**Examples:**

```
LOAN must be taken by a CUSTOMER:
→ Can a loan record exist without a customer? NO
→ Every LOAN MUST have a CUSTOMER
→ LOAN has TOTAL participation in the "TAKEN BY" relationship

[CUSTOMER] ─────────◇ TAKES ◇═════ [LOAN]
                    (single)        (double)
→ LOAN has total participation (every loan must have a customer)
→ CUSTOMER has partial participation (not every customer has a loan)
```

```
More Examples of Total Participation:
- Every EMPLOYEE must belong to a DEPARTMENT
- Every ORDER_ITEM must belong to an ORDER (weak entity)
- Every DEPENDENT must have an EMPLOYEE (weak entity existence)
- Every BOOK COPY must be a copy of a BOOK
```

---

## 📌 Partial Participation (Optional)

**Definition:** Some entities in the set **may not** participate in any instance of the relationship. Participation is optional.

**ER Symbol: Single Line (─────)**

**Examples:**

```
Not every EMPLOYEE manages a DEPARTMENT:
→ Many employees are just regular workers (no management role)
→ EMPLOYEE has PARTIAL participation in "MANAGES" relationship

[EMPLOYEE] ─────◇ MANAGES ◇═════ [DEPARTMENT]
(partial)                          (total)
→ Every DEPARTMENT must have a manager (total for DEPARTMENT)
→ Not every EMPLOYEE is a manager (partial for EMPLOYEE)
```

```
More Examples of Partial Participation:
- Not every CUSTOMER has placed an ORDER (partial for CUSTOMER)
- Not every STUDENT has submitted an assignment (partial for STUDENT)
- Not every EMPLOYEE has a DEPENDENT (partial for EMPLOYEE)
```

---

## 📌 Combined Cardinality + Participation Example

**Scenario: BANK with CUSTOMERS and LOANS**

```
Rules:
1. A customer can take 0 or more loans
2. Every loan must have at least one customer (total)
3. A customer can take at most one loan (simplified 1:N for this bank)

[CUSTOMER] ─────────────◇ BORROWS ◇════════════ [LOAN]
  1                       1 : N                   N
(partial: customer may    (one customer, many    (total: loan must
 have no loans)           loans possible)         have a customer)
```

---

## 📌 Participation vs Cardinality — Don't Confuse Them!

| Concept | Question it answers | Symbol |
|---------|--------------------|----|
| **Cardinality** | How MANY can be associated? | 1, N, M (labels on lines) |
| **Participation** | MUST every entity participate? | Single/Double line |

```
Example:
[EMPLOYEE] ═══ 1 ─◇ MANAGES ◇─ N ═══ [DEPARTMENT]

Reading this:
- Double line on EMPLOYEE side → Total participation (every employee manages... wait this is wrong)
- Actually: ══ means total, ── means partial
- 1:N means one employee manages many departments

Correct version:
[EMPLOYEE] ──── 1 ─◇ MANAGES ◇─ N ════ [DEPARTMENT]
→ Partial participation of EMPLOYEE (not every employee is a manager)
→ Total participation of DEPARTMENT (every department must have a manager)
→ 1:N cardinality (one employee manages multiple departments)
```

---

# 10. Complete ER Diagram Examples

## 📌 Example 1: University Database

**Entities:** STUDENT, COURSE, PROFESSOR, DEPARTMENT

```
Requirements:
- Students enroll in courses (Many-to-Many)
- Professors teach courses (One-to-Many: one professor, many courses)
- Departments offer courses (One-to-Many: one department, many courses)
- Professors belong to departments (Many-to-One)

ER Diagram (Text Representation):

   RollNo   Name     Email
    │ (U)    │         │
  [STUDENT] ══M══◇ ENROLLS IN ◇══N══ [COURSE]
                        │                │
                      Grade           CourseID (U)
                      Semester        CourseName
                                      Credits

  [COURSE]  ──N──◇ TAUGHT BY ◇──1── [PROFESSOR]
                                          │
                                        EmpID (U)
                                        Name
                                        Salary

  [DEPARTMENT] ──1──◇ OFFERS ◇──N── [COURSE]
       │
    DeptID (U)
    DeptName

  [PROFESSOR] ──N──◇ BELONGS TO ◇──1── [DEPARTMENT]

Legend: (U) = underlined key attribute
        M, N = cardinality
        ══ = total participation
        ── = partial participation
```

---

## 📌 Example 2: Library System

**Entities:** MEMBER, BOOK, AUTHOR

```
Requirements:
- Members borrow Books (M:N — one member borrows many, one book borrowed by many)
- Authors write Books (M:N — one author writes many books, one book has multiple authors)
- Each Book has a unique ISBN
- Members have one or more phone numbers

ER Diagram:

   MemberID   Name   ◎ PhoneNos
     │(U)      │         │
  [MEMBER] ──M──◇ BORROWS ◇──N── [BOOK]
                    │                │   │     │       │
                 BorrowDate       BookID(U)  Title  ISBN(U)
                 ReturnDate

  [BOOK] ──M──◇ WRITTEN BY ◇──N── [AUTHOR]
                                       │         │
                                    AuthorID(U)  AuthorName
```

---

## 📌 Example 3: Hospital System (Complex)

```
Entities: PATIENT, DOCTOR, WARD, TREATMENT

Requirements:
- Doctors treat Patients: M:N with TreatmentDate, Diagnosis attributes
- Patients are assigned to Wards: N:1 (many patients, one ward per patient)
- Every Patient must be assigned to a Ward (total)
- Not every patient has been treated by every doctor

   PatientID   Name    Age    BloodGroup
     │(U)        │      │- -     │  (derived Age from DOB)
  [PATIENT] ════N═══◇ ASSIGNED TO ◇═══1═══ [WARD]
                │                              │
          (total: every patient              WardID(U)
           in some ward)                     WardName
                                             Capacity

  [PATIENT] ──M──◇ TREATED BY ◇──N── [DOCTOR]
                       │                  │
                  TreatmentDate         DocID(U)
                  Diagnosis              Name
                  Prescription          ◎ Specialization

Weak Entity:
  [DOCTOR] ══1══◈ HAS ◈══N══╔DEPENDENT╗
                              DependentName (partial key)
                              Relation
                              DOB
```

---

# 11. Full Answers to All Practice Questions

## ✅ Easy Questions

---

### Q1. What is the difference between an Entity and an Entity Set?

**Answer:**

| Aspect | Entity | Entity Set |
|--------|--------|-----------|
| **Definition** | A **single, specific instance** of a real-world object about which data is stored | A **collection of similar entities** that share the same attributes |
| **Analogy** | One specific student: "Raju Sharma, RollNo 101" | ALL students in the university: the STUDENT table |
| **Level** | Instance level (one row in a table) | Type level (the entire table) |
| **Count** | One | Many (could be thousands) |
| **ER Symbol** | Not directly drawn | Drawn as a rectangle |
| **In Database** | One row in a table | The entire table |

**Example:**
```
Entity Set: EMPLOYEE
(represents the concept of all employees)

Entities (specific instances):
- Employee(EmpID=101, Name="Raju", Dept="IT")
- Employee(EmpID=102, Name="Priya", Dept="HR")
- Employee(EmpID=103, Name="Rahul", Dept="Finance")

Each row is an entity. The entire table is the entity set.
```

---

### Q2. Give 2 examples each of: simple, composite, multi-valued, and derived attributes.

**Answer:**

**Simple (Atomic) Attributes — cannot be divided:**
1. `Age` → Just a number (e.g., 20). Cannot be meaningfully split.
2. `StudentID` → Just an ID (e.g., 101). Atomic identifier.

*(Bonus: `Gender`, `BloodGroup`, `Salary`)*

**Composite Attributes — can be meaningfully divided:**
1. `Name` → Divided into {`FirstName`, `MiddleName`, `LastName`}
2. `Address` → Divided into {`HouseNo`, `Street`, `City`, `State`, `PinCode`}

*(Bonus: `DateOfBirth` = {Day, Month, Year})*

**Multi-Valued Attributes — can hold multiple values:**
1. `PhoneNumbers` → An employee can have personal, office, and mobile numbers: {9876543210, 9812345678}
2. `Skills` → A programmer can know: {Java, Python, SQL, JavaScript, React}

*(Bonus: `EmailAddresses`, `Hobbies`, `Degrees`)*

**Derived Attributes — computed from other stored attributes:**
1. `Age` → Derived from `DateOfBirth` using formula: `CURRENT_DATE - DateOfBirth`
2. `TotalMarks` → Derived from individual subject marks: `Math + Physics + Chemistry + English`

*(Bonus: `ExperienceYears` from `JoiningDate`, `TotalSalary` from Basic + HRA + DA)*

---

### Q3. What symbol represents a weak entity in an ER diagram?

**Answer:**

A **Weak Entity** is represented by a **Double Rectangle** (rectangle within a rectangle) in an ER diagram.

```
Strong Entity:             Weak Entity:
┌──────────┐              ╔══════════╗
│ EMPLOYEE │              ║DEPENDENT ║
└──────────┘              ╚══════════╝
(single border)           (double border)
```

Additionally:
- The **identifying relationship** (connecting weak entity to its owner) is drawn as a **Double Diamond** ◈
- The **partial key** of the weak entity is drawn with a **dashed underline**

```
Complete notation:
[EMPLOYEE] ══════◈ HAS ◈══════ ╔DEPENDENT╗
              (Identifying          (Weak
              Relationship,         Entity,
              Double Diamond)       Double Rectangle)
                                       │
                                   DependentName (dashed underline = partial key)
```

---

### Q4. What is a key attribute?

**Answer:**

A **Key Attribute** is an attribute that **uniquely identifies** each entity in an entity set.

**Properties of a Key Attribute:**
1. **Uniqueness:** No two entities in the entity set can have the same value
2. **Non-null:** Every entity must have a value for it (cannot be NULL)
3. **Stability:** Ideally should not change over time
4. **Minimality:** Should use as few attributes as possible

**ER Symbol:** The attribute name is **underlined** inside its ellipse.

**Examples:**

| Entity Set | Key Attribute | Why it qualifies |
|-----------|--------------|-----------------|
| STUDENT | `RollNo` | Every student gets a unique roll number from the institution |
| EMPLOYEE | `EmployeeID` | Company assigns unique ID to every employee |
| PRODUCT | `Barcode` | Manufacturer assigns globally unique barcode |
| CAR | `VehicleRegistrationNo` | Government-issued, unique per vehicle |

**Why not all attributes qualify:**
- `Name` — many people share the same name (not unique)
- `Age` — many people have the same age (not unique)
- `Department` — many employees in the same department (not unique)

---

## ✅ Medium Questions

---

### Q5. Draw an ER diagram for a Library System

**Requirements:**
- Books: BookID, Title, ISBN, Author
- Members: MemberID, Name, Phone
- Members BORROW Books (M:N)

**ER Diagram:**

```
                     BorrowDate  ReturnDate
                        │            │
MemberID  Name  ◎Phone  │            │
  │(U)     │      │     │            │
[MEMBER] ──M──────◇──BORROWS──◇──────N──── [BOOK]
                                             │    │    │     │
                                          BookID Title  ISBN  Author
                                           (U)         (U)
```

**Explanation of design decisions:**

| Decision | Reasoning |
|----------|-----------|
| M:N cardinality | One member can borrow many books at different times; one book can be borrowed by many members (serially) |
| Phone is multi-valued (◎) | Members can have home, work, and mobile numbers |
| BorrowDate, ReturnDate on relationship | These properties belong to the borrow transaction, not to member or book alone |
| ISBN is also a key (alternate key / candidate key) | ISBN is globally unique — can also uniquely identify a book |
| Partial participation for MEMBER | Not every member who registers must have borrowed a book |
| Total participation for BOOK | Every book record exists because it's part of the library — it must be available to be borrowed (arguable — designer choice) |

---

### Q6. EMPLOYEE and DEPENDENT — Strong vs Weak? Why?

**Answer:**

**EMPLOYEE = Strong Entity**

*Justification:*
- EMPLOYEE has its own primary key: `EmployeeID`
- Each employee can be uniquely identified by their EmployeeID alone
- An EMPLOYEE record exists independently — even if they have no dependents, the employee record remains valid
- Does not depend on any other entity for its existence

**DEPENDENT = Weak Entity**

*Justification:*

1. **No own primary key:** `DependentName` alone is NOT unique across all dependents.
   - Employee 101 has a child named "Rohan"
   - Employee 202 also has a child named "Rohan"
   - These are different "Rohans" but we can't distinguish them by name alone

2. **Existence depends on owner:** If an employee (say EmpID=101) leaves the company and their record is deleted, all records of their dependents should also be deleted. A "DEPENDENT" has no meaning outside the context of their employee.

3. **Identified using:** Full key = EmployeeID (from EMPLOYEE) + DependentName (Partial Key)
   - (101, "Rohan") → Rohan who is dependent of employee 101
   - (202, "Rohan") → Different Rohan, dependent of employee 202

4. **ER Notation:**
```
[EMPLOYEE] ════════◈ HAS ◈════════ ╔DEPENDENT╗
    1           (Identifying)       N
                  Relationship
                 (Double Diamond)   (Double Rectangle)
```

---

### Q7. DOCTOR – PATIENT Relationship: Cardinality and Participation Constraints

**Answer:**

**Cardinality: Many-to-Many (M:N)**

*Reasoning:*
- One doctor treats many patients (Dr. Mehta has 500 patients)
- One patient is treated by many doctors (a patient may see a general physician, cardiologist, and neurologist)
- → Neither side is "one" — it's M:N

**Participation Constraints:**

| Entity | Participation Type | Reason |
|--------|-------------------|--------|
| **DOCTOR** | **Partial** (single line) | A doctor registered in the system may not currently have any patients (new doctor, doctor on leave, specialist doctor with no current cases) |
| **PATIENT** | **Total** (double line) | Every patient record in the system is in the hospital to be treated — they MUST be treated by at least one doctor. A PATIENT with no assigned doctor is an impossible/invalid record. |

**ER Representation:**
```
[DOCTOR] ────M────◇ TREATS ◇════N════ [PATIENT]
 (partial)                             (total)

Reading: Not every doctor currently treats a patient (partial),
         but every patient must be treated by at least one doctor (total).
```

**Relationship Attributes:**
The TREATS relationship would have attributes:
- `TreatmentDate` (when was the treatment)
- `Diagnosis` (what was diagnosed in this visit)
- `Prescription` (medicines given)
- These belong to the relationship, not to doctor or patient alone.

---

## ✅ Hard (Exam Level) Question

---

### Q8. Design an ER Diagram for Hospital Management System

**Entities:** PATIENT, DOCTOR, WARD, TREATMENT

**Complete Design:**

**Step 1: Identify Attributes for each entity**

```
PATIENT:
- PatientID (Key)
- Name
- Age (Derived from DOB)
- DateOfBirth (Stored)
- BloodGroup
- Address (Composite: Street, City, State, Pin)
- PhoneNumbers (Multi-valued)

DOCTOR:
- DoctorID (Key)
- Name
- Qualification
- Specialization (Multi-valued: a doctor can have multiple specializations)
- Salary

WARD:
- WardID (Key)
- WardName (e.g., ICU, General, Pediatric)
- Capacity (total beds)
- CurrentOccupancy (Derived from counting admitted patients)

TREATMENT:
- Can be a relationship with attributes, or a separate entity
→ We make it a separate entity (TREATMENT) since it has rich data
- TreatmentID (Key)
- TreatmentType (Surgery, Medication, Physiotherapy)
- StartDate
- EndDate
- Cost
```

**Step 2: Identify Relationships**

| Relationship | Entities | Cardinality | Participation |
|-------------|----------|-------------|---------------|
| ADMITTED_TO | PATIENT, WARD | N:1 (many patients, one ward per patient) | PATIENT: Total (must be in some ward), WARD: Partial (ward may be empty) |
| RECEIVES | PATIENT, TREATMENT | 1:N (one patient, many treatments) | PATIENT: Partial (outpatient may not receive in-db treatment), TREATMENT: Total (every treatment involves a patient) |
| PERFORMS | DOCTOR, TREATMENT | M:N (one doctor performs many treatments, one complex treatment may have multiple doctors) | DOCTOR: Partial (not every doctor is currently performing), TREATMENT: Total (must have at least one doctor) |

**Step 3: Complete ER Diagram**

```
         PatientID  Name  -Age-  DOB   BloodGroup  ◎PhoneNos
           │(U)      │    (d)     │        │            │
Address(composite)──┘
├── Street
├── City                [PATIENT]
├── State            ═══════╪═══════════════════
└── Pin              ║      ║                  ║
                     ║      ║                  ║
         [PATIENT] ══N══◇ ADMITTED TO ◇══1════ [WARD]
                    (total)              (partial)
                                             │   │        │
                                          WardID(U) WardName  Capacity
                                                         - -CurrentOccupancy- -

         [PATIENT] ──1──◇ RECEIVES ◇──N── [TREATMENT]
                  (partial)          (total)
                                        │         │         │      │
                                    TreatmentID(U) Type  StartDate  Cost

         [DOCTOR] ──M──◇ PERFORMS ◇──N── [TREATMENT]
                (partial)           (total)
                   │          (Date attribute on relationship)
                DoctorID(U)
                Name
                ◎ Specialization
                Salary


Legend:
(U) = Key Attribute (underlined)
(d) = Derived Attribute (dashed ellipse)
◎   = Multi-valued attribute (double ellipse)
═══ = Total Participation (double line)
─── = Partial Participation (single line)
◇   = Relationship (diamond)
◈   = Identifying Relationship (double diamond, for weak entities)
```

**Step 4: Convert to Relational Schema (Bonus)**

```sql
CREATE TABLE Ward (
    WardID    INT PRIMARY KEY,
    WardName  VARCHAR(50),
    Capacity  INT
);

CREATE TABLE Patient (
    PatientID  INT PRIMARY KEY,
    Name       VARCHAR(100),
    DOB        DATE,
    BloodGroup CHAR(3),
    Street     VARCHAR(100),
    City       VARCHAR(50),
    State      VARCHAR(50),
    Pin        VARCHAR(6),
    WardID     INT NOT NULL,             -- Total participation
    FOREIGN KEY (WardID) REFERENCES Ward(WardID)
);

CREATE TABLE PatientPhone (               -- Multi-valued attribute
    PatientID   INT,
    PhoneNumber VARCHAR(15),
    PRIMARY KEY (PatientID, PhoneNumber),
    FOREIGN KEY (PatientID) REFERENCES Patient(PatientID)
);

CREATE TABLE Doctor (
    DoctorID    INT PRIMARY KEY,
    Name        VARCHAR(100),
    Salary      DECIMAL(10,2)
);

CREATE TABLE DoctorSpecialization (       -- Multi-valued attribute
    DoctorID        INT,
    Specialization  VARCHAR(50),
    PRIMARY KEY (DoctorID, Specialization),
    FOREIGN KEY (DoctorID) REFERENCES Doctor(DoctorID)
);

CREATE TABLE Treatment (
    TreatmentID   INT PRIMARY KEY,
    TreatmentType VARCHAR(50),
    StartDate     DATE,
    EndDate       DATE,
    Cost          DECIMAL(10,2),
    PatientID     INT NOT NULL,          -- Total participation
    FOREIGN KEY (PatientID) REFERENCES Patient(PatientID)
);

CREATE TABLE DoctorTreatment (           -- M:N relationship
    DoctorID    INT,
    TreatmentID INT,
    TreatDate   DATE,
    PRIMARY KEY (DoctorID, TreatmentID),
    FOREIGN KEY (DoctorID) REFERENCES Doctor(DoctorID),
    FOREIGN KEY (TreatmentID) REFERENCES Treatment(TreatmentID)
);
```

---

# 📌 QUICK REVISION CHEAT SHEET

```
╔══════════════════════════════════════════════════════════════════╗
║                      DAY 3 CHEAT SHEET                          ║
╠══════════════════════════════════════════════════════════════════╣
║  ER MODEL SYMBOLS:                                               ║
║  [NAME]        = Entity Set (Rectangle)                          ║
║  ╔NAME╗        = Weak Entity (Double Rectangle)                  ║
║  ○ name        = Attribute (Ellipse)                            ║
║  ○ [name]      = Key Attribute (Underlined)                     ║
║  ◎ name        = Multi-Valued Attribute (Double Ellipse)        ║
║  - -name- -    = Derived Attribute (Dashed Ellipse)             ║
║  ◇ Name ◇      = Relationship (Diamond)                         ║
║  ◈ Name ◈      = Identifying Relationship (Double Diamond)      ║
║  ════          = Total Participation (Double Line)               ║
║  ────          = Partial Participation (Single Line)             ║
╠══════════════════════════════════════════════════════════════════╣
║  ATTRIBUTE TYPES:                                                ║
║  Simple → indivisible (Age, ID)                                 ║
║  Composite → divisible (Name = First + Last)                    ║
║  Single-valued → one value (DOB, BloodGroup)                    ║
║  Multi-valued → many values (PhoneNos, Skills) ◎               ║
║  Derived → computed (Age from DOB, Total from parts) - - -      ║
║  Key → uniquely identifies entity (underlined)                  ║
╠══════════════════════════════════════════════════════════════════╣
║  CARDINALITY:                                                    ║
║  1:1 → Person ↔ Passport; FK with UNIQUE constraint            ║
║  1:N → Dept → Employees; FK on the N side                      ║
║  M:N → Student ↔ Course; Needs junction table                  ║
╠══════════════════════════════════════════════════════════════════╣
║  PARTICIPATION:                                                  ║
║  Total (═) → MUST participate (every loan has a customer)       ║
║  Partial (─) → OPTIONAL (not every customer has a loan)         ║
╠══════════════════════════════════════════════════════════════════╣
║  STRONG vs WEAK ENTITY:                                          ║
║  Strong → has own PK, exists independently                      ║
║  Weak → no own PK, needs owner entity, partial key              ║
║         connected via Identifying Relationship (◈)              ║
╠══════════════════════════════════════════════════════════════════╣
║  RELATIONSHIP DEGREES:                                           ║
║  Unary (1 entity) → Employee manages Employee                   ║
║  Binary (2 entities) → Student enrolls in Course  ← MOST COMMON║
║  Ternary (3 entities) → Supplier supplies Part to Project       ║
╚══════════════════════════════════════════════════════════════════╝
```

---

*Notes inspired by Dr. Rajiv Chopra's "Database Management Systems" — Oxford University Press*
*Enhanced with exam-level answers, SQL implementations, and complete ER diagrams for BCA Sem 4*
