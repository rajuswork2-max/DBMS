# 🔍 DAY 2 — Every SQL Query Explained
## What it is, What it does, Why it was written
### A companion to DAY_02_DB_Languages_Users_FULL_NOTES.md

---

> 💡 **Purpose of this file:** Every SQL query that appeared in the Day 2 notes is explained here — line by line. You will understand WHAT it does, WHY it was written, and WHAT would happen if you ran it on a real database.

---

# 📋 TABLE OF CONTENTS

1. [DDL Queries — Structure Creation & Management](#1-ddl-queries)
2. [DML Queries — Data Manipulation](#2-dml-queries)
3. [DCL Queries — Access & Permissions](#3-dcl-queries)
4. [TCL Queries — Transaction Control](#4-tcl-queries)
5. [DBA Queries — Admin & Maintenance](#5-dba-queries)
6. [Data Dictionary Queries — INFORMATION_SCHEMA](#6-data-dictionary-queries)
7. [Practice Answer Queries — Q6, Q8, Q9](#7-practice-answer-queries)

---

# 1. DDL Queries

## 🔹 Query Block 1 — CREATE TABLE (Syntax Template)

```sql
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    ...
);
```

### What is this?
This is the **generic syntax** (template) for the `CREATE TABLE` command. It shows the **pattern** you follow every time you create a table.

### Line-by-line breakdown:
| Part | Meaning |
|------|---------|
| `CREATE TABLE` | DDL command to make a new table |
| `table_name` | You replace this with your actual table name (e.g., `Student`) |
| `column1` | Name of the first column (e.g., `StudentID`) |
| `datatype` | What kind of data it stores (e.g., `INT`, `VARCHAR(50)`, `DATE`) |
| `constraint` | Rules this column must follow (e.g., `PRIMARY KEY`, `NOT NULL`) |
| `...` | You can keep adding more columns |
| `;` | Ends the SQL statement (mandatory) |

### Why was it written in the notes?
To show you the **format** before giving a real example. This is how textbooks (and Dr. Chopra's book) teach — show the pattern first, then the example.

---

## 🔹 Query Block 2 — CREATE TABLE Student (Real Example)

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

### What does each line do?

| Line | Column Name | Type | Constraint | Meaning in Plain English |
|------|------------|------|------------|--------------------------|
| Line 1 | `StudentID` | `INT` (whole number) | `PRIMARY KEY` | Uniquely identifies each student. No two students can have the same ID, and it can never be NULL. |
| Line 2 | `Name` | `VARCHAR(50)` (text up to 50 chars) | `NOT NULL` | Student must have a name. Empty/null names not allowed. |
| Line 3 | `Age` | `INT` | `CHECK(Age>=18 AND Age<=60)` | Age must be between 18 and 60. The DBMS will reject any INSERT/UPDATE that violates this rule. |
| Line 4 | `Email` | `VARCHAR(100)` | `UNIQUE` | No two students can share the same email. But unlike PRIMARY KEY, it CAN be NULL (unless you add NOT NULL). |
| Line 5 | `CourseID` | `INT` | `FOREIGN KEY REFERENCES Course(CourseID)` | This links Student to another table (Course). The value in CourseID must already exist in the Course table — prevents "orphan" records. |
| Line 6 | `EnrollDate` | `DATE` | `DEFAULT GETDATE()` | If no date is provided during INSERT, it automatically uses today's date. `GETDATE()` is a SQL Server function for current date. In MySQL, use `DEFAULT CURDATE()`. |

### Why was this written in the notes?
This query demonstrates **all the major constraint types** in one example: PRIMARY KEY, NOT NULL, CHECK, UNIQUE, FOREIGN KEY, and DEFAULT. When you see a real-world table design, these are the exact tools you use.

### What happens when you run it?
1. A brand-new, empty `Student` table is created
2. The table structure is saved in the Data Dictionary
3. If you try to insert a student with Age = 15 → DBMS rejects it (CHECK violation)
4. If you try to insert CourseID = 999 but Course 999 doesn't exist → DBMS rejects it (FK violation)

---

## 🔹 Query Block 3 — ALTER TABLE Operations

```sql
ALTER TABLE Student ADD Phone VARCHAR(15);
ALTER TABLE Student DROP COLUMN Phone;
ALTER TABLE Student MODIFY Age SMALLINT;
ALTER TABLE Student ADD CONSTRAINT chk_age CHECK(Age>0);
ALTER TABLE Student DROP CONSTRAINT chk_age;
```

### Line-by-line explanation:

**Line 1: `ALTER TABLE Student ADD Phone VARCHAR(15);`**
- **What:** Adds a new column called `Phone` to the existing `Student` table
- **Type:** `VARCHAR(15)` — stores up to 15 characters (good for phone numbers like "9876543210")
- **Why written:** Shows how to add a new column without destroying the table or its existing data
- **Real scenario:** The college decides to collect student phone numbers starting this year

**Line 2: `ALTER TABLE Student DROP COLUMN Phone;`**
- **What:** Permanently removes the `Phone` column and all its data from `Student`
- **Why written:** Shows the reverse of ADD — how to remove a column
- **Warning:** All phone number data stored in that column is permanently deleted

**Line 3: `ALTER TABLE Student MODIFY Age SMALLINT;`**
- **What:** Changes the data type of the `Age` column from `INT` to `SMALLINT`
- **`SMALLINT`** stores smaller numbers (up to 32,767) — uses less disk space than `INT` (which goes up to 2 billion)
- **Why written:** Shows how to change a column's data type when requirements change
- **Real scenario:** DBA realizes Age will never exceed 150, so SMALLINT is sufficient and saves space

**Line 4: `ALTER TABLE Student ADD CONSTRAINT chk_age CHECK(Age>0);`**
- **What:** Adds a rule (constraint) to `Student` that says Age must always be greater than 0
- **`chk_age`** is the name we give this constraint (so we can refer to it / remove it later)
- **Why written:** Shows how to add business rules to an existing table without recreating it

**Line 5: `ALTER TABLE Student DROP CONSTRAINT chk_age;`**
- **What:** Removes the `chk_age` constraint from the table
- **Why written:** Shows how to remove a constraint if the business rule changes
- **After this:** Students can be inserted with Age = -5 or Age = 0 (no validation anymore)

---

## 🔹 Query Block 4 — DROP Commands

```sql
DROP TABLE Student;
DROP DATABASE UniversityDB;
DROP VIEW StudentView;
```

### Line-by-line explanation:

**`DROP TABLE Student;`**
- **What:** Permanently deletes the entire `Student` table — structure AND all data
- **Why written:** To show the most destructive DDL command
- **What gets deleted:** All rows, all column definitions, all indexes, all triggers, all constraints on this table
- **Can you undo it?** NO. DDL is auto-committed. No ROLLBACK possible.

**`DROP DATABASE UniversityDB;`**
- **What:** Deletes the entire database — ALL tables, ALL data, ALL views, ALL procedures inside it
- **Why written:** To show DROP works on databases too, not just tables
- **Real scenario:** Deleting a test/staging database before deploying production

**`DROP VIEW StudentView;`**
- **What:** Deletes the view called `StudentView`
- **Does it affect the underlying table?** NO — only the view definition is deleted. The actual `Student` table is untouched.
- **Why written:** Shows DROP works on multiple types of database objects

---

## 🔹 Query Block 5 — TRUNCATE

```sql
TRUNCATE TABLE Student;
```

### What does this do?
- Deletes **all rows** from the `Student` table in one shot
- The table structure (columns, constraints) **remains intact**
- The auto-increment counter **resets to 1**

### Why was it written?
To contrast with DELETE and DROP:
- `DELETE FROM Student;` also removes all rows but is slower (logs each row) and CAN be rolled back
- `TRUNCATE TABLE Student;` is faster (deallocates pages) but CANNOT be rolled back
- `DROP TABLE Student;` removes both data AND the table structure

### Real-world use case:
```
Scenario: You have a "TestData" table filled with dummy data used during development.
Before going live to production:
TRUNCATE TABLE TestData;
→ Clears all fake data, keeps the table ready for real data.
→ Auto-increment restarts from 1 (clean slate).
```

---

## 🔹 Query Block 6 — RENAME

```sql
-- MySQL syntax
RENAME TABLE Student TO Learner;

-- Oracle/SQL Server syntax
ALTER TABLE Student RENAME TO Learner;
```

### What does this do?
Changes the name of the `Student` table to `Learner`.

### Why was it written?
To show that renaming is a DDL operation and that syntax **differs between database systems**:
- MySQL uses: `RENAME TABLE ... TO ...`
- Oracle/SQL Server uses: `ALTER TABLE ... RENAME TO ...`

### Important warning:
After renaming, any query that still says `SELECT * FROM Student` will **fail** with "Table not found". All application code must be updated to use the new name `Learner`.

---

# 2. DML Queries

## 🔹 Query Block 7 — SELECT (All Variations)

```sql
-- Basic: get all columns and all rows
SELECT * FROM Student;

-- Specific columns only
SELECT Name, Age FROM Student;

-- With condition (filter rows)
SELECT Name, Age FROM Student WHERE Age > 20;

-- With sorting
SELECT Name, Age FROM Student WHERE Age > 20 ORDER BY Age DESC;

-- With aggregation (grouping + counting)
SELECT CourseID, COUNT(*) AS TotalStudents
FROM Student
GROUP BY CourseID
HAVING COUNT(*) > 10;

-- With JOIN (combine two tables)
SELECT s.Name, c.CourseName
FROM Student s
JOIN Course c ON s.CourseID = c.CourseID
WHERE s.Age > 18;
```

### Line-by-line explanation:

---

**`SELECT * FROM Student;`**
- `*` = "give me ALL columns"
- `FROM Student` = from the Student table
- **Result:** Every single row, every single column in Student
- **Why written:** The simplest, most basic query — good starting point
- **Warning:** Avoid `SELECT *` in production code — always specify columns you need (faster, safer)

---

**`SELECT Name, Age FROM Student;`**
- Instead of `*`, we explicitly ask for only `Name` and `Age` columns
- **Result:** A 2-column result showing only names and ages of all students
- **Why written:** Shows you don't have to fetch all columns — fetch only what you need (efficient)

---

**`SELECT Name, Age FROM Student WHERE Age > 20;`**
- `WHERE Age > 20` = filter condition — only return students whose Age is more than 20
- **Result:** Only the rows where student age is 21, 22, 23... (not 20 or below)
- **Why written:** Shows filtering — the most essential SQL skill

**Other WHERE condition examples you can use:**
```sql
WHERE Age = 20         -- exactly 20
WHERE Age != 20        -- not 20
WHERE Age BETWEEN 18 AND 25   -- range
WHERE Name LIKE 'R%'   -- names starting with R
WHERE CourseID IN (1, 2, 3)   -- in a list
WHERE Age IS NULL      -- no age recorded
```

---

**`SELECT Name, Age FROM Student WHERE Age > 20 ORDER BY Age DESC;`**
- `ORDER BY Age` = sort the results by the Age column
- `DESC` = Descending order (highest first: 25, 24, 23, 22, 21...)
- `ASC` would be ascending (lowest first: 21, 22, 23...)
- **Result:** Students over 20, sorted from oldest to youngest
- **Why written:** Shows how to sort query results

---

**GROUP BY + HAVING query:**
```sql
SELECT CourseID, COUNT(*) AS TotalStudents
FROM Student
GROUP BY CourseID
HAVING COUNT(*) > 10;
```

Breaking this down **clause by clause:**

| Clause | What it does |
|--------|-------------|
| `SELECT CourseID` | Show the CourseID |
| `COUNT(*) AS TotalStudents` | Count how many rows exist for this group. Name the result "TotalStudents" |
| `FROM Student` | Data comes from Student table |
| `GROUP BY CourseID` | **Group all students by their Course.** All students in Course 1 form one group, Course 2 forms another group, etc. |
| `HAVING COUNT(*) > 10` | After grouping, **filter groups** — only show courses that have MORE than 10 students |

**Difference between WHERE and HAVING:**
- `WHERE` filters **individual rows** (before grouping)
- `HAVING` filters **groups** (after grouping)
- You CANNOT use `WHERE COUNT(*) > 10` — aggregation functions like COUNT aren't allowed in WHERE

**Result of this query:**
```
CourseID | TotalStudents
---------+--------------
1        | 45
3        | 23
(Course 2 had only 8 students → filtered out by HAVING)
```

---

**JOIN query:**
```sql
SELECT s.Name, c.CourseName
FROM Student s
JOIN Course c ON s.CourseID = c.CourseID
WHERE s.Age > 18;
```

| Part | Meaning |
|------|---------|
| `Student s` | Use the Student table, call it `s` (alias — short name for convenience) |
| `JOIN Course c` | Join with Course table, call it `c` |
| `ON s.CourseID = c.CourseID` | **Match condition:** Link rows where CourseID in Student equals CourseID in Course |
| `SELECT s.Name, c.CourseName` | From the combined result, show student name and course name |
| `WHERE s.Age > 18` | Only for students older than 18 |

**Why was the JOIN query written?**
To show that SELECT is not just for one table. You can **combine data from multiple tables** — which is what real-world queries always do. Knowing a student's CourseID (a number) isn't useful to a human — but joining with Course to get the actual CourseName is.

**What the JOIN does internally:**
```
Student table:          Course table:
ID | Name  | CourseID   ID | CourseName
1  | Raju  | 2          1  | Mathematics
2  | Priya | 1          2  | Computer Science
3  | Rahul | 2          3  | Physics

After JOIN ON s.CourseID = c.CourseID:
Name  | CourseName
------+-----------------
Raju  | Computer Science   (CourseID 2 matched)
Priya | Mathematics        (CourseID 1 matched)
Rahul | Computer Science   (CourseID 2 matched)
```

---

## 🔹 Query Block 8 — INSERT (All Variations)

```sql
-- Insert one row (all columns in order)
INSERT INTO Student VALUES (101, 'Raju', 20, 'raju@email.com', 1, '2026-01-01');

-- Insert one row (specific columns only)
INSERT INTO Student (StudentID, Name, Age) VALUES (102, 'Priya', 21);

-- Insert multiple rows at once
INSERT INTO Student (StudentID, Name, Age) VALUES
    (103, 'Rahul', 22),
    (104, 'Sneha', 19),
    (105, 'Karan', 23);

-- Insert from another table's data
INSERT INTO GraduatedStudents
SELECT * FROM Student WHERE Year = 4;
```

### Line-by-line explanation:

---

**`INSERT INTO Student VALUES (101, 'Raju', 20, 'raju@email.com', 1, '2026-01-01');`**
- **What:** Adds one new row to the Student table
- Values are given in the **exact column order** the table was created
- `101` → StudentID, `'Raju'` → Name, `20` → Age, `'raju@email.com'` → Email, `1` → CourseID, `'2026-01-01'` → EnrollDate
- **Why this form?** Shortest way to insert — but **risky** because if someone ALTERs the table column order, this breaks
- **Best practice:** Always specify column names explicitly (as shown in the next query)

---

**`INSERT INTO Student (StudentID, Name, Age) VALUES (102, 'Priya', 21);`**
- **What:** Inserts a row, but only fills in 3 specific columns
- The other columns (Email, CourseID, EnrollDate) not mentioned will get:
  - Their `DEFAULT` value if one is defined
  - `NULL` if no default is set and the column is NULLable
  - **ERROR** if the column is `NOT NULL` with no default
- **Why written:** This is the **recommended, safer way** to insert — you explicitly say which column gets which value

---

**Multi-row INSERT:**
```sql
INSERT INTO Student (StudentID, Name, Age) VALUES
    (103, 'Rahul', 22),
    (104, 'Sneha', 19),
    (105, 'Karan', 23);
```
- **What:** Inserts 3 rows in a single statement
- **Why written:** Faster than running 3 separate INSERT statements (less round trips to database)
- **Why it matters:** If you need to add 1,000 students, a single multi-row INSERT is dramatically faster than 1,000 individual INSERTs

---

**INSERT from SELECT:**
```sql
INSERT INTO GraduatedStudents
SELECT * FROM Student WHERE Year = 4;
```
- **What:** Copies all 4th-year students from `Student` table directly into `GraduatedStudents` table
- **Why written:** Shows how to use SELECT inside INSERT — very powerful for data migration, archiving, or creating copies with filters
- **Real use case:** At year-end, automatically archive all 4th-year students into a graduates table

---

## 🔹 Query Block 9 — UPDATE

```sql
-- Update all rows (no WHERE = update EVERYTHING)
UPDATE Student SET Age = Age + 1;

-- Update a specific row
UPDATE Student SET Age = 21 WHERE StudentID = 101;

-- Update multiple columns at once
UPDATE Student
SET Age = 21, Email = 'new@email.com'
WHERE StudentID = 101;
```

### Line-by-line explanation:

---

**`UPDATE Student SET Age = Age + 1;`**
- **What:** Adds 1 to EVERY student's age — all rows in the table
- `Age + 1` means: take the current age and add 1
- **Why written:** Shows that UPDATE without WHERE affects **all rows** — a very common beginner mistake
- **Danger:** If you accidentally run this without WHERE, you've changed every single student's age
- **The warning in the notes:** ⚠️ "Forgetting WHERE in UPDATE updates ALL rows!"

---

**`UPDATE Student SET Age = 21 WHERE StudentID = 101;`**
- **What:** Sets the Age to 21 for ONLY the student whose StudentID is 101
- **Why written:** The correct, safe way to update — always use WHERE to target specific rows

---

**Multi-column UPDATE:**
```sql
UPDATE Student
SET Age = 21, Email = 'new@email.com'
WHERE StudentID = 101;
```
- **What:** Updates TWO columns (Age AND Email) for student 101, in a single query
- **Why written:** You don't need separate UPDATE statements for each column — you can change multiple at once
- **Efficiency:** One database round-trip instead of two

---

## 🔹 Query Block 10 — DELETE

```sql
-- Delete specific rows (safe — filtered)
DELETE FROM Student WHERE Age < 18;

-- Delete ALL rows (dangerous — no WHERE)
DELETE FROM Student;

-- Delete using a subquery
DELETE FROM Student
WHERE StudentID IN (SELECT StudentID FROM Expelled);
```

### Line-by-line explanation:

---

**`DELETE FROM Student WHERE Age < 18;`**
- **What:** Removes all student rows where age is less than 18 (underage students)
- **Why written:** Safe DELETE — always use WHERE to target specific rows
- **Triggers:** Row-level triggers fire for each deleted row (good for audit logging)
- **Can be rolled back:** Yes — DELETE is DML, not DDL

---

**`DELETE FROM Student;`**
- **What:** Deletes ALL rows from Student (no WHERE = no filter = everything)
- **Table structure:** Still exists — columns, constraints, indexes remain
- **Why written:** To show the difference from TRUNCATE (same effect, but slower and rollback-able)
- **When to use:** When you need the option to ROLLBACK (TRUNCATE has no rollback)

---

**DELETE with subquery:**
```sql
DELETE FROM Student
WHERE StudentID IN (SELECT StudentID FROM Expelled);
```
- **What:** Deletes students from Student table — but ONLY those whose StudentID appears in the `Expelled` table
- **Subquery:** `SELECT StudentID FROM Expelled` runs first and returns a list of expelled student IDs
- **Then:** `WHERE StudentID IN (...)` uses that list to filter which students to delete
- **Why written:** Shows how to use another table's data to decide what to delete — very powerful
- **Real scenario:** After the exam board finalizes the expelled students list, delete their records from the main student table automatically

---

# 3. DCL Queries

## 🔹 Query Block 11 — GRANT

```sql
-- Give SELECT only permission
GRANT SELECT ON Student TO teacher;

-- Give all permissions to admin
GRANT ALL PRIVILEGES ON Student TO admin_user;

-- Give multiple specific permissions
GRANT SELECT, INSERT, UPDATE ON Student TO data_entry_user;

-- Give to all users (public)
GRANT SELECT ON Student TO PUBLIC;

-- Give with forwarding ability
GRANT SELECT ON Student TO teacher WITH GRANT OPTION;
```

### What does GRANT do?
GRANT gives a database user **permission** to perform specific operations on specific objects (tables, views, procedures).

### Line-by-line explanation:

---

**`GRANT SELECT ON Student TO teacher;`**
- **What:** Gives the user `teacher` the ability to run `SELECT` on the `Student` table
- **What they CANNOT do:** INSERT, UPDATE, DELETE, ALTER, DROP (they have none of those)
- **Why written:** Shows the most basic access — read-only access for a teacher who needs to see student data

---

**`GRANT ALL PRIVILEGES ON Student TO admin_user;`**
- **What:** Gives `admin_user` every possible permission on Student — SELECT, INSERT, UPDATE, DELETE, ALTER, DROP
- **Why written:** Admin-level access — for someone who needs full control
- **When to use:** Carefully! You usually don't want to give ALL to regular users

---

**`GRANT SELECT, INSERT, UPDATE ON Student TO data_entry_user;`**
- **What:** Gives three specific permissions — the user can read, add, and modify data
- **What they CANNOT do:** DELETE, ALTER, DROP
- **Why written:** "Data entry" staff should be able to add/update student records but never delete them or change the structure — this is the **Principle of Least Privilege** in action

---

**`GRANT SELECT ON Student TO PUBLIC;`**
- **What:** Gives SELECT permission to **every user** in the database, including future ones
- **Why written:** Shows PUBLIC keyword — useful for tables like "lookup tables" that everyone needs to read (e.g., list of countries, list of departments)
- **Use carefully:** This means ANYONE with database access can read the table

---

**`GRANT SELECT ON Student TO teacher WITH GRANT OPTION;`**
- **What:** Gives teacher the SELECT permission AND the ability to grant that same permission to other users
- **Without GRANT OPTION:** Teacher can query Student but cannot give that access to others
- **With GRANT OPTION:** Teacher can also do: `GRANT SELECT ON Student TO another_user;`
- **Why written:** Shows delegation of privileges — useful when a department head should be able to give their team access

---

## 🔹 Query Block 12 — REVOKE

```sql
REVOKE SELECT ON Student FROM teacher;
REVOKE ALL PRIVILEGES ON Student FROM data_entry_user;
REVOKE GRANT OPTION FOR SELECT ON Student FROM teacher;
```

### Line-by-line explanation:

---

**`REVOKE SELECT ON Student FROM teacher;`**
- **What:** Takes away the `SELECT` permission from `teacher` on the `Student` table
- **After this:** If teacher tries to run `SELECT * FROM Student` → Error: "Access Denied"
- **Why written:** Shows how to remove permissions when an employee changes roles or leaves

---

**`REVOKE ALL PRIVILEGES ON Student FROM data_entry_user;`**
- **What:** Removes EVERY permission the data_entry_user had on Student in one command
- **After this:** They cannot do anything on that table
- **Why written:** Efficient way to completely revoke access without listing every individual permission

---

**`REVOKE GRANT OPTION FOR SELECT ON Student FROM teacher;`**
- **What:** Removes teacher's ability to FORWARD the SELECT permission to others, but **keeps their own SELECT permission** intact
- **After this:** Teacher can still do `SELECT * FROM Student` — but cannot grant that access to others
- **Why written:** Fine-grained control — remove delegation without removing the base privilege

---

# 4. TCL Queries

## 🔹 Query Block 13 — COMMIT

```sql
BEGIN TRANSACTION;

UPDATE Account SET Balance = Balance - 5000 WHERE ID = 'Raju';
UPDATE Account SET Balance = Balance + 5000 WHERE ID = 'Priya';

COMMIT;
```

### What does this entire block do?
This represents a **bank transfer of ₹5000 from Raju to Priya** — wrapped in a transaction.

### Line-by-line:

| Line | What it does | Why it's needed |
|------|-------------|-----------------|
| `BEGIN TRANSACTION;` | Marks the start of a transaction — all following operations are a single unit | Everything that follows must either ALL succeed or ALL fail |
| `UPDATE ... Balance - 5000 WHERE ID = 'Raju'` | Deducts ₹5000 from Raju's account | First half of the transfer |
| `UPDATE ... Balance + 5000 WHERE ID = 'Priya'` | Adds ₹5000 to Priya's account | Second half of the transfer |
| `COMMIT;` | Makes BOTH changes **permanent** in the database | Without COMMIT, changes exist only temporarily — another session can't see them |

### Why was this written in the notes?
To illustrate why transactions and TCL exist. If the system crashes after Line 2 (deducted from Raju) but before Line 3 (credited to Priya), the transaction would **automatically ROLLBACK** — Raju's money returns. Without a transaction, the money would simply vanish.

---

## 🔹 Query Block 14 — ROLLBACK

```sql
BEGIN TRANSACTION;

UPDATE Student SET Age = -5 WHERE StudentID = 101;  -- Oops! Wrong value

ROLLBACK;
```

### Line-by-line:

| Line | What it does |
|------|-------------|
| `BEGIN TRANSACTION;` | Start of the transaction block |
| `UPDATE Student SET Age = -5 WHERE StudentID = 101;` | Sets Age to -5 (clearly wrong — age can't be negative). But the DBMS allows it temporarily since the CHECK constraint wasn't defined. |
| `ROLLBACK;` | **Undoes everything** since BEGIN TRANSACTION. Student 101's age is restored to its original value. |

### Why was this written?
To show the safety net of transactions. If you make a mistake (wrong value, wrong WHERE clause, anything), you can ROLLBACK before committing — nothing is permanently saved yet.

### Real-world analogy:
`BEGIN TRANSACTION` is like drafting a document.
`COMMIT` is like clicking "Publish/Send".
`ROLLBACK` is like clicking "Discard Draft".

---

## 🔹 Query Block 15 — SAVEPOINT

```sql
BEGIN TRANSACTION;

INSERT INTO Student VALUES (201, 'Test1', 20, ...);
SAVEPOINT sp1;   -- Checkpoint 1

INSERT INTO Student VALUES (202, 'Test2', 21, ...);
SAVEPOINT sp2;   -- Checkpoint 2

INSERT INTO Student VALUES (203, 'BadData', -5, ...);  -- Problem!

ROLLBACK TO sp2;  -- Undo only the last insert

COMMIT;  -- Save the first two inserts permanently
```

### What does each line do?

| Line | Action | State of Database |
|------|--------|------------------|
| `BEGIN TRANSACTION` | Start | No changes yet |
| First `INSERT` | Adds student 201 | 201 added (not committed) |
| `SAVEPOINT sp1` | Creates checkpoint A | Can roll back to here |
| Second `INSERT` | Adds student 202 | 201 and 202 added |
| `SAVEPOINT sp2` | Creates checkpoint B | Can roll back to here |
| Third `INSERT` | Attempts to add student 203 with Age=-5 | 201, 202, 203 present |
| `ROLLBACK TO sp2` | Undo everything since sp2 | Back to: only 201 and 202 |
| `COMMIT` | Make 201 and 202 permanent | Done — only 201, 202 are saved |

### Why was this written?
To show **partial rollbacks** — you don't always have to undo EVERYTHING. Savepoints let you create checkpoints so you can roll back to a specific point, keeping earlier work safe.

### Real use case:
```
Scenario: Loading 1,000 rows in batches of 100.
Every 100 rows: SET SAVEPOINT batch_N;
If row 450 fails: ROLLBACK TO batch_400 (not all the way back to 0!)
```

---

# 5. DBA Queries

## 🔹 Query Block 16 — DBA Creating Users and Granting Access

```sql
CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'pass123';
CREATE USER 'analyst'@'localhost' IDENTIFIED BY 'securepass';

GRANT SELECT ON Hospital.Patient TO 'receptionist'@'localhost';
GRANT SELECT, INSERT, UPDATE ON Hospital.Patient TO 'analyst'@'localhost';
```

### Line-by-line:

**`CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'pass123';`**
- **What:** Creates a new database user account
- `'receptionist'` → the username
- `@'localhost'` → this user can only connect from the same machine (localhost). For network access: `@'%'` allows from anywhere
- `IDENTIFIED BY 'pass123'` → sets their password
- **Why written:** Shows the DBA's first step when onboarding a new staff member — create their database account

**`GRANT SELECT ON Hospital.Patient TO 'receptionist'@'localhost';`**
- **`Hospital.Patient`** = the `Patient` table inside the `Hospital` database (fully qualified table name)
- **What:** Receptionist can now read patient data (`SELECT`) but nothing else
- **Why written:** Demonstrates real hospital access control — receptionists need to look up patients but shouldn't be able to delete them

---

## 🔹 Query Block 17 — Performance Tuning (CREATE INDEX, EXPLAIN, REBUILD)

```sql
CREATE INDEX idx_student_name ON Student(Name);

EXPLAIN SELECT * FROM Student WHERE Name = 'Raju';

ALTER INDEX idx_student_name ON Student REBUILD;
```

### Line-by-line:

---

**`CREATE INDEX idx_student_name ON Student(Name);`**
- **What:** Creates an **index** on the `Name` column of the `Student` table
- An index is like a book's index — instead of scanning every page (every row), you jump directly to where "Raju" is
- **`idx_student_name`** = name we give the index (we can use this later to drop or rebuild it)
- **Why written:** Shows a DBA tool — when queries on `WHERE Name = 'Raju'` are slow (full table scan), create an index to make them fast (index scan)

**Before index:** `WHERE Name = 'Raju'` scans all 1 million student rows → **slow**
**After index:** DBMS jumps directly to all rows with Name='Raju' → **fast**

---

**`EXPLAIN SELECT * FROM Student WHERE Name = 'Raju';`**
- **What:** Doesn't execute the query — instead shows the **query execution plan**
- The plan tells you HOW the DBMS intends to retrieve the data (which index it uses, how many rows it'll scan)
- **Why written:** Used by DBAs to diagnose slow queries. If EXPLAIN shows "Full Table Scan" instead of "Index Scan", it means no index is being used — time to add one

**Sample EXPLAIN output:**
```
+----+-------------+---------+------+------------------+------------------+-------+-------+------+
| id | select_type | table   | type | possible_keys    | key              | rows  | Extra |
+----+-------------+---------+------+------------------+------------------+-------+-------+------+
| 1  | SIMPLE      | Student | ref  | idx_student_name | idx_student_name | 1     |       |
+----+-------------+---------+------+------------------+------------------+-------+-------+------+
→ "type: ref" and "key: idx_student_name" = index IS being used ✅
```

---

**`ALTER INDEX idx_student_name ON Student REBUILD;`**
- **What:** Rebuilds (reorganizes) the index from scratch
- Over time, as data is inserted/deleted/updated, indexes become **fragmented** (like a messy filing cabinet)
- Rebuilding compacts and reorganizes the index for optimal performance
- **Why written:** Shows DBA maintenance task — indexes need periodic rebuilding, especially after large data changes

---

## 🔹 Query Block 18 — Integrity Constraints (Inline Constraint Definitions)

```sql
PRIMARY KEY (StudentID)
FOREIGN KEY (CourseID) REFERENCES Course(CourseID)
CHECK (Age >= 18 AND Age <= 60)
Name VARCHAR(50) NOT NULL
Email VARCHAR(100) UNIQUE
Status VARCHAR(10) DEFAULT 'Active'
```

### These are not complete queries — they are **constraint snippets** used inside CREATE TABLE or ALTER TABLE

| Constraint | What it enforces | What happens if violated |
|-----------|-----------------|-------------------------|
| `PRIMARY KEY (StudentID)` | StudentID must be unique and NOT NULL | INSERT rejected with "Duplicate entry" or "NULL not allowed" |
| `FOREIGN KEY (CourseID) REFERENCES Course(CourseID)` | CourseID must exist in Course table | INSERT/UPDATE rejected with "Foreign key constraint fails" |
| `CHECK (Age >= 18 AND Age <= 60)` | Age must be 18-60 | INSERT/UPDATE rejected with "Check constraint violated" |
| `NOT NULL` on Name | Name cannot be empty/null | INSERT rejected with "Column cannot be null" |
| `UNIQUE` on Email | No two students share the same email | INSERT rejected with "Duplicate entry for key 'Email'" |
| `DEFAULT 'Active'` | If no Status given, automatically set to 'Active' | INSERT succeeds — Status gets 'Active' automatically |

### Why were these written?
To show what the DBA configures as integrity constraints — the DBMS automatically enforces these rules on every INSERT and UPDATE, no application code needed.

---

# 6. Data Dictionary Queries

## 🔹 Query Block 19 — INFORMATION_SCHEMA Queries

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

### What is INFORMATION_SCHEMA?
`INFORMATION_SCHEMA` is the **Data Dictionary** exposed as a set of read-only views that you can query just like regular tables. It contains metadata — information about your database's own structure.

### Line-by-line:

---

**Query 1: See all tables**
```sql
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'UniversityDB';
```
- **What:** Lists the names of all tables in the `UniversityDB` database
- **`TABLE_SCHEMA`** = the database name (MySQL calls databases "schemas")
- **Why useful:** When you join a new project and need to explore an unfamiliar database — this shows you every table that exists
- **Sample result:** `Student, Course, Enrollment, Professor, Department`

---

**Query 2: See all columns of a table**
```sql
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Student';
```
- **What:** Shows every column in the `Student` table, its data type, and whether it can be NULL
- **Why useful:** When you forget the structure of a table — this tells you every column's name and type
- **Sample result:**

```
COLUMN_NAME | DATA_TYPE | IS_NULLABLE
------------+-----------+------------
StudentID   | int       | NO
Name        | varchar   | NO
Age         | int       | YES
Email       | varchar   | YES
```

---

**Query 3: See all constraints**
```sql
SELECT CONSTRAINT_NAME, CONSTRAINT_TYPE
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_NAME = 'Student';
```
- **What:** Shows every constraint defined on the `Student` table
- **Why useful:** To see what rules are in place — useful before trying to modify the table or insert data
- **Sample result:**

```
CONSTRAINT_NAME     | CONSTRAINT_TYPE
--------------------+----------------
PRIMARY             | PRIMARY KEY
Email               | UNIQUE
chk_age             | CHECK
fk_student_course   | FOREIGN KEY
```

---

**Query 4: See user privileges**
```sql
SELECT GRANTEE, PRIVILEGE_TYPE, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLE_PRIVILEGES;
```
- **What:** Lists who has been granted what permissions on which tables
- **Why useful:** Security audit — DBA can check if any user has been given more access than they should
- **Sample result:**

```
GRANTEE        | PRIVILEGE_TYPE | TABLE_NAME
---------------+----------------+-----------
'teacher'@...  | SELECT         | Student
'analyst'@...  | SELECT         | Student
'analyst'@...  | INSERT         | Student
'analyst'@...  | UPDATE         | Student
```

---

# 7. Practice Answer Queries

## 🔹 Query Block 20 — Practice Q1: DDL and DML Examples

```sql
-- DDL Example 1: Creating a table (defines structure)
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Age INT
);

-- DDL Example 2: Adding a new column to existing table
ALTER TABLE Student ADD COLUMN Email VARCHAR(100) UNIQUE;

-- DML Example 1: Inserting actual data into the table
INSERT INTO Student VALUES (101, 'Raju', 20);

-- DML Example 2: Updating existing data
UPDATE Student SET Age = 21 WHERE StudentID = 101;
```

### Why these 4 queries were written?
These are the **answer to Practice Question 1**: "What is the difference between DDL and DML? Give 2 examples of each."

They cleanly demonstrate:
- **DDL = affects structure** (CREATE makes the table, ALTER adds a column)
- **DML = affects data** (INSERT adds a row, UPDATE modifies a row)

---

## 🔹 Query Block 21 — Practice Q7: DELETE vs TRUNCATE vs DROP

```sql
-- DELETE: Remove only failed students (surgical, reversible)
DELETE FROM Student WHERE CGPA < 4.0;

-- TRUNCATE: Clear all test data before production deployment
TRUNCATE TABLE Student;

-- DROP: Database restructuring, removing obsolete table
DROP TABLE OldStudentArchive2010;
```

### Why these 3 queries?
Answer to Practice Q7: "Difference between DELETE, TRUNCATE, and DROP?"

Each query illustrates the **right real-world use case** for each command:

| Query | Best used when | Notable |
|-------|---------------|---------|
| `DELETE WHERE CGPA < 4.0` | Removing specific rows based on a condition | Can ROLLBACK if mistake |
| `TRUNCATE TABLE Student` | Wiping all test data quickly before going live | Cannot ROLLBACK — use carefully |
| `DROP TABLE OldStudentArchive2010` | Permanently removing an obsolete table | No going back — backup first |

---

## 🔹 Query Block 22 — Practice Q8: Logical Data Independence

```sql
ALTER TABLE Student ADD Email VARCHAR(100) UNIQUE;
```

**Context: This is the DDL change the DBA makes in Practice Q8.**

**Full story:**
1. The DBA adds the `Email` column — this changes the conceptual schema
2. Applications that use a VIEW (`Portal_View`) of the Student table are **not affected**
3. The VIEW only exposes `StudentID, Name, Age` — the new Email column is invisible to those apps
4. This demonstrates Logical Data Independence

**Why this tiny query mattered in Q8:**
Because this one `ALTER TABLE` command — changing the conceptual schema — was the trigger that activated the concept of Logical Data Independence.

---

## 🔹 Query Block 23 — Practice Q9: Access Control Setup

```sql
-- DBA creates account for the naive user (receptionist)
CREATE USER 'receptionist'@'localhost' IDENTIFIED BY 'password123';

-- DBA grants ONLY stored procedure access
GRANT EXECUTE ON PROCEDURE RegisterPatient TO 'receptionist'@'localhost';

-- Receptionist tries raw SQL (this FAILS):
SELECT * FROM Patient;
-- ERROR: SELECT command denied to user 'receptionist'@'localhost' for table 'Patient'

-- Complete secure setup — viewing view, not raw table:
CREATE VIEW Patient_Receptionist_View AS
SELECT PatientID, Name, AppointmentDate, DoctorID
FROM Patient;

GRANT SELECT ON Patient_Receptionist_View TO 'receptionist'@'localhost';
GRANT EXECUTE ON PROCEDURE RegisterPatient TO 'receptionist'@'localhost';
REVOKE ALL PRIVILEGES ON Patient FROM 'receptionist'@'localhost';
```

### What does this entire block demonstrate?

This is the answer to Q9: "Naive user denied from running raw SQL — what DBMS feature prevents this?"

**Purpose of each query:**

| Query | Purpose |
|-------|---------|
| `CREATE USER 'receptionist'...` | Creates the receptionist's login account |
| `GRANT EXECUTE ON PROCEDURE ...` | Gives access only to the pre-built form procedure |
| `SELECT * FROM Patient` (shown as failing) | Illustrates that without SELECT privilege, raw SQL is rejected |
| `CREATE VIEW Patient_Receptionist_View` | Creates a safe, limited view — excludes Diagnosis, MedicalHistory (private columns) |
| `GRANT SELECT ON Patient_Receptionist_View` | Receptionist can see safe columns via view |
| `REVOKE ALL PRIVILEGES ON Patient` | Double-ensures no accidental direct table access |

**The sequence demonstrates the "Principle of Least Privilege":**
> Give every user only the minimum permissions needed to do their job — nothing more.

---

# 📌 MASTER REFERENCE — All Queries at a Glance

```
╔══════════════════════════════════════════════════════════════╗
║               ALL QUERY TYPES IN DAY 2 NOTES               ║
╠══════════════════════════════════════════════════════════════╣
║  DDL  ─── CREATE TABLE   → Build structure + constraints    ║
║       ─── ALTER TABLE    → Modify existing structure        ║
║       ─── DROP TABLE/DB  → Delete structure + data          ║
║       ─── TRUNCATE TABLE → Wipe data, keep structure        ║
║       ─── RENAME TABLE   → Rename a table                   ║
╠══════════════════════════════════════════════════════════════╣
║  DML  ─── SELECT         → Read / query data                ║
║         │  ├── WHERE     → Filter rows                      ║
║         │  ├── ORDER BY  → Sort results                     ║
║         │  ├── GROUP BY  → Aggregate (group rows)           ║
║         │  ├── HAVING    → Filter groups                    ║
║         │  └── JOIN      → Combine multiple tables          ║
║       ─── INSERT         → Add new rows                     ║
║       ─── UPDATE         → Modify existing rows             ║
║       ─── DELETE         → Remove specific rows             ║
╠══════════════════════════════════════════════════════════════╣
║  DCL  ─── GRANT          → Give permission to user         ║
║       ─── REVOKE         → Remove permission from user     ║
╠══════════════════════════════════════════════════════════════╣
║  TCL  ─── BEGIN TRANSACTION → Start transaction block      ║
║       ─── COMMIT            → Finalize all changes         ║
║       ─── ROLLBACK          → Undo all since BEGIN/SP      ║
║       ─── SAVEPOINT         → Set checkpoint within txn    ║
╠══════════════════════════════════════════════════════════════╣
║  DBA  ─── CREATE USER    → New DB user account             ║
║       ─── CREATE INDEX   → Speed up query performance      ║
║       ─── EXPLAIN        → Check query execution plan      ║
║       ─── ALTER INDEX REBUILD → Fix fragmented index       ║
╠══════════════════════════════════════════════════════════════╣
║  DATA DICTIONARY                                             ║
║       ─── INFORMATION_SCHEMA.TABLES    → List all tables   ║
║       ─── INFORMATION_SCHEMA.COLUMNS   → List all columns  ║
║       ─── INFORMATION_SCHEMA.TABLE_CONSTRAINTS → Rules     ║
║       ─── INFORMATION_SCHEMA.TABLE_PRIVILEGES  → WHO→WHAT  ║
╚══════════════════════════════════════════════════════════════╝
```

---

*Companion file to DAY_02_DB_Languages_Users_FULL_NOTES.md*
*Every query explained — what it does, why it was written, what happens when run*
