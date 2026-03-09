# 📘 DAY 6 — FULL DETAILED NOTES
## Relational Algebra: Join, Division & Outer Joins
### Subject: DBMS | Inspiration: Dr. Rajiv Chopra's *"Database Management Systems"*

---

> 💡 **Mindset for today:** Today's operations — especially **Join** — are the heart of relational databases. Every meaningful real-world query connects multiple tables. Master Joins and you master real-world SQL. Division is the secret weapon for "find everything that matches all" problems.

---

# 🗂️ TABLE OF CONTENTS

1. [Quick Recap — Day 5 Operations](#1-quick-recap--day-5-operations)
2. [The Sample Database](#2-the-sample-database)
3. [Cartesian Product — ×](#3-cartesian-product--)
4. [Theta Join — ⋈θ](#4-theta-join--θ)
5. [Equi-Join](#5-equi-join)
6. [Natural Join — ⋈](#6-natural-join--)
7. [Theta vs Equi vs Natural Join — Comparison](#7-theta-vs-equi-vs-natural-join--comparison)
8. [Division Operation — ÷](#8-division-operation--)
9. [Left Outer Join — ⟕](#9-left-outer-join--)
10. [Right Outer Join — ⟖](#10-right-outer-join--)
11. [Full Outer Join — ⟗](#11-full-outer-join--)
12. [Inner Join vs Outer Joins — Comparison](#12-inner-join-vs-outer-joins--comparison)
13. [Outer Union](#13-outer-union)
14. [Complete RA Operation Master Summary](#14-complete-ra-operation-master-summary)
15. [Complex Multi-Step RA Query Building](#15-complex-multi-step-ra-query-building)
16. [Full Solved Practice Problems](#16-full-solved-practice-problems)

---

# 1. Quick Recap — Day 5 Operations

Before going into today's advanced operations, quickly recall what you know:

```
From Day 5:
σ (Select)      → filter ROWS        → SQL: WHERE
π (Project)     → filter COLUMNS     → SQL: SELECT col_list
∪ (Union)       → all rows, no dups  → SQL: UNION
∩ (Intersection)→ common rows only   → SQL: INTERSECT
− (Difference)  → rows in R not S    → SQL: EXCEPT

Today adds:
× (Cartesian)   → all combinations   → SQL: FROM R, S (cross join)
⋈θ (Theta Join) → cross product + condition
⋈  (Natural)    → match on common columns, remove dups → SQL: NATURAL JOIN
÷  (Division)   → who does ALL of... → SQL: complex correlated subquery
⟕  (Left Outer) → keep all left, NULL right
⟖  (Right Outer)→ keep all right, NULL left
⟗  (Full Outer) → keep all from both sides
```

---

# 2. The Sample Database

**We use these 3 tables throughout — slightly trimmed from Day 5 for clarity in join examples.**

---

## STUDENT Table

| RollNo | Name  | Age | Branch |
|--------|-------|-----|--------|
| 101    | Raju  | 21  | CSE    |
| 102    | Priya | 22  | ECE    |
| 103    | Arjun | 20  | CSE    |

**Key facts:**
- 3 students (we trim Meena/Vijay for cleaner join tables)
- Primary Key: `RollNo`

---

## ENROLL Table

| RollNo | CourseID | Semester |
|--------|----------|----------|
| 101    | C001     | 4        |
| 101    | C002     | 4        |
| 102    | C001     | 4        |

**Key facts:**
- 3 enrollment records
- **Arjun (103) has NO enrollments** → he shows NULL in outer joins
- Primary Key: `(RollNo, CourseID)`

---

## COURSE Table

| CourseID | CourseName    | Credits |
|----------|---------------|---------|
| C001     | DBMS          | 4       |
| C002     | OS            | 4       |
| C003     | Software Eng. | 3       |

**Key facts:**
- 3 courses
- **C003 has NO enrollments** → it shows NULL in right/full outer joins
- Primary Key: `CourseID`

---

# 3. Cartesian Product — ×

## 🔍 What is Cartesian Product?

The **Cartesian Product (×)** combines **every row** from relation R with **every row** from relation S. The result has:
- **Rows:** |R| × |S| (multiply the row counts)
- **Columns:** All columns from R + all columns from S (concatenated)

```
R × S
```

> 📖 **Dr. Chopra:** "The Cartesian Product is mathematically defined as the set of all ordered pairs (r, s) where r ∈ R and s ∈ S. In practice, it produces a massive, mostly meaningless table. Its value comes when you follow it with a Select operation to filter meaningful combinations — this combination is exactly what a Join does."

---

## 📌 Cartesian Product Example

**STUDENT × ENROLL**

```
STUDENT has 3 rows, ENROLL has 3 rows → Result has 3 × 3 = 9 rows
```

Full Cartesian Product:

| S.RollNo | S.Name | S.Age | S.Branch | E.RollNo | E.CourseID | E.Semester |
|----------|--------|-------|----------|----------|------------|------------|
| 101      | Raju   | 21    | CSE      | 101      | C001       | 4          |
| 101      | Raju   | 21    | CSE      | 101      | C002       | 4          |
| 101      | Raju   | 21    | CSE      | 102      | C001       | 4          |
| 102      | Priya  | 22    | ECE      | 101      | C001       | 4          |
| 102      | Priya  | 22    | ECE      | 101      | C002       | 4          |
| 102      | Priya  | 22    | ECE      | 102      | C001       | 4          |
| 103      | Arjun  | 20    | CSE      | 101      | C001       | 4          |
| 103      | Arjun  | 20    | CSE      | 101      | C002       | 4          |
| 103      | Arjun  | 20    | CSE      | 102      | C001       | 4          |

**See the problem?**
- Row 4: Priya (102) paired with Raju's enrollment (101, C001) → **meaningless!**
- Row 7: Arjun (103) paired with Raju's enrollment (101, C001) → **meaningless!**
- Only rows where S.RollNo = E.RollNo are meaningful (rows 1, 2, 6)

**That's why × is always followed by σ to filter the meaningful combinations → forming a Join.**

---

## 📌 Joint = Cartesian Product + Select

```
STUDENT × ENROLL → 9 rows (all combos)

σ STUDENT.RollNo = ENROLL.RollNo (STUDENT × ENROLL)
→ Keep only rows where RollNos match
→ 3 meaningful rows remain
```

This combination is the definition of a **Theta Join**.

**SQL Equivalent of Cartesian Product:**
```sql
-- Cartesian product (cross join):
SELECT * FROM STUDENT, ENROLL;   -- implicit cross join
-- OR
SELECT * FROM STUDENT CROSS JOIN ENROLL;
-- Produces 9 rows — all combinations
```

---

# 4. Theta Join — ⋈θ

## 🔍 What is Theta Join?

A **Theta Join** is a **Cartesian Product filtered by a condition** (the "theta" condition).

```
R ⋈θ S  =  σ θ (R × S)

Where θ (theta) is any comparison condition:
=, ≠, <, >, ≤, ≥
```

> It is the most **general form** of join — any condition can be used.

---

## 📌 Theta Join Example 1 — Matching on RollNo (Equality)

**RA:**
```
STUDENT ⋈ STUDENT.RollNo = ENROLL.RollNo ENROLL
```

**Execution — Filter the 9-row Cartesian Product:**
```
Keep only rows where S.RollNo = E.RollNo:

Row 1: S.RollNo=101, E.RollNo=101 → MATCH ✅
Row 2: S.RollNo=101, E.RollNo=101 → MATCH ✅
Row 3: S.RollNo=101, E.RollNo=102 → NO ❌
Row 4: S.RollNo=102, E.RollNo=101 → NO ❌
Row 5: S.RollNo=102, E.RollNo=101 → NO ❌
Row 6: S.RollNo=102, E.RollNo=102 → MATCH ✅
Row 7: S.RollNo=103, E.RollNo=101 → NO ❌
Row 8: S.RollNo=103, E.RollNo=101 → NO ❌
Row 9: S.RollNo=103, E.RollNo=102 → NO ❌
```

**Result (3 rows, ALL columns from BOTH tables — note: RollNo appears TWICE):**

| S.RollNo | S.Name | S.Age | S.Branch | E.RollNo | E.CourseID | E.Semester |
|----------|--------|-------|----------|----------|------------|------------|
| 101      | Raju   | 21    | CSE      | 101      | C001       | 4          |
| 101      | Raju   | 21    | CSE      | 101      | C002       | 4          |
| 102      | Priya  | 22    | ECE      | 102      | C001       | 4          |

**Notice:** RollNo appears **twice** (S.RollNo and E.RollNo) — this is the key difference from Natural Join.

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT S, ENROLL E
WHERE S.RollNo = E.RollNo;
-- OR (more modern syntax):
SELECT * FROM STUDENT S JOIN ENROLL E ON S.RollNo = E.RollNo;
```

---

## 📌 Theta Join Example 2 — Non-Equality Condition

Theta Join can use ANY comparison — here's one with >:

```
Find student-course pairs where student's age > 21
STUDENT ⋈ STUDENT.Age > 21 COURSE
```

This would join every student with every course and keep only those student rows where Age > 21. (Raju=21 excluded, Priya=22 included for all 3 courses, Arjun=20 excluded)

---

# 5. Equi-Join

## 🔍 What is Equi-Join?

An **Equi-Join** is a special case of Theta Join where the **condition uses only equality (=)**.

```
R ⋈ R.A = S.B S
```

- **Produces duplicate attribute column** (the joined attribute appears twice — once from each table)
- The most common type of join in practice (but Natural Join cleans it up)

**From the Theta Join example above:**
```
STUDENT ⋈ STUDENT.RollNo = ENROLL.RollNo ENROLL
```
This IS an Equi-Join. The result has RollNo appearing twice (S.RollNo and E.RollNo).

**SQL Equivalent:**
```sql
SELECT * FROM STUDENT S
JOIN ENROLL E ON S.RollNo = E.RollNo;
-- RollNo appears in both tables' columns → duplicated
```

---

# 6. Natural Join — ⋈

## 🔍 What is Natural Join?

**Natural Join** is an Equi-Join that **automatically:**
1. Finds **common attribute names** between the two relations
2. Joins on **ALL** common attributes (using equality)
3. **Removes duplicate columns** (keeps only one copy of each common attribute)

```
R ⋈ S
(no condition specified — it's inferred)
```

> 📖 **Dr. Chopra:** "Natural Join is the most elegant and clean form of join. It handles the matching and deduplication automatically. In most exam questions about 'Find X from relation A and relation B', Natural Join is the intended operation."

---

## 📌 Natural Join Example 1 — STUDENT ⋈ ENROLL

**Common attribute:** `RollNo` (appears in both STUDENT and ENROLL)

**RA:**
```
STUDENT ⋈ ENROLL
```

**Execution:**
1. Match rows where `STUDENT.RollNo = ENROLL.RollNo`
2. Keep only ONE RollNo column (not two)

**Step 1 — Match:**  
- Raju (101) matches ENROLL rows (101, C001) and (101, C002) → 2 combined rows
- Priya (102) matches ENROLL row (102, C001) → 1 combined row
- Arjun (103) has NO match in ENROLL → **dropped** (this is the key — inner join!)

**Result:**

| RollNo | Name  | Age | Branch | CourseID | Semester |
|--------|-------|-----|--------|----------|----------|
| 101    | Raju  | 21  | CSE    | C001     | 4        |
| 101    | Raju  | 21  | CSE    | C002     | 4        |
| 102    | Priya | 22  | ECE    | C001     | 4        |

**Notice:**
- Only 6 columns (not 7) — RollNo appears only once (Natural Join combines them)
- Arjun (103) is gone — he has no enrollment, so no match → dropped
- This is also called an **INNER JOIN** — only matched rows appear

**SQL Equivalent:**
```sql
-- Natural Join:
SELECT * FROM STUDENT NATURAL JOIN ENROLL;

-- OR explicit inner join:
SELECT s.RollNo, s.Name, s.Age, s.Branch, e.CourseID, e.Semester
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo;
```

---

## 📌 Natural Join Example 2 — ENROLL ⋈ COURSE

**Common attribute:** `CourseID`

**RA:**
```
ENROLL ⋈ COURSE
```

**Execution:**
- (101, C001) matches COURSE row (C001, DBMS, 4) → combined
- (101, C002) matches COURSE row (C002, OS, 4) → combined
- (102, C001) matches COURSE row (C001, DBMS, 4) → combined
- C003 (Software Eng.) has NO enrollment rows → **dropped**

**Result:**

| RollNo | CourseID | Semester | CourseName | Credits |
|--------|----------|----------|------------|---------|
| 101    | C001     | 4        | DBMS       | 4       |
| 101    | C002     | 4        | OS         | 4       |
| 102    | C001     | 4        | DBMS       | 4       |

---

## 📌 Natural Join Example 3 — Three-Table Chain Join

**"Get student names and course names for all enrollments"**

**RA:**
```
π Name, CourseName ( STUDENT ⋈ ENROLL ⋈ COURSE )
```

**Execution (left to right):**

**Step 1:** `STUDENT ⋈ ENROLL` (on RollNo)

| RollNo | Name  | Branch | CourseID | Semester |
|--------|-------|--------|----------|----------|
| 101    | Raju  | CSE    | C001     | 4        |
| 101    | Raju  | CSE    | C002     | 4        |
| 102    | Priya | ECE    | C001     | 4        |

**Step 2:** (Step 1 result) ⋈ COURSE (on CourseID)

| RollNo | Name  | Branch | CourseID | Semester | CourseName | Credits |
|--------|-------|--------|----------|----------|------------|---------|
| 101    | Raju  | CSE    | C001     | 4        | DBMS       | 4       |
| 101    | Raju  | CSE    | C002     | 4        | OS         | 4       |
| 102    | Priya | ECE    | C001     | 4        | DBMS       | 4       |

**Step 3:** `π Name, CourseName`

| Name  | CourseName |
|-------|------------|
| Raju  | DBMS       |
| Raju  | OS         |
| Priya | DBMS       |

**SQL:**
```sql
SELECT s.Name, c.CourseName
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo
JOIN COURSE c ON e.CourseID = c.CourseID;
```

---

# 7. Theta vs Equi vs Natural Join — Comparison

## 📌 Side-by-Side Comparison

| Feature | Theta Join | Equi-Join | Natural Join |
|---------|-----------|----------|--------------|
| **Condition** | Any: =, ≠, <, >, ≤, ≥ | Only = (equality) | Automatic = on all common columns |
| **Condition specified?** | Yes (explicitly written) | Yes (explicitly written) | No (inferred from common column names) |
| **Duplicate columns?** | Yes — all columns from both R and S | Yes — joined column appears twice | No — duplicates automatically removed |
| **Column count** | \|R columns\| + \|S columns\| | \|R columns\| + \|S columns\| | \|R columns\| + \|S columns\| - \|common cols\| |
| **Handles inequality?** | YES | NO | NO |
| **Most common in exams?** | Yes (for complex conditions) | Rarely alone | YES (most common exam type) |
| **SQL keyword** | JOIN ... ON (any condition) | JOIN ... ON (equality) | NATURAL JOIN |

---

## 📌 Visual Comparison on Same Example

**STUDENT joined with ENROLL on RollNo:**

**Theta Join result (7 columns — RollNo duplicated):**
```
S.RollNo | Name | Age | Branch | E.RollNo | CourseID | Semester
101      | Raju | 21  | CSE    | 101      | C001     | 4
101      | Raju | 21  | CSE    | 101      | C002     | 4
102      | Priya| 22  | ECE    | 102      | C001     | 4
```

**Natural Join result (6 columns — RollNo appears once):**
```
RollNo | Name  | Age | Branch | CourseID | Semester
101    | Raju  | 21  | CSE    | C001     | 4
101    | Raju  | 21  | CSE    | C002     | 4
102    | Priya | 22  | ECE    | C001     | 4
```

---

# 8. Division Operation — ÷

## 🔍 What is Division?

The **Division operation (R ÷ S)** finds all values in R that are **associated with ALL values in S**.

```
R ÷ S
```

**It answers the question:** "Find all X that are related to EVERY Y in S."

> 📖 **Dr. Chopra:** "Division is the most complex primitive operation in Relational Algebra. It corresponds to universal quantification — 'for all'. The typical exam question is: 'Find students enrolled in ALL courses.' This is exactly what Division solves."

---

## 📌 Formal Definition

Given:
- R with attributes (A, B)
- S with attribute (B)
- Result has attribute (A)

**R ÷ S returns all values of A such that for EVERY value b in S, the pair (A-value, b) exists in R.**

```
Visually:
R:                    S:               R ÷ S:
A  | B              B                 A
---+---             ---               ---
x  | 1              1                 x   ← x appears with BOTH 1 and 2
x  | 2              2
y  | 1              
z  | 1
z  | 2

x has pairs (x,1) and (x,2) → both values in S are covered → x included ✅
y only has (y,1) → (y,2) missing → y excluded ❌
z has (z,1) and (z,2) → both covered → z included ✅

Result: {x, z}
```

---

## 📌 Division Example 1 — Students Enrolled in ALL Listed Courses

**Question:** "Find Roll Numbers of students enrolled in ALL courses in the list {C001, C002}"

**Setup:**
```
ENROLL:                     ALL_COURSES:
RollNo | CourseID           CourseID
-------+---------           --------
101    | C001               C001
101    | C002               C002
102    | C001

ENROLL ÷ ALL_COURSES:
→ Find RollNos that appear with BOTH C001 AND C002 in ENROLL
```

**Checking each RollNo:**
```
RollNo 101:
  (101, C001) in ENROLL? YES ✅
  (101, C002) in ENROLL? YES ✅
  → 101 covers ALL courses in ALL_COURSES → 101 INCLUDED ✅

RollNo 102:
  (102, C001) in ENROLL? YES ✅
  (102, C002) in ENROLL? NO ❌
  → 102 does NOT cover all courses → 102 EXCLUDED ❌
```

**Result:**

| RollNo |
|--------|
| 101    |

→ Only Raju (101) is enrolled in **all** courses in the list {C001, C002}.

---

## 📌 Division Example 2 — All 3 Courses

**Question:** "Find students enrolled in ALL courses (all of C001, C002, C003)"

```
ALL_COURSES_3:
CourseID
--------
C001
C002
C003

ENROLL ÷ ALL_COURSES_3:

RollNo 101: has C001 ✅, C002 ✅, C003? ❌ → NOT included
RollNo 102: has C001 ✅, C002? ❌, C003? ❌ → NOT included

Result: {} (empty)
```

→ No student is enrolled in all 3 courses.

---

## 📌 Division — Step-by-Step Calculation Formula

Division can be **computed using basic operations** (this is what GATE exams test):

```
R(A, B) ÷ S(B)  =  π_A(R) − π_A( (π_A(R) × S) − R )

Translation:
1. π_A(R)          → All A values in R
2. π_A(R) × S      → All POSSIBLE (A, B) combinations we'd want
3. (π_A(R) × S) − R → Combinations that SHOULD exist but DON'T (missing pairs)
4. π_A(...)        → A values that HAVE missing pairs → these should be EXCLUDED
5. Subtract from all A values → what remains is the answer
```

**Applying to Example 1:**
```
ENROLL(RollNo, CourseID) ÷ ALL_COURSES(CourseID)

Step 1: π_RollNo(ENROLL) = {101, 102}

Step 2: {101, 102} × {C001, C002} = 
        {(101,C001), (101,C002), (102,C001), (102,C002)}  ← all should-exist pairs

Step 3: ({101,102} × {C001,C002}) − ENROLL =
        {(101,C001),(101,C002),(102,C001),(102,C002)} − {(101,C001),(101,C002),(102,C001)}
        = {(102, C002)}  ← missing pair!

Step 4: π_RollNo({(102, C002)}) = {102}  ← 102 has a missing pair (to be excluded)

Step 5: {101, 102} − {102} = {101}  ← final answer
```

**SQL Equivalent (using NOT EXISTS):**
```sql
-- Find students enrolled in ALL courses in ALL_COURSES table
SELECT DISTINCT RollNo FROM ENROLL E1
WHERE NOT EXISTS (
    SELECT CourseID FROM ALL_COURSES
    WHERE CourseID NOT IN (
        SELECT CourseID FROM ENROLL E2
        WHERE E2.RollNo = E1.RollNo
    )
);
-- Read as: "Find students for whom there does NOT EXIST a course
--           they are NOT enrolled in."
```

---

## 📌 Division Summary

```
Division R ÷ S:
→ Use when: "Find X that is related to ALL Y in S"
→ Key word: "ALL", "EVERY", "EACH"

Exam trigger phrases:
"Students who took ALL courses"
"Suppliers who supply ALL parts"
"Employees who worked on ALL projects"
"Customers who ordered ALL products"
```

---

# 9. Left Outer Join — ⟕

## 🔍 What is Left Outer Join?

The **Left Outer Join (⟕)** preserves ALL tuples from the **LEFT** relation. If a left tuple has no matching tuple in the right relation, it is still included — but the right-side attributes are filled with **NULL**.

```
R ⟕ S
```

> **Key rule:** "All rows from LEFT, matching rows from RIGHT, NULLs where no match on right."

---

## 📌 Left Outer Join Example — STUDENT ⟕ ENROLL

**Condition (on RollNo):**

**RA:**
```
STUDENT ⟕ ENROLL
```

**Execution:**
- Raju (101) matches rows in ENROLL → included normally
- Priya (102) matches a row in ENROLL → included normally
- Arjun (103) has **NO match in ENROLL** → included with NULL for CourseID and Semester

**Result:**

| RollNo | Name  | Age | Branch | CourseID | Semester |
|--------|-------|-----|--------|----------|----------|
| 101    | Raju  | 21  | CSE    | C001     | 4        |
| 101    | Raju  | 21  | CSE    | C002     | 4        |
| 102    | Priya | 22  | ECE    | C001     | 4        |
| 103    | Arjun | 20  | CSE    | NULL     | NULL     |

**Key point:** Arjun appears with NULLs — he's not lost from the result.

**SQL Equivalent:**
```sql
SELECT s.RollNo, s.Name, s.Age, s.Branch, e.CourseID, e.Semester
FROM STUDENT s
LEFT OUTER JOIN ENROLL e ON s.RollNo = e.RollNo;
-- OR simply: LEFT JOIN ENROLL e ON s.RollNo = e.RollNo
```

---

## 📌 When to Use Left Outer Join?

**Use Left Outer Join when you want "all X, whether or not they have a related Y":**

```
"Show all students and the courses they're enrolled in,
 including students not enrolled in anything."
→ STUDENT ⟕ ENROLL
(Students with no enrollment still appear with NULLs)

"Show all employees and the projects they work on,
 including employees with no current projects."
→ EMPLOYEE ⟕ PROJECT_ASSIGNMENT

"Show all products and their orders,
 including products that have never been ordered."
→ PRODUCT ⟕ ORDER_ITEM
```

---

# 10. Right Outer Join — ⟖

## 🔍 What is Right Outer Join?

The **Right Outer Join (⟖)** preserves ALL tuples from the **RIGHT** relation. Unmatched right tuples get NULLs from the left side.

```
R ⟖ S
```

> **Key rule:** "Matching rows from LEFT, ALL rows from RIGHT, NULLs where no match on left."

---

## 📌 Right Outer Join Example — ENROLL ⟖ COURSE

**RA:**
```
ENROLL ⟖ COURSE
```

**Execution:**
- C001 (DBMS) matches ENROLL rows (101,C001) and (102,C001) → included normally
- C002 (OS) matches ENROLL row (101,C002) → included normally
- C003 (Software Eng.) has **NO match in ENROLL** → included with NULL for RollNo and Semester

**Result:**

| RollNo | Semester | CourseID | CourseName    | Credits |
|--------|----------|----------|---------------|---------|
| 101    | 4        | C001     | DBMS          | 4       |
| 102    | 4        | C001     | DBMS          | 4       |
| 101    | 4        | C002     | OS            | 4       |
| NULL   | NULL     | C003     | Software Eng. | 3       |

**Key point:** Software Eng. (C003) appears with NULLs for RollNo and Semester — the course is not lost even though no one is enrolled.

**SQL Equivalent:**
```sql
SELECT e.RollNo, e.Semester, c.CourseID, c.CourseName, c.Credits
FROM ENROLL e
RIGHT OUTER JOIN COURSE c ON e.CourseID = c.CourseID;
```

---

## 📌 Converting Right to Left Outer Join

**Note:** `R ⟖ S` is the same as `S ⟕ R` (just swap the order).

```
ENROLL ⟖ COURSE   ≡   COURSE ⟕ ENROLL
```

So technically you only need one type — most SQL implementations offer both for convenience.

---

# 11. Full Outer Join — ⟗

## 🔍 What is Full Outer Join?

The **Full Outer Join (⟗)** preserves ALL tuples from **BOTH** relations. Unmatched tuples from either side get NULLs for the other side's attributes.

```
R ⟗ S  =  (R ⟕ S) ∪ (R ⟖ S)
```

> It is the **combination** of Left and Right Outer Joins.

---

## 📌 Full Outer Join Example — STUDENT ⟗ ENROLL

**RA:**
```
STUDENT ⟗ ENROLL
```

**Execution:**
- Raju (101) → normal match with C001 and C002
- Priya (102) → normal match with C001
- Arjun (103) → no match in ENROLL → NULLs on right
- Are there any ENROLL rows with no match in STUDENT? In this dataset, no — all RollNos in ENROLL (101, 102) exist in STUDENT

**Result:**

| RollNo | Name  | Age | Branch | CourseID | Semester |
|--------|-------|-----|--------|----------|----------|
| 101    | Raju  | 21  | CSE    | C001     | 4        |
| 101    | Raju  | 21  | CSE    | C002     | 4        |
| 102    | Priya | 22  | ECE    | C001     | 4        |
| 103    | Arjun | 20  | CSE    | NULL     | NULL     |

*(No ENROLL rows with unmatched students in this example — if there were, they'd appear with NULLs on the left side too.)*

---

## 📌 Full Outer Join Example 2 — ENROLL ⟗ COURSE (More Interesting)

| RollNo | Semester | CourseID | CourseName    | Credits |
|--------|----------|----------|---------------|---------|
| 101    | 4        | C001     | DBMS          | 4       |
| 102    | 4        | C001     | DBMS          | 4       |
| 101    | 4        | C002     | OS            | 4       |
| NULL   | NULL     | C003     | Software Eng. | 3       |

**Here:** C003 (no enrollments) gets NULLs. If there were an ENROLL row with a CourseID not in COURSE, it would appear with NULLs on the right.

**SQL Equivalent:**
```sql
SELECT e.RollNo, e.Semester, c.CourseID, c.CourseName, c.Credits
FROM ENROLL e
FULL OUTER JOIN COURSE c ON e.CourseID = c.CourseID;
```

---

# 12. Inner Join vs Outer Joins — Comparison

## 📌 Visual Venn Diagram Explanation

```
Think of two circles:
Left circle = rows in Left relation
Right circle = rows in Right relation
Overlap = matching rows

INNER JOIN (Natural Join ⋈):
→ Only the OVERLAP (center) is returned
→ Non-overlapping rows from BOTH sides are DROPPED

LEFT OUTER JOIN (⟕):
→ Entire LEFT circle + overlap
→ Right side gets NULLs where not in overlap

RIGHT OUTER JOIN (⟖):
→ Overlap + entire RIGHT circle
→ Left side gets NULLs where not in overlap

FULL OUTER JOIN (⟗):
→ BOTH circles entirely (left + overlap + right)
→ Both sides get NULLs where they don't match
```

---

## 📌 All Join Types on Same Data

**STUDENT and ENROLL (joined on RollNo):**

| Join Type | Arjun (103) included? | With NULLs? | Row count |
|-----------|----------------------|-------------|-----------|
| **Natural Join ⋈** | ❌ No | N/A | 3 rows |
| **Left Outer ⟕** | ✅ Yes | CourseID=NULL, Semester=NULL | 4 rows |
| **Right Outer ⟖** | ❌ No (he has no ENROLL rows) | N/A | 3 rows |
| **Full Outer ⟗** | ✅ Yes | CourseID=NULL, Semester=NULL | 4 rows |

**ENROLL and COURSE (joined on CourseID):**

| Join Type | C003 (no enrollments) included? | With NULLs? |
|-----------|--------------------------------|-------------|
| **Natural Join ⋈** | ❌ No | N/A |
| **Left Outer ⟕** (ENROLL left) | ❌ No | N/A |
| **Right Outer ⟖** (COURSE right) | ✅ Yes | RollNo=NULL, Semester=NULL |
| **Full Outer ⟗** | ✅ Yes | RollNo=NULL, Semester=NULL |

---

# 13. Outer Union

## 🔍 What is Outer Union?

**Outer Union** is used when you want to combine two relations that are **NOT union-compatible** (different attributes). It:
- Combines all rows from both relations
- Fills **NULL** for attributes that exist in one relation but not the other
- Is like a FULL OUTER JOIN but for incompatible relations

**Example:**
```
EMPLOYEE (EmpID, Name, Salary, DeptID)
STUDENT  (RollNo, Name, Age, GPA)

They are NOT union-compatible (different columns, different types at same positions)

EMPLOYEE Outer Union STUDENT:
EmpID | Name  | Salary | DeptID | RollNo | Age | GPA
------+-------+--------+--------+--------+-----+-----
101   | Raju  | 50000  | D01    | NULL   | NULL| NULL
NULL  | Priya | NULL   | NULL   | 201    | 20  | 8.5
```

**Use case:** Merging two different-type records into one report (e.g., all "persons" in a system)

**SQL Equivalent:**
```sql
SELECT EmpID, Name, Salary, DeptID, NULL as RollNo, NULL as Age, NULL as GPA
FROM EMPLOYEE
UNION ALL
SELECT NULL, Name, NULL, NULL, RollNo, Age, GPA
FROM STUDENT;
```

---

# 14. Complete RA Operation Master Summary

## 📌 All 12 Operations — Quick Reference

| Operation | Symbol | Input | Output | Key characteristic |
|-----------|--------|-------|--------|-------------------|
| **Select** | σ | 1 relation | Same cols, fewer rows | Filters rows by condition |
| **Project** | π | 1 relation | Fewer cols, dups removed | Filters columns |
| **Union** | ∪ | 2 (compatible) | All rows, no dups | Union-compatible required |
| **Intersection** | ∩ | 2 (compatible) | Common rows only | Union-compatible required |
| **Difference** | − | 2 (compatible) | R rows not in S | Not commutative! |
| **Cartesian Product** | × | 2 | \|R\|×\|S\| rows, all col combos | Rarely used alone |
| **Theta Join** | ⋈θ | 2 | Filtered cross product | Any condition |
| **Equi-Join** | ⋈= | 2 | Theta with = only | Joined col appears twice |
| **Natural Join** | ⋈ | 2 | On common cols, no dup cols | Cleanest join |
| **Left Outer Join** | ⟕ | 2 | All left + matching right | Unmatched left → NULL right |
| **Right Outer Join** | ⟖ | 2 | Matching left + all right | Unmatched right → NULL left |
| **Full Outer Join** | ⟗ | 2 | All from both | NULLs on both sides |
| **Division** | ÷ | 2 | Values related to ALL in S | "For ALL" / universal |

---

## 📌 How to Choose the Right Operation

```
Filtering ROWS?                    → σ (Select)
Filtering COLUMNS?                 → π (Project)
Combining data from 2 tables?      → Join (⋈)
Need unmatched rows too?           → Outer Join (⟕ ⟖ ⟗)
"For ALL" / "enrolled in ALL"?     → Division (÷)
All rows from R and S?             → Union (∪)
Only common rows?                  → Intersection (∩)
Rows in R but not S?               → Difference (−)
Complex real-world query?          → Combine multiple operations
```

---

# 15. Complex Multi-Step RA Query Building

## 📌 How to Build Complex RA Expressions

**Always follow this process:**
```
Step 1: Identify the FINAL answer (what columns do you want?)
Step 2: Trace back — which tables have that data?
Step 3: How to link those tables? (Join)
Step 4: What conditions filter the data? (Select)
Step 5: Write from innermost → outermost
```

---

## 📌 Multi-Step Example 1

**"Get names of CSE students enrolled in DBMS (C001)"**

**Step 1:** Need: Name (from STUDENT)
**Step 2:** Tables: STUDENT, ENROLL
**Step 3:** Link: STUDENT ⋈ ENROLL (on RollNo)
**Step 4:** Conditions: Branch='CSE' AND CourseID='C001'

**RA:**
```
π Name (
    σ Branch='CSE' ∧ CourseID='C001' (
        STUDENT ⋈ ENROLL
    )
)
```

**Execution:**
1. `STUDENT ⋈ ENROLL` → 3 rows (Raju-C001, Raju-C002, Priya-C001)
2. `σ Branch='CSE' ∧ CourseID='C001'` → Raju-C001 only (Priya is ECE, Raju-C002 fails CourseID)
3. `π Name` → Raju

**SQL:**
```sql
SELECT s.Name
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo
WHERE s.Branch = 'CSE' AND e.CourseID = 'C001';
```

---

## 📌 Multi-Step Example 2

**"Get course names of all courses that CSE students are enrolled in"**

**Step 1:** Need: CourseName (from COURSE)
**Step 2:** Tables: STUDENT, ENROLL, COURSE
**Step 3:** Chain join: STUDENT ⋈ ENROLL ⋈ COURSE
**Step 4:** Condition: Branch='CSE'

**RA:**
```
π CourseName (
    σ Branch='CSE' (
        STUDENT ⋈ ENROLL ⋈ COURSE
    )
)
```

**Execution:**
1. `STUDENT ⋈ ENROLL ⋈ COURSE` gives a table with Name, Branch, CourseName, etc.
2. `σ Branch='CSE'` → only Raju's rows (CSE): Raju-DBMS, Raju-OS
3. `π CourseName` → {DBMS, OS}

**SQL:**
```sql
SELECT DISTINCT c.CourseName
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo
JOIN COURSE c ON e.CourseID = c.CourseID
WHERE s.Branch = 'CSE';
```

---

## 📌 Multi-Step Example 3 — Division Use Case

**"Get names of students enrolled in ALL listed courses"**

```
Step 1: Create ALL_COURSES relation (the divisor):
ALL_COURSES = π CourseID (COURSE) → {C001, C002, C003}

OR for specific list:
ALL_COURSES = σ Credits=4 (π CourseID (COURSE)) → {C001, C002}

Step 2: Apply Division:
Enrolled_in_all = π RollNo (ENROLL) ÷ ALL_COURSES

Step 3: Get Names:
π Name (Enrolled_in_all ⋈ STUDENT)
```

**Full RA:**
```
π Name (
    (π RollNo (ENROLL) ÷ π CourseID (σ Credits=4 (COURSE)))
    ⋈
    STUDENT
)
```

---

# 16. Full Solved Practice Problems

**Using STUDENT (3 rows), ENROLL (3 rows), COURSE (3 rows) from Section 2.**

---

## ✅ Level 1 — Easy

---

### Problem 1: Find names of all students enrolled in any course (Natural Join)

**English:** "Give me names of students who are enrolled in at least one course."

**RA:**
```
π Name (STUDENT ⋈ ENROLL)
```

**Step 1:** `STUDENT ⋈ ENROLL` (on RollNo)

| RollNo | Name  | Age | Branch | CourseID | Semester |
|--------|-------|-----|--------|----------|----------|
| 101    | Raju  | 21  | CSE    | C001     | 4        |
| 101    | Raju  | 21  | CSE    | C002     | 4        |
| 102    | Priya | 22  | ECE    | C001     | 4        |

(Arjun dropped — no enrollment)

**Step 2:** `π Name` → {Raju, Priya} (Raju appears twice in step 1 but π removes duplicates)

**Result:**

| Name  |
|-------|
| Raju  |
| Priya |

**SQL:**
```sql
SELECT DISTINCT s.Name
FROM STUDENT s
JOIN ENROLL e ON s.RollNo = e.RollNo;
```

---

### Problem 2: Find courses taken by student 101

**RA:**
```
π CourseID (σ RollNo=101 (ENROLL))
```

**Execution:**
- Filter ENROLL for RollNo=101 → (101,C001,4), (101,C002,4)
- Project CourseID → {C001, C002}

**Result:**

| CourseID |
|----------|
| C001     |
| C002     |

**SQL:**
```sql
SELECT CourseID FROM ENROLL WHERE RollNo = 101;
```

---

### Problem 3: Find course NAMES for all courses student 101 is enrolled in

**RA:**
```
π CourseName (
    σ RollNo=101 (ENROLL) ⋈ COURSE
)
```

**Step 1:** `σ RollNo=101 (ENROLL)` → rows for C001 and C002
**Step 2:** Join with COURSE on CourseID → brings in CourseName
**Step 3:** `π CourseName` → {DBMS, OS}

**Result:**

| CourseName |
|------------|
| DBMS       |
| OS         |

**SQL:**
```sql
SELECT c.CourseName
FROM ENROLL e
JOIN COURSE c ON e.CourseID = c.CourseID
WHERE e.RollNo = 101;
```

---

## ✅ Level 2 — Medium

---

### Problem 4: Find names of students NOT enrolled in any course

**Strategy:** All students MINUS enrolled students → get those RollNos → join back for Names

**RA:**
```
Step 1: All_RollNos = π RollNo (STUDENT)         → {101, 102, 103}
Step 2: Enrolled    = π RollNo (ENROLL)           → {101, 102}
Step 3: Unenrolled  = All_RollNos − Enrolled       → {103}
Step 4: π Name (Unenrolled ⋈ STUDENT)             → "Arjun"
```

**Full RA:**
```
π Name (
    (π RollNo (STUDENT) − π RollNo (ENROLL))
    ⋈
    STUDENT
)
```

**Result:**

| Name  |
|-------|
| Arjun |

**SQL:**
```sql
SELECT Name FROM STUDENT
WHERE RollNo NOT IN (SELECT RollNo FROM ENROLL);
```

---

### Problem 5: Find students enrolled in C001 but NOT in C002

**RA:**
```
Step 1: In_C001 = π RollNo (σ CourseID='C001' (ENROLL))  → {101, 102}
Step 2: In_C002 = π RollNo (σ CourseID='C002' (ENROLL))  → {101}
Step 3: In_C001 − In_C002                                  → {102}
```

**Result:**

| RollNo |
|--------|
| 102    |

→ Priya (102) took DBMS but not OS.

**SQL:**
```sql
SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
EXCEPT
SELECT RollNo FROM ENROLL WHERE CourseID = 'C002';
```

---

### Problem 6: Find Roll Numbers enrolled in BOTH C001 and C002

**Method 1 — Intersection:**
```
In_C001 = π RollNo (σ CourseID='C001' (ENROLL))  → {101, 102}
In_C002 = π RollNo (σ CourseID='C002' (ENROLL))  → {101}
In_C001 ∩ In_C002 = {101}
```

**Method 2 — Division:**
```
MY_LIST = {C001, C002}
π RollNo (ENROLL) ÷ MY_LIST = {101}
```

Both give the same answer.

**Result:**

| RollNo |
|--------|
| 101    |

**SQL:**
```sql
SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
INTERSECT
SELECT RollNo FROM ENROLL WHERE CourseID = 'C002';
```

---

## ✅ Level 3 — Exam-Level

---

### Problem 7: Find names of students enrolled in ALL courses offered

**RA:**
```
All_Courses_List = π CourseID (COURSE)      → {C001, C002, C003}

Enrolled_in_all = π RollNo (ENROLL) ÷ All_Courses_List

→ Check: Does any RollNo appear with C001 AND C002 AND C003?
   101: C001✅, C002✅, C003❌ → NOT included
   102: C001✅, C002❌, C003❌ → NOT included
   Result: {} (empty)
```

**Now join to get names:**
```
π Name (Enrolled_in_all ⋈ STUDENT) = {} (empty — no student enrolled in ALL 3)
```

**Full RA:**
```
π Name (
    (π RollNo (ENROLL) ÷ π CourseID (COURSE))
    ⋈
    STUDENT
)
```

**Result:** Empty set — no student is enrolled in all 3 courses.

**SQL:**
```sql
SELECT s.Name FROM STUDENT s
WHERE NOT EXISTS (
    SELECT c.CourseID FROM COURSE c
    WHERE c.CourseID NOT IN (
        SELECT e.CourseID FROM ENROLL e
        WHERE e.RollNo = s.RollNo
    )
);
```

---

### Problem 8: Left Outer Join — All students with their enrollments (including unenrolled)

**RA:**
```
STUDENT ⟕ ENROLL
```

**Result:**

| RollNo | Name  | Age | Branch | CourseID | Semester |
|--------|-------|-----|--------|----------|----------|
| 101    | Raju  | 21  | CSE    | C001     | 4        |
| 101    | Raju  | 21  | CSE    | C002     | 4        |
| 102    | Priya | 22  | ECE    | C001     | 4        |
| 103    | Arjun | 20  | CSE    | **NULL** | **NULL** |

**Key insight:** Arjun appears with NULL enrollment data — he's not lost from the report.

**Use case:** Monthly report showing ALL students and what they enrolled in — unenrolled students should still appear so admin knows who to follow up with.

**SQL:**
```sql
SELECT s.RollNo, s.Name, s.Age, s.Branch, e.CourseID, e.Semester
FROM STUDENT s
LEFT JOIN ENROLL e ON s.RollNo = e.RollNo;
```

---

### Problem 9: Find students who have NOT enrolled in DBMS (C001)

**RA:**
```
Step 1: In_DBMS = π RollNo (σ CourseID='C001' (ENROLL))  → {101, 102}
Step 2: All_Students = π RollNo (STUDENT)                  → {101, 102, 103}
Step 3: Not_In_DBMS = All_Students − In_DBMS               → {103}
Step 4: π Name (Not_In_DBMS ⋈ STUDENT)                    → {"Arjun"}
```

**Full RA:**
```
π Name (
    (π RollNo (STUDENT) − π RollNo (σ CourseID='C001' (ENROLL)))
    ⋈
    STUDENT
)
```

**Result:**

| Name  |
|-------|
| Arjun |

**SQL:**
```sql
SELECT Name FROM STUDENT
WHERE RollNo NOT IN (
    SELECT RollNo FROM ENROLL WHERE CourseID = 'C001'
);
```

---

# 📌 QUICK REVISION CHEAT SHEET

```
╔══════════════════════════════════════════════════════════════════╗
║                      DAY 6 CHEAT SHEET                          ║
╠══════════════════════════════════════════════════════════════════╣
║  CARTESIAN PRODUCT ×                                             ║
║  → Every row of R with every row of S                           ║
║  → |R| × |S| rows, rarely useful alone                          ║
╠══════════════════════════════════════════════════════════════════╣
║  JOIN TYPES:                                                     ║
║  Theta Join ⋈θ  → cross product + ANY condition                 ║
║  Equi-Join ⋈=   → Theta with = only; joined col appears TWICE   ║
║  Natural Join ⋈ → equi on ALL common cols; NO duplicate cols    ║
║  → Inner (Natural) Join DROPS unmatched rows from BOTH sides    ║
╠══════════════════════════════════════════════════════════════════╣
║  OUTER JOINS (preserve unmatched rows with NULLs):              ║
║  Left ⟕  → Keep ALL rows from LEFT;  NULL on right side        ║
║  Right ⟖ → Keep ALL rows from RIGHT; NULL on left side         ║
║  Full ⟗  → Keep ALL rows from BOTH;  NULL on both sides        ║
╠══════════════════════════════════════════════════════════════════╣
║  DIVISION ÷                                                      ║
║  R(A,B) ÷ S(B) → values of A related to ALL values of B in S   ║
║  Key phrase: "enrolled in ALL", "for EVERY", "ALL courses"      ║
║  Formula: πA(R) − πA( (πA(R)×S) − R )                          ║
╠══════════════════════════════════════════════════════════════════╣
║  JOIN SELECTION GUIDE:                                           ║
║  Combine 2 tables on common column? → Natural Join ⋈            ║
║  Need unmatched rows from LEFT?     → Left Outer ⟕              ║
║  Need unmatched rows from RIGHT?    → Right Outer ⟖             ║
║  Need unmatched from BOTH?          → Full Outer ⟗              ║
║  "Related to ALL"?                  → Division ÷                ║
╠══════════════════════════════════════════════════════════════════╣
║  KEY DIFFERENCES:                                                ║
║  Equi-Join: joined column appears TWICE (redundant)             ║
║  Natural Join: joined column appears ONCE (clean)               ║
║  Inner Join: unmatched dropped; Outer Join: unmatched → NULL    ║
║  R ⟖ S = S ⟕ R  (right outer = swap to left outer)            ║
╚══════════════════════════════════════════════════════════════════╝
```

---

*Notes inspired by Dr. Rajiv Chopra's "Database Management Systems" — Oxford University Press*
*Enhanced with full trace tables, SQL equivalents, and exam-level solved problems for BCA Sem 4*
