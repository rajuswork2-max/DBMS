# 📘 DAY 5 — FULL DETAILED NOTES
## Relational Algebra: Select, Project, Set Operations
### Subject: DBMS | Inspiration: Dr. Rajiv Chopra's *"Database Management Systems"*

---

> 💡 **Mindset for today:** Relational Algebra is the **mathematics behind SQL**. Every SQL query you write is secretly a Relational Algebra expression being evaluated by the DBMS. Master RA and SQL queries will make total intuitive sense.

---

# 🗂️ TABLE OF CONTENTS

1. [What is Relational Algebra?](#1-what-is-relational-algebra)
2. [The Sample Database — Used Throughout](#2-the-sample-database)
3. [SELECT Operation — σ (Sigma)](#3-select-operation--σ-sigma)
4. [PROJECT Operation — π (Pi)](#4-project-operation--π-pi)
5. [Combining Select and Project](#5-combining-select-and-project)
6. [UNION Operation — ∪](#6-union-operation--)
7. [INTERSECTION Operation — ∩](#7-intersection-operation--)
8. [DIFFERENCE Operation — −](#8-difference-operation--)
9. [Union-Compatibility — The Critical Requirement](#9-union-compatibility--the-critical-requirement)
10. [Master Comparison Table](#10-master-comparison-table)
11. [RA Expression Writing Guide](#11-ra-expression-writing-guide)
12. [Full Solved Practice Problems](#12-full-solved-practice-problems)

---

# 1. What is Relational Algebra?

## 🔍 The Big Picture

**Relational Algebra (RA)** is a **formal, mathematical query language** for relational databases. It provides a set of **operations** that take one or two relations (tables) as input and produce a new relation as output.

> 📖 **Dr. Chopra says:** "Relational Algebra is the theoretical foundation upon which SQL is built. While SQL is declarative ('what you want'), Relational Algebra is procedural ('how to get it — step by step'). Understanding RA gives you deep insight into how a DBMS actually processes queries internally."

---

## 📌 Key Properties of Relational Algebra

### 1. Procedural Language
Unlike SQL (which is declarative), RA is **procedural** — you specify the exact sequence of operations to retrieve data.

```
SQL (Declarative):
"Give me names of CSE students older than 20."
→ You say WHAT you want, not HOW.

Relational Algebra (Procedural):
π Name ( σ Branch='CSE' ∧ Age > 20 (STUDENT) )
→ Step 1: Filter rows where Branch=CSE AND Age>20
→ Step 2: From those rows, keep only the Name column
You specify EXACTLY HOW to get the result.
```

### 2. Closed Under Operations
Every RA operation takes **relation(s) as input** and produces a **relation as output**.
This means you can compose operations — the output of one becomes the input of another.

```
σ Age > 20 (STUDENT)          → produces a relation (subset of STUDENT)
π Name (σ Age > 20 (STUDENT)) → uses that relation as input → produces Name-only relation
```

### 3. Set-Based
RA operates on **sets of tuples** (rows). Duplicate rows are automatically eliminated (like SQL's `DISTINCT`).

### 4. Foundation of SQL
Every SQL query can be expressed as RA:
```
SELECT Name FROM Student WHERE Age > 20;
IS EQUIVALENT TO:
π Name (σ Age>20 (STUDENT))
```

---

## 📌 Classification of RA Operations

```
Relational Algebra Operations
│
├── Unary Operations (work on ONE relation)
│   ├── σ — Select (filter rows)
│   └── π — Project (filter columns)
│
├── Set Operations (work on TWO relations — both union-compatible)
│   ├── ∪ — Union (combine, remove duplicates)
│   ├── ∩ — Intersection (common rows only)
│   └── − — Difference (in R but not in S)
│
└── Binary Operations (work on TWO relations — covered in Day 6)
    ├── × — Cartesian Product
    ├── ⋈ — Join (Natural, Theta, Equi)
    └── ÷ — Division
```

Today (Day 5) covers: **σ, π, ∪, ∩, −**

---

# 2. The Sample Database

**We use these 3 tables for ALL examples and practice problems today.**

---

## STUDENT Table

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 102    | Priya | 22  | ECE    |
| 103    | Arjun | 20  | CSE    |
| 104    | Meena | 23  | IT     |
| 105    | Vijay | 21  | CSE    |

**Table facts:**
- 5 students total
- 3 in CSE (Raju, Arjun, Vijay), 1 in ECE (Priya), 1 in IT (Meena)
- Ages: 20, 21, 21, 22, 23
- Primary Key: RollNo

---

## COURSE Table

| CourseID | CourseName      | Credits |
|----------|-----------------|---------|
| C001     | DBMS            | 4       |
| C002     | OS              | 4       |
| C003     | Software Eng.   | 3       |

**Table facts:**
- 3 courses
- 2 courses with 4 credits, 1 with 3 credits
- Primary Key: CourseID

---

## ENROLL Table

| RollNo | CourseID | Semester |
|--------|----------|----------|
| 101    | C001     | 4        |
| 101    | C002     | 4        |
| 102    | C001     | 4        |
| 103    | C003     | 4        |

**Table facts:**
- 4 enrollment records
- RollNo 101 (Raju) is enrolled in C001 AND C002
- RollNo 102 (Priya) is in C001 only
- RollNo 103 (Arjun) is in C003 only
- RollNo 104 (Meena) and 105 (Vijay) → **NOT enrolled in anything**
- Primary Key: (RollNo, CourseID)

---

# 3. SELECT Operation — σ (Sigma)

## 🔍 What is Select?

The **Select operation (σ)** filters **rows (tuples)** from a relation based on a given condition. It is a **horizontal operation** — it cuts the table horizontally.

```
σ condition (Relation)
```

> 📖 **Dr. Chopra:** "Think of the Select operation as passing a table through a filter. Only rows that satisfy the filter condition pass through. The structure (number of columns) remains exactly the same — only the number of rows can decrease."

**Key facts:**
- Input: One relation
- Output: A new relation with the **same columns** but only **qualifying rows**
- Never changes the number of columns
- The condition is called a **selection condition** or **predicate**

---

## 📌 Basic Select Examples

### Example 1: All CSE students

**RA Expression:**
```
σ Branch='CSE' (STUDENT)
```

**Execution:**
```
Check each row:
Row 101 (Raju,  CSE) → Branch='CSE'? YES ✅ → included
Row 102 (Priya, ECE) → Branch='CSE'? NO  ❌ → excluded
Row 103 (Arjun, CSE) → Branch='CSE'? YES ✅ → included
Row 104 (Meena, IT)  → Branch='CSE'? NO  ❌ → excluded
Row 105 (Vijay, CSE) → Branch='CSE'? YES ✅ → included
```

**Result:**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 103    | Arjun | 20  | CSE    |
| 105    | Vijay | 21  | CSE    |

**SQL Equivalent:** `SELECT * FROM STUDENT WHERE Branch = 'CSE';`

---

### Example 2: Students older than 21

**RA Expression:**
```
σ Age > 21 (STUDENT)
```

**Execution:**
```
Row 101 (Raju,  21) → 21 > 21? NO  ❌
Row 102 (Priya, 22) → 22 > 21? YES ✅
Row 103 (Arjun, 20) → 20 > 21? NO  ❌
Row 104 (Meena, 23) → 23 > 21? YES ✅
Row 105 (Vijay, 21) → 21 > 21? NO  ❌
```

**Result:**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 102    | Priya | 22  | ECE    |
| 104    | Meena | 23  | IT     |

**SQL Equivalent:** `SELECT * FROM STUDENT WHERE Age > 21;`

---

### Example 3: CSE students who are exactly 21 years old

**RA Expression:**
```
σ Branch='CSE' ∧ Age=21 (STUDENT)
```

**Note:** `∧` = AND, `∨` = OR, `¬` = NOT

**Execution:**
```
Row 101 (Raju,  CSE, 21) → CSE? YES, Age=21? YES → YES ✅
Row 102 (Priya, ECE, 22) → CSE? NO              → NO  ❌
Row 103 (Arjun, CSE, 20) → CSE? YES, Age=21? NO → NO  ❌
Row 104 (Meena, IT,  23) → CSE? NO              → NO  ❌
Row 105 (Vijay, CSE, 21) → CSE? YES, Age=21? YES → YES ✅
```

**Result:**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 105    | Vijay | 21  | CSE    |

**SQL Equivalent:** `SELECT * FROM STUDENT WHERE Branch = 'CSE' AND Age = 21;`

---

## 📌 All Comparison Operators in Select Conditions

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equal to | `Branch = 'CSE'` |
| `≠` or `<>` | Not equal to | `Branch ≠ 'CSE'` |
| `>` | Greater than | `Age > 21` |
| `<` | Less than | `Age < 21` |
| `≥` | Greater than or equal | `Age ≥ 21` |
| `≤` | Less than or equal | `Credits ≤ 3` |
| `∧` | AND | `Branch='CSE' ∧ Age=21` |
| `∨` | OR | `Branch='CSE' ∨ Branch='IT'` |
| `¬` | NOT | `¬(Branch='CSE')` |

---

## 📌 More Select Examples

```
σ Credits = 4 (COURSE)
→ DBMS (C001) and OS (C002)
→ Software Eng. (3 credits) is excluded

σ Branch='CSE' ∨ Branch='IT' (STUDENT)
→ All CSE students (101, 103, 105) + IT student (104)

σ Age ≥ 21 ∧ Age ≤ 22 (STUDENT)
→ Students aged 21 or 22: Raju(21), Priya(22), Vijay(21)

σ ¬(Branch='ECE') (STUDENT)
→ Everyone EXCEPT Priya (the ECE student): 101, 103, 104, 105
```

---

# 4. PROJECT Operation — π (Pi)

## 🔍 What is Project?

The **Project operation (π)** selects specific **columns (attributes)** from a relation, discarding all other columns. It is a **vertical operation** — it cuts the table vertically.

```
π attribute1, attribute2, ... (Relation)
```

> 📖 **Dr. Chopra:** "While Select cuts horizontally (rows), Project cuts vertically (columns). Together, they give you precise control over which part of the table you see — Select restricts the rows, Project restricts the columns."

**Key facts:**
- Input: One relation
- Output: A new relation with **only the specified columns**
- **Automatically removes duplicate rows** (because duplicate removal is part of set semantics)
- The number of rows can decrease (due to duplicate removal) or stay the same

---

## 📌 Basic Project Examples

### Example 1: Get only Names of all students

**RA Expression:**
```
π Name (STUDENT)
```

**Execution:**
```
Take the STUDENT table → keep only the Name column:
```

| Name  |
|-------|
| Raju  |
| Priya |
| Arjun |
| Meena |
| Vijay |

**SQL Equivalent:** `SELECT Name FROM STUDENT;`

---

### Example 2: Get Name and Branch columns

**RA Expression:**
```
π Name, Branch (STUDENT)
```

**Result:**

| Name  | Branch |
|-------|--------|
| Raju  | CSE    |
| Priya | ECE    |
| Arjun | CSE    |
| Meena | IT     |
| Vijay | CSE    |

**SQL Equivalent:** `SELECT Name, Branch FROM STUDENT;`

---

### Example 3: Get all CourseIDs from ENROLL (Duplicate Removal!)

**RA Expression:**
```
π CourseID (ENROLL)
```

**ENROLL has:**
```
RollNo | CourseID
101    | C001    ← C001 appears
101    | C002
102    | C001    ← C001 appears AGAIN
103    | C003
```

**After π CourseID — duplicates removed:**

| CourseID |
|----------|
| C001     |
| C002     |
| C003     |

Only 3 distinct CourseIDs appear, even though C001 appeared twice in ENROLL.

**SQL Equivalent:** `SELECT DISTINCT CourseID FROM ENROLL;`

> ⚠️ Notice: SQL uses `SELECT CourseID` (keeps duplicates) or `SELECT DISTINCT CourseID` (removes duplicates). RA always removes duplicates — it's always like `DISTINCT`.

---

### Example 4: Get CourseID and Semester from ENROLL

**RA Expression:**
```
π CourseID, Semester (ENROLL)
```

**Result:**

| CourseID | Semester |
|----------|----------|
| C001     | 4        |
| C002     | 4        |
| C003     | 4        |

Only 3 rows! The (C001, 4) combination appeared twice in ENROLL (for RollNo 101 and 102) — duplicates are removed by π.

---

# 5. Combining Select and Project

## 🔍 Nesting Operations

RA operations can be **composed/nested** — the output of one becomes the input of another. This is how complex queries are built.

**Evaluation order: innermost → outermost**

```
π Name ( σ Branch='CSE' (STUDENT) )
         ↑ evaluated first ↑
↑ evaluated second ↑
```

---

## 📌 Step-by-Step Combined Examples

### Q1: Get NAMES of all CSE students

**Step 1:** Filter rows — get only CSE students
```
σ Branch='CSE' (STUDENT)
```
Intermediate result:

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 103    | Arjun | 20  | CSE    |
| 105    | Vijay | 21  | CSE    |

**Step 2:** Project — keep only Name column
```
π Name ( σ Branch='CSE' (STUDENT) )
```
**Final result:**

| Name  |
|-------|
| Raju  |
| Arjun |
| Vijay |

**SQL Equivalent:** `SELECT Name FROM STUDENT WHERE Branch = 'CSE';`

---

### Q2: Get Roll Numbers of students older than 21

**RA:**
```
π RollNo ( σ Age > 21 (STUDENT) )
```
**Step 1:** `σ Age > 21 (STUDENT)` → Priya(102), Meena(104)
**Step 2:** `π RollNo` → keep only RollNo column

**Result:**

| RollNo |
|--------|
| 102    |
| 104    |

**SQL:** `SELECT RollNo FROM STUDENT WHERE Age > 21;`

---

### Q3: Get Names and Branch of students aged exactly 21

**RA:**
```
π Name, Branch ( σ Age = 21 (STUDENT) )
```
**Step 1:** `σ Age = 21` → Raju(101, CSE), Vijay(105, CSE)
**Step 2:** `π Name, Branch` → keep Name and Branch

**Result:**

| Name  | Branch |
|-------|--------|
| Raju  | CSE    |
| Vijay | CSE    |

**SQL:** `SELECT Name, Branch FROM STUDENT WHERE Age = 21;`

---

### Q4: Get Course Names of courses having 4 credits

**RA:**
```
π CourseName ( σ Credits = 4 (COURSE) )
```
**Step 1:** Filter COURSE where Credits=4 → DBMS(C001), OS(C002)
**Step 2:** Project CourseName

**Result:**

| CourseName |
|------------|
| DBMS       |
| OS         |

**SQL:** `SELECT CourseName FROM COURSE WHERE Credits = 4;`

---

### Q5: Get Roll Numbers of students from CSE branch who are NOT 21

**RA:**
```
π RollNo ( σ Branch='CSE' ∧ Age ≠ 21 (STUDENT) )
```
**Step 1:** CSE students: 101(21), 103(20), 105(21)
           Filter Age ≠ 21: only 103(Arjun, 20) passes
**Step 2:** Project RollNo

**Result:**

| RollNo |
|--------|
| 103    |

**SQL:** `SELECT RollNo FROM STUDENT WHERE Branch = 'CSE' AND Age != 21;`

---

# 6. UNION Operation — ∪

## 🔍 What is Union?

The **Union operation (∪)** combines all tuples (rows) from **two relations** and removes duplicates from the result.

```
R ∪ S
```

**Key facts:**
- Input: Two relations (must be union-compatible)
- Output: All rows from R + all rows from S, with duplicates removed
- Order of rows in output is not guaranteed
- Like SQL `UNION` (which also removes duplicates; `UNION ALL` keeps duplicates)

---

## 📌 Building Sets for Union Examples

**Create two subsets from STUDENT:**
```
CSE_Students = σ Branch='CSE' (STUDENT)
IT_Students  = σ Branch='IT'  (STUDENT)
```

| CSE_Students | | IT_Students |
|---|---|---|
| 101, Raju,  21, CSE | | 104, Meena, 23, IT |
| 103, Arjun, 20, CSE | | |
| 105, Vijay, 21, CSE | | |

---

### Example 1: CSE and IT students together

**RA:**
```
σ Branch='CSE' (STUDENT) ∪ σ Branch='IT' (STUDENT)
```

**Result (union of above two sets):**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 103    | Arjun | 20  | CSE    |
| 105    | Vijay | 21  | CSE    |
| 104    | Meena | 23  | IT     |

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT WHERE Branch = 'CSE'
UNION
SELECT * FROM STUDENT WHERE Branch = 'IT';
```

---

### Example 2: Students aged 21 OR in CSE (Overlapping union)

```
A = σ Age=21 (STUDENT)      → {Raju(101), Vijay(105)}
B = σ Branch='CSE' (STUDENT) → {Raju(101), Arjun(103), Vijay(105)}

A ∪ B → {Raju, Arjun, Vijay}   (Raju and Vijay appear in both, but result has no duplicates)
```

**Result:**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 105    | Vijay | 21  | CSE    |
| 103    | Arjun | 20  | CSE    |

> An equivalent (shorter) RA for this:
> `σ Age=21 ∨ Branch='CSE' (STUDENT)` — same result, different approach.

---

### Example 3: Using Union with CourseIDs

```
Courses_with_4_credits = π CourseID (σ Credits=4 (COURSE))  → {C001, C002}
Courses_in_Sem4        = π CourseID (σ Semester=4 (ENROLL))  → {C001, C002, C003}

Union → {C001, C002, C003}
```

---

# 7. INTERSECTION Operation — ∩

## 🔍 What is Intersection?

The **Intersection operation (∩)** returns only those tuples that are present in **BOTH** relation R and relation S.

```
R ∩ S
```

**Key facts:**
- Input: Two union-compatible relations
- Output: Only rows that exist in BOTH R and S
- Like SQL `INTERSECT`

---

## 📌 Intersection Examples

### Example 1: Students enrolled in BOTH C001 and C002

**Step 1:** Find students enrolled in C001:
```
Students_C001 = π RollNo (σ CourseID='C001' (ENROLL)) → {101, 102}
```
| RollNo |
|--------|
| 101    |
| 102    |

**Step 2:** Find students enrolled in C002:
```
Students_C002 = π RollNo (σ CourseID='C002' (ENROLL)) → {101}
```
| RollNo |
|--------|
| 101    |

**Step 3:** Intersection:
```
Students_C001 ∩ Students_C002 = {101}
```
**Result:**

| RollNo |
|--------|
| 101    |

→ Only Raju (101) is enrolled in BOTH DBMS and OS.

**SQL Equivalent:**
```sql
SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
INTERSECT
SELECT RollNo FROM ENROLL WHERE CourseID = 'C002';
```

---

### Example 2: 4-credit courses that are enrolled in by students

```
Four_Credit_Courses = π CourseID (σ Credits=4 (COURSE)) → {C001, C002}
Enrolled_Courses    = π CourseID (ENROLL)                → {C001, C002, C003}

Four_Credit_Courses ∩ Enrolled_Courses = {C001, C002}
```

→ Both 4-credit courses (DBMS and OS) have at least one student enrolled.

---

### Example 3: CSE students who are also 21 years old

```
CSE_Students    = π RollNo (σ Branch='CSE' (STUDENT))   → {101, 103, 105}
Age21_Students  = π RollNo (σ Age=21 (STUDENT))          → {101, 105}

CSE_Students ∩ Age21_Students = {101, 105}
```
→ Raju and Vijay are both CSE AND 21 years old.

---

# 8. DIFFERENCE Operation — −

## 🔍 What is Difference?

The **Difference operation (R − S)** returns all tuples that are in **R but NOT in S**.

```
R − S
```

**Key facts:**
- Input: Two union-compatible relations
- Output: Rows in R that do NOT appear in S
- **Order matters:** R − S ≠ S − R (they give different results!)
- Like SQL `EXCEPT` (or `MINUS` in Oracle)

---

## 📌 Difference Examples

### Example 1: Students NOT enrolled in any course

**Step 1:** Get all student Roll Numbers:
```
All_Students = π RollNo (STUDENT) → {101, 102, 103, 104, 105}
```

**Step 2:** Get Roll Numbers of enrolled students:
```
Enrolled_Students = π RollNo (ENROLL) → {101, 102, 103}
```

**Step 3:** Difference:
```
All_Students − Enrolled_Students = {104, 105}
```
**Result:**

| RollNo |
|--------|
| 104    |
| 105    |

→ Meena (104) and Vijay (105) are not enrolled in any course.

**SQL Equivalent:**
```sql
SELECT RollNo FROM STUDENT
EXCEPT
SELECT RollNo FROM ENROLL;
```
Or using NOT IN:
```sql
SELECT RollNo FROM STUDENT
WHERE RollNo NOT IN (SELECT RollNo FROM ENROLL);
```

---

### Example 2: Students enrolled in C001 but NOT in C002

**Step 1:**
```
Students_C001 = π RollNo (σ CourseID='C001' (ENROLL)) → {101, 102}
Students_C002 = π RollNo (σ CourseID='C002' (ENROLL)) → {101}
```

**Step 2:** Difference:
```
Students_C001 − Students_C002 = {102}
```
**Result:**

| RollNo |
|--------|
| 102    |

→ Only Priya (102) took DBMS (C001) but NOT OS (C002).

**SQL:**
```sql
SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
EXCEPT
SELECT RollNo FROM ENROLL WHERE CourseID = 'C002';
```

---

### Example 3: Courses that have NO student enrolled

**Step 1:**
```
All_Courses      = π CourseID (COURSE)  → {C001, C002, C003}
Enrolled_Courses = π CourseID (ENROLL)  → {C001, C002, C003}
```

**Step 2:**
```
All_Courses − Enrolled_Courses = {} (empty set)
```
→ All 3 courses have at least one enrolled student. No empty courses.

---

### Example 4: CSE students NOT aged 21

```
CSE_Students     = π RollNo (σ Branch='CSE' (STUDENT))  → {101, 103, 105}
Students_Aged_21 = π RollNo (σ Age=21 (STUDENT))         → {101, 105}

CSE_Students − Students_Aged_21 = {103}
```
→ Only Arjun (103) is CSE and NOT 21.

---

### ⚠️ Difference is NOT Commutative

```
R − S ≠ S − R     (in general)

Students_C001 − Students_C002 = {102}   (in C001 but not C002)
Students_C002 − Students_C001 = {}      (everyone in C002 is also in C001)
Completely different results!
```

---

# 9. Union-Compatibility — The Critical Requirement

## 🔍 Why Does This Matter?

For **Union (∪), Intersection (∩), and Difference (−)** to work, the two relations must be **Union-Compatible**. Without this, these operations are **undefined and cannot be applied**.

---

## 📌 What is Union-Compatibility?

Two relations R and S are **union-compatible** if and only if:

1. **Same number of attributes (columns)**
   - R has 4 columns, S must also have 4 columns
   
2. **Corresponding attributes have compatible domains (data types)**
   - R's 1st column is INT → S's 1st column must also be INT (or compatible numeric type)
   - R's 2nd column is VARCHAR → S's 2nd column must also be string-type

> **Note:** The **attribute names don't need to match** — only the number and types!

---

## 📌 Examples of Union-Compatible vs Not

**COMPATIBLE — Same structure:**
```
CSE_STUDENT (RollNo:INT, Name:VARCHAR, Age:INT, Branch:VARCHAR)
IT_STUDENT  (RollNo:INT, Name:VARCHAR, Age:INT, Branch:VARCHAR)
→ Same structure → UNION, INTERSECT, DIFFERENCE all valid ✅
```

**NOT COMPATIBLE — Different number of columns:**
```
STUDENT  (RollNo, Name, Age, Branch)        → 4 columns
ENROLL   (RollNo, CourseID, Semester)       → 3 columns
→ Different column count → UNION invalid ❌
```

**NOT COMPATIBLE — Different types in same position:**
```
R (RollNo:INT,  Name:VARCHAR)
S (Name:VARCHAR, Age:INT)
→ 1st columns are INT vs VARCHAR → Not compatible ❌
```

**Compatible after Projection (making them compatible):**
```
We want to union Roll Numbers from STUDENT and ENROLL.
Both have RollNo but also other columns.

Solution: Project first!
π RollNo (STUDENT) → (RollNo:INT)  — 1 column
π RollNo (ENROLL)  → (RollNo:INT)  — 1 column
Now both are (RollNo:INT) → Union-Compatible ✅

π RollNo (STUDENT) ∪ π RollNo (ENROLL)  — valid!
```

---

# 10. Master Comparison Table

## 📌 All 5 Operations at a Glance

| Feature | σ (Select) | π (Project) | ∪ (Union) | ∩ (Intersection) | − (Difference) |
|---------|-----------|------------|----------|-----------------|----------------|
| **Symbol** | σ (sigma) | π (pi) | ∪ | ∩ | − |
| **Number of inputs** | 1 relation | 1 relation | 2 relations | 2 relations | 2 relations |
| **What it selects** | Rows (tuples) | Columns (attributes) | All rows from both | Common rows only | Rows in R not in S |
| **Direction** | Horizontal cut | Vertical cut | Combination | Narrowing | Subtraction |
| **Union-compatible required?** | No | No | YES | YES | YES |
| **Duplicates** | Already unique (sets) | Removed automatically | Removed | Removed | N/A |
| **SQL equivalent** | WHERE | SELECT col_list | UNION | INTERSECT | EXCEPT / MINUS |
| **Commutative?** | N/A | N/A | YES (R∪S = S∪R) | YES (R∩S = S∩R) | NO (R−S ≠ S−R) |

---

## 📌 Memory Mnemonics

```
σ = Select = SIGMA = Same structure, Selects rows
π = Project = PI = Picks columns

σ filters ROWS → like a net catching fish (some pass, like rows)
π filters COLS → like slicing bread vertically (keep some slices)

∪ UNION → everyone is invited (all rows, no duplicates)
∩ INTERSECT → only people ALL groups agree on (common only)
− DIFFERENCE → "R not S" → who's in R that isn't in S?
```

---

# 11. RA Expression Writing Guide

## 🔍 How to Translate English Questions to RA

**Step-by-step approach:**

```
Step 1: Identify WHICH TABLE(S) the data comes from
Step 2: Identify CONDITIONS that filter rows → use σ
Step 3: Identify WHICH COLUMNS you need → use π
Step 4: If combining two results → use ∪, ∩, or −
Step 5: Compose: innermost operation → outermost
```

---

## 📌 Translation Examples

### "Get all students from CSE branch"
```
Which table? STUDENT
Filter: Branch='CSE' → σ
Which columns? All → no π needed

RA: σ Branch='CSE' (STUDENT)
```

### "Get names of students from CSE"
```
Which table? STUDENT
Filter: Branch='CSE' → σ
Which columns? Only Name → π

RA: π Name ( σ Branch='CSE' (STUDENT) )
```

### "Get names of students who are 21 years old OR from IT branch"
```
Which table? STUDENT
Filter: Age=21 OR Branch='IT' → σ with ∨

RA: π Name ( σ Age=21 ∨ Branch='IT' (STUDENT) )
```

### "Get courses that have 4 credits but are NOT enrolled by anyone"
```
Which tables? COURSE, ENROLL
4-credit courses: π CourseID (σ Credits=4 (COURSE))
Enrolled courses: π CourseID (ENROLL)
NOT enrolled: Difference

RA: π CourseID (σ Credits=4 (COURSE))
    −
    π CourseID (ENROLL)
```

### "Get Roll Numbers of students in BOTH C001 AND C002"
```
Which table? ENROLL
In C001: π RollNo (σ CourseID='C001' (ENROLL))
In C002: π RollNo (σ CourseID='C002' (ENROLL))
BOTH: Intersection

RA: π RollNo (σ CourseID='C001' (ENROLL))
    ∩
    π RollNo (σ CourseID='C002' (ENROLL))
```

---

## 📌 Common Mistakes and How to Avoid Them

| Mistake | Wrong | Correct |
|---------|-------|---------|
| Applying Union to incompatible relations | `STUDENT ∪ COURSE` (different structure) | `π RollNo (STUDENT) ∪ π CourseID (COURSE)` — still wrong (different types), need same attributes |
| Forgetting π when only some columns needed | `σ Branch='CSE' (STUDENT)` (returns all columns) | `π Name (σ Branch='CSE' (STUDENT))` |
| Using − in wrong order | `Enrolled − All` (gives enrolled students not in All... empty) | `All − Enrolled` (gives students NOT enrolled) |
| Applying ∩ or − without ensuring union-compatibility | `STUDENT ∩ ENROLL` (different columns) | Project both first to get same columns, then ∩ |

---

# 12. Full Solved Practice Problems

**Using the STUDENT, COURSE, ENROLL tables defined earlier.**

---

## ✅ Level 1 — Easy

---

### Problem 1: Get all attributes of students from IT branch

**English:** "Give me complete information about IT students."

**RA:**
```
σ Branch='IT' (STUDENT)
```

**Step-by-step:**
- Only condition: Branch='IT'
- Need all columns → no π
- Check each row: Only Meena(104) has Branch='IT'

**Result:**

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 104    | Meena | 23  | IT     |

**SQL:** `SELECT * FROM STUDENT WHERE Branch = 'IT';`

---

### Problem 2: Get only Name and Age of ALL students

**RA:**
```
π Name, Age (STUDENT)
```

**Step-by-step:**
- No row filter → no σ
- Keep only Name and Age columns

**Result:**

| Name  | Age |
|-------|-----|
| Raju  | 21  |
| Priya | 22  |
| Arjun | 20  |
| Meena | 23  |
| Vijay | 21  |

**SQL:** `SELECT Name, Age FROM STUDENT;`

---

### Problem 3: Get courses with 4 credits

**RA:**
```
σ Credits = 4 (COURSE)
```

**Execution:**
- C001 (DBMS, 4) → 4=4 YES ✅
- C002 (OS, 4) → 4=4 YES ✅
- C003 (Software Eng., 3) → 3=4 NO ❌

**Result:**

| CourseID | CourseName | Credits |
|----------|------------|---------|
| C001     | DBMS       | 4       |
| C002     | OS         | 4       |

**SQL:** `SELECT * FROM COURSE WHERE Credits = 4;`

---

### Problem 4: Get all Roll Numbers from ENROLL (no duplicates)

**RA:**
```
π RollNo (ENROLL)
```

**ENROLL has RollNo values:** 101, 101, 102, 103
**After projection (duplicates removed):** 101, 102, 103

**Result:**

| RollNo |
|--------|
| 101    |
| 102    |
| 103    |

**SQL:** `SELECT DISTINCT RollNo FROM ENROLL;`

---

## ✅ Level 2 — Medium

---

### Problem 5: Get names of students who are 21 years old AND from CSE

**RA:**
```
π Name ( σ Age=21 ∧ Branch='CSE' (STUDENT) )
```

**Step 1:** `σ Age=21 ∧ Branch='CSE'`

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 105    | Vijay | 21  | CSE    |

(Arjun is CSE but Age=20, not 21 → excluded)

**Step 2:** `π Name`

| Name  |
|-------|
| Raju  |
| Vijay |

**SQL:** `SELECT Name FROM STUDENT WHERE Age = 21 AND Branch = 'CSE';`

---

### Problem 6: Get Roll Numbers of students enrolled in course C001

**RA:**
```
π RollNo ( σ CourseID='C001' (ENROLL) )
```

**Step 1:** Filter ENROLL for C001:
- (101, C001, 4) ✅
- (101, C002, 4) ❌
- (102, C001, 4) ✅
- (103, C003, 4) ❌

**Step 2:** Project RollNo

**Result:**

| RollNo |
|--------|
| 101    |
| 102    |

**SQL:** `SELECT RollNo FROM ENROLL WHERE CourseID = 'C001';`

---

### Problem 7: Get names of students NOT enrolled in any course

**Strategy:** (All students) MINUS (Enrolled students) → gives non-enrolled Roll Numbers → get their Names

**RA (multi-step):**
```
Step 1: All RollNos
All_RollNos = π RollNo (STUDENT)              → {101, 102, 103, 104, 105}

Step 2: Enrolled RollNos
Enrolled_RollNos = π RollNo (ENROLL)          → {101, 102, 103}

Step 3: Not-enrolled RollNos (Difference)
Not_Enrolled = All_RollNos − Enrolled_RollNos  → {104, 105}
```

At this point we have RollNos {104, 105} but we need NAMES.

**For getting names, we need JOIN (Day 6 concept). But using what we have today:**

We know RollNo 104 = Meena, 105 = Vijay. We can express this differently:

**Alternative — using Select with OR (if we know the result):**
This is where the limitation of Day 5 operations shows — to get names from RollNos, we need JOIN. But we can write the final answer as:

```
Full RA (conceptual — includes join concept):
π Name ( (π RollNo (STUDENT) − π RollNo (ENROLL)) ⋈ STUDENT )
```

**But what the exam expects at this level:**
```
Not_Enrolled_RollNos = π RollNo (STUDENT) − π RollNo (ENROLL)
```
This gives us the Roll Numbers. Getting Names requires JOIN (Day 6).

**SQL:**
```sql
SELECT Name FROM STUDENT
WHERE RollNo NOT IN (SELECT RollNo FROM ENROLL);
```

**Result (Roll Numbers today, Names with JOIN tomorrow):**

| RollNo |     | Name  |
|--------|-----|-------|
| 104    | →   | Meena |
| 105    | →   | Vijay |

---

### Problem 8: Get names of students from EITHER CSE or IT

**Method 1 — Using Union:**
```
CSE_Names = π Name ( σ Branch='CSE' (STUDENT) )  → {Raju, Arjun, Vijay}
IT_Names  = π Name ( σ Branch='IT'  (STUDENT) )  → {Meena}

CSE_Names ∪ IT_Names
```

**Method 2 — Using OR in Select (simpler here):**
```
π Name ( σ Branch='CSE' ∨ Branch='IT' (STUDENT) )
```

**Result:**

| Name  |
|-------|
| Raju  |
| Arjun |
| Vijay |
| Meena |

**SQL:**
```sql
SELECT Name FROM STUDENT WHERE Branch = 'CSE'
UNION
SELECT Name FROM STUDENT WHERE Branch = 'IT';
-- OR: SELECT Name FROM STUDENT WHERE Branch IN ('CSE', 'IT');
```

---

## ✅ Level 3 — Hard / Exam-Level

---

### Problem 9: Get names of students enrolled in DBMS (C001)

**The challenge:** Names are in STUDENT, enrollment info is in ENROLL. Need to connect them.

This officially requires a **JOIN** (Day 6), but we can approximate using today's operations:

**Step 1:** Find RollNos enrolled in C001:
```
C001_RollNos = π RollNo ( σ CourseID='C001' (ENROLL) ) → {101, 102}
```

**Step 2:** From STUDENT, get rows where RollNo is in the above set:
```
(in RA, this is done via NATURAL JOIN or selection — covered fully in Day 6)
```

**Partial RA (today's tools):**
```
C001_RollNos = π RollNo ( σ CourseID='C001' (ENROLL) )
             → {101, 102}

We know: 101=Raju, 102=Priya
```

**Full RA (with join — preview):**
```
π Name ( STUDENT ⋈ (σ CourseID='C001' (ENROLL)) )
```

**SQL:**
```sql
SELECT s.Name
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo
WHERE e.CourseID = 'C001';
```

**Result:**

| Name  |
|-------|
| Raju  |
| Priya |

---

### Problem 10: Find Roll Numbers of students enrolled in C001 but NOT C002

**RA:**
```
In_C001     = π RollNo ( σ CourseID='C001' (ENROLL) )  → {101, 102}
In_C002     = π RollNo ( σ CourseID='C002' (ENROLL) )  → {101}

In_C001 − In_C002 = {102}
```

**Step-by-step trace:**

| Step | Operation | Result |
|------|-----------|--------|
| 1 | `σ CourseID='C001' (ENROLL)` | Rows: (101,C001,4), (102,C001,4) |
| 2 | `π RollNo` of step 1 | {101, 102} |
| 3 | `σ CourseID='C002' (ENROLL)` | Row: (101,C002,4) |
| 4 | `π RollNo` of step 3 | {101} |
| 5 | Step 2 − Step 4 | {101,102} − {101} = **{102}** |

**Result:**

| RollNo |
|--------|
| 102    |

→ Priya (102) took DBMS (C001) but NOT OS (C002).

**SQL:**
```sql
SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
EXCEPT
SELECT RollNo FROM ENROLL WHERE CourseID = 'C002';
```

---

## 📌 BONUS Problems — Extra Practice

---

### B1: Get names of students NOT from CSE

```
RA: π Name ( σ ¬(Branch='CSE') (STUDENT) )
OR: π Name ( σ Branch ≠ 'CSE' (STUDENT) )
```

**Non-CSE students:** Priya(ECE), Meena(IT)

| Name  |
|-------|
| Priya |
| Meena |

---

### B2: How many unique courses are students enrolled in?

**RA gives us the set:**
```
π CourseID (ENROLL) → {C001, C002, C003}
```
The COUNT of this set = 3 (Counting is aggregate, beyond basic RA, but done in SQL as `COUNT(DISTINCT CourseID)`)

---

### B3: Students enrolled in C003 (Software Engineering)

```
π RollNo ( σ CourseID='C003' (ENROLL) ) → {103}
```

→ Only Arjun (103) enrolled in Software Engineering.

---

### B4: Get Branch and Age of CSE students who are NOT 21

```
π Branch, Age ( σ Branch='CSE' ∧ Age ≠ 21 (STUDENT) )
```

**CSE students:** Raju(21), Arjun(20), Vijay(21)
**CSE AND Age≠21:** Arjun(20)

| Branch | Age |
|--------|-----|
| CSE    | 20  |

---

# 📌 QUICK REVISION CHEAT SHEET

```
╔══════════════════════════════════════════════════════════════════╗
║                      DAY 5 CHEAT SHEET                          ║
╠══════════════════════════════════════════════════════════════════╣
║  RELATIONAL ALGEBRA — Core Idea                                  ║
║  → Procedural query language (HOW to get data)                  ║
║  → Every operation takes relation(s), outputs a relation         ║
║  → Foundation of SQL                                            ║
╠══════════════════════════════════════════════════════════════════╣
║  σ (SIGMA) = SELECT = Filter ROWS                               ║
║  Syntax:  σ condition (Relation)                                ║
║  Example: σ Branch='CSE' (STUDENT)                              ║
║  SQL:     WHERE clause                                           ║
╠══════════════════════════════════════════════════════════════════╣
║  π (PI) = PROJECT = Filter COLUMNS                              ║
║  Syntax:  π col1, col2 (Relation)                               ║
║  Example: π Name, Age (STUDENT)                                 ║
║  SQL:     SELECT col1, col2 (always DISTINCT in RA)             ║
╠══════════════════════════════════════════════════════════════════╣
║  COMBINING: π col ( σ condition (Relation) )                    ║
║  → Evaluate inside-out: σ first, then π                         ║
╠══════════════════════════════════════════════════════════════════╣
║  SET OPERATIONS (need union-compatible relations):               ║
║  R ∪ S   → All rows from R AND S (no duplicates) = UNION        ║
║  R ∩ S   → Only rows in BOTH R and S = INTERSECT               ║
║  R − S   → Rows in R but NOT in S = EXCEPT/MINUS               ║
║  ⚠️  R − S ≠ S − R  (Difference is NOT commutative!)           ║
╠══════════════════════════════════════════════════════════════════╣
║  UNION-COMPATIBLE = Same number of cols + compatible types      ║
║  (attribute names don't need to match — only types matter)      ║
╠══════════════════════════════════════════════════════════════════╣
║  LOGICAL OPERATORS in σ conditions:                             ║
║  ∧ = AND   ∨ = OR   ¬ = NOT                                     ║
╠══════════════════════════════════════════════════════════════════╣
║  SAMPLE DATABASE (memorize for exams):                          ║
║  STUDENT: 5 rows (101-105), CSE(3), ECE(1), IT(1)              ║
║  COURSE:  3 rows (C001-C003), 2 have 4 credits                  ║
║  ENROLL:  4 rows (101→C001,C002; 102→C001; 103→C003)           ║
║  NOT enrolled: 104(Meena), 105(Vijay)                           ║
╚══════════════════════════════════════════════════════════════════╝
```

---

*Notes inspired by Dr. Rajiv Chopra's "Database Management Systems" — Oxford University Press*
*Enhanced with full trace tables, SQL equivalents, and exam-level solved problems for BCA Sem 4*
