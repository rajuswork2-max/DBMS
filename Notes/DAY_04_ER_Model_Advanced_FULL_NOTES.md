# 📘 DAY 4 — FULL DETAILED NOTES
## ER Model Advanced: Generalization, Specialization, Aggregation & Weak Entity
### Subject: DBMS | Inspiration: Dr. Rajiv Chopra's *"Database Management Systems"*

---

> 💡 **Mindset for today:** Day 3 gave you the basic building blocks — entities, attributes, relationships. Today you learn the **advanced design patterns** that professionals use for complex, real-world databases. These are the concepts that separate an average design from an excellent one.

---

# 🗂️ TABLE OF CONTENTS

1. [Specialization — Top-Down Approach](#1-specialization--top-down-approach)
2. [Generalization — Bottom-Up Approach](#2-generalization--bottom-up-approach)
3. [Generalization vs Specialization — Key Differences](#3-generalization-vs-specialization--key-differences)
4. [Constraints on Generalization & Specialization](#4-constraints-on-generalizationspecialization)
5. [Aggregation — Relationship Within a Relationship](#5-aggregation--relationship-within-a-relationship)
6. [Weak Entity — Deep Dive](#6-weak-entity--deep-dive)
7. [Converting ER Diagrams to Relational Tables](#7-converting-er-diagrams-to-relational-tables)
8. [ER vs UML — Comparison](#8-er-vs-uml--comparison)
9. [Full Answers to All Practice Questions](#9-full-answers-to-all-practice-questions)

---

# 1. Specialization — Top-Down Approach

## 🔍 What is Specialization?

**Specialization** is the process of taking a **general entity** and breaking it down into **more specific sub-entities (subclasses)** based on distinguishing characteristics.

> **Direction:** **Top → Down** (start with the general, move towards the specific)

> 📖 **Dr. Chopra says:** "Specialization is a refinement process. We take a broad entity and refine it into more meaningful sub-types. This directly maps to the real world — a PERSON can be specialized into EMPLOYEE or STUDENT, each with their own unique characteristics."

**Motivation:** When different subsets of an entity set have **extra attributes** or participate in **different relationships**, we specialize the entity.

---

## 📌 Core Concept — Superclass and Subclass

```
            [PERSON]           ← Superclass (more general)
                │
        ┌───────┴────────┐
        ↓                ↓
  [EMPLOYEE]         [STUDENT]  ← Subclasses (more specific)
```

| Term | Meaning |
|------|---------|
| **Superclass** | The general entity at the top (PERSON) |
| **Subclass** | The specific entity that inherits from the superclass (EMPLOYEE, STUDENT) |
| **Inheritance** | Subclasses automatically inherit all attributes and relationships of the superclass |

---

## 📌 Inheritance — What the Subclass Gets

When EMPLOYEE is a subclass of PERSON:
- **EMPLOYEE inherits** from PERSON: `PersonID`, `Name`, `Age`, `Address`
- **EMPLOYEE adds its own**: `Salary`, `Department`, `HireDate`, `Designation`

```
PERSON (Superclass):
├── PersonID  (Key)
├── Name
├── Age
└── Address

EMPLOYEE (Subclass of PERSON — inherits everything above, PLUS):
├── Salary
├── Department
└── HireDate

STUDENT (Subclass of PERSON — inherits everything above, PLUS):
├── RollNo
├── Semester
└── GPA
```

So when you query an EMPLOYEE, you effectively have all PERSON attributes AND all EMPLOYEE-specific attributes combined.

---

## 📌 Real-World Specialization Examples

**Example 1 — Banking:**
```
                    [ACCOUNT]
                        │
          ┌─────────────┼─────────────┐
          ↓             ↓             ↓
   [SAVINGS_ACC]  [CURRENT_ACC]  [LOAN_ACC]

ACCOUNT (superclass): AccountNo, Balance, OpenDate
SAVINGS_ACC adds:     InterestRate, MinBalance
CURRENT_ACC adds:     OverdraftLimit, MonthlyFee
LOAN_ACC adds:        LoanAmount, EMI, DueDate
```

**Example 2 — Hospital:**
```
                   [DOCTOR]
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
  [SURGEON]    [PHYSICIAN]    [RADIOLOGIST]

DOCTOR (superclass): DocID, Name, Qualification, Salary
SURGEON adds:        SurgeryType, OperationTheatreNo
PHYSICIAN adds:      SpecialistIn, ConsultationFee
RADIOLOGIST adds:    ScanType, EquipmentCertification
```

**Example 3 — Vehicle:**
```
                  [VEHICLE]
                      │
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
    [CAR]          [TRUCK]      [MOTORCYCLE]

VEHICLE (superclass): VehicleID, LicensePlate, Colour, EngineCC
CAR adds:             NoOfDoors, SeatCapacity, BootSpace
TRUCK adds:           LoadCapacity, NoOfAxles
MOTORCYCLE adds:      SideCarAttached, HasPillion
```

---

## 📌 ER Notation for Specialization

```
        [PERSON]
            │
           ISA           ← "ISA" triangle (EMPLOYEE IS-A PERSON)
          / △ \
         /     \
  [EMPLOYEE] [STUDENT]
```

The **triangle labeled "ISA"** (or "d" for disjoint, "o" for overlapping inside) connects the superclass to subclasses.

```
Notation inside triangle:
d = Disjoint (exclusive — entity in only ONE subclass)
o = Overlapping (entity can be in MULTIPLE subclasses)

Line to superclass:
Single line = Partial (some superclass entities don't belong to any subclass)
Double line = Total (every superclass entity must be in at least one subclass)
```

---

# 2. Generalization — Bottom-Up Approach

## 🔍 What is Generalization?

**Generalization** is the process of taking **multiple specific entity sets** that share common attributes, and combining them into a **single, more general entity**.

> **Direction:** **Bottom → Up** (start with the specific, move towards the general)

**Motivation:** When different entity sets share a lot of common attributes and relationships, it is better to generalize them to avoid redundancy.

---

## 📌 Step-by-Step Generalization Process

**Step 1: You have multiple specific entities:**
```
[CAR]           [TRUCK]          [MOTORCYCLE]
VehicleID       VehicleID        VehicleID
LicensePlate    LicensePlate     LicensePlate
Colour          Colour           Colour
EngineCC        EngineCC         EngineCC
NoOfDoors       LoadCapacity     HasSideCar
SeatCapacity    NoOfAxles        SeatCapacity
```

**Step 2: Identify common attributes:**
```
Common to ALL THREE: VehicleID, LicensePlate, Colour, EngineCC
```

**Step 3: Create a generalized entity:**
```
[VEHICLE] — contains the common attributes:
VehicleID, LicensePlate, Colour, EngineCC
```

**Step 4: Keep specific attributes in subclasses:**
```
[CAR] keeps: NoOfDoors, SeatCapacity
[TRUCK] keeps: LoadCapacity, NoOfAxles
[MOTORCYCLE] keeps: HasSideCar, SeatCapacity
```

**Result:**
```
[CAR]   [TRUCK]   [MOTORCYCLE]
   \        |        /
    ↘       ↓      ↙
        [VEHICLE]          ← Generalized entity
    VehicleID, LicensePlate, Colour, EngineCC
```

---

## 📌 More Generalization Examples

**Example 1 — University Staff:**
```
Starting point (specific entities):
[TEACHING_FACULTY]   [ADMIN_STAFF]   [SUPPORT_STAFF]

All three have: EmpID, Name, Age, Salary, JoiningDate

Generalize to:
[STAFF_MEMBER]
EmpID, Name, Age, Salary, JoiningDate

Subclasses keep unique attributes:
[TEACHING_FACULTY]: Qualification, SubjectsTaught, Publications
[ADMIN_STAFF]:      Department, JobRole, AdminClearanceLevel
[SUPPORT_STAFF]:    ShiftType, MaintenanceArea
```

**Example 2 — Financial Accounts:**
```
Starting point:
[SAVINGS_ACCOUNT]    [CHECKING_ACCOUNT]    [FD_ACCOUNT]
All three: AccountNo, Balance, HolderID, OpenDate

Generalize to:
[ACCOUNT]
AccountNo, Balance, HolderID, OpenDate

Keep specific:
[SAVINGS_ACCOUNT]: MinBalance, InterestRate
[CHECKING_ACCOUNT]: OverdraftLimit
[FD_ACCOUNT]: MaturityDate, FDAmount, Tenure
```

---

# 3. Generalization vs Specialization — Key Differences

## 📌 The Core Difference

| Aspect | Specialization | Generalization |
|--------|---------------|----------------|
| **Direction** | **Top-Down** (General → Specific) | **Bottom-Up** (Specific → General) |
| **Starting point** | One general entity | Multiple specific entities |
| **What you do** | Divide into subclasses | Combine into superclass |
| **Reason** | Subsets have extra attributes / different relationships | Multiple entities share common features |
| **Result** | Superclass + specialized subclasses | One generalized superclass |
| **ER symbol** | ISA triangle (pointing down) | ISA triangle (pointing up) |
| **Analogy** | Breaking a country into states | Combining states into a country |

## 📌 Same End Result — Different Starting Point

> **Key insight:** Both Generalization and Specialization produce the **same ER diagram structure** — a superclass connected to subclasses via an ISA relationship. The only difference is the **design process** (which direction you went).

```
Both produce:
        [SUPERCLASS]
             │
           (ISA)
           / │ \
          /  │  \
[Sub1]  [Sub2]  [Sub3]

Specialization: You started with SUPERCLASS and created Sub1, Sub2, Sub3
Generalization: You started with Sub1, Sub2, Sub3 and created SUPERCLASS
```

---

# 4. Constraints on Generalization/Specialization

There are two pairs of constraints that define the rules of the ISA hierarchy:

## 📌 Pair 1: Disjoint vs Overlapping

### 4.1 Disjoint Specialization (Exclusive)

**Rule:** An entity in the superclass can belong to **at most ONE** subclass.

**Notation:** Letter `d` inside the ISA triangle.

```
        [PERSON]
             │
           (d)           ← d = disjoint
           / \
    [EMPLOYEE]  [STUDENT]

→ A person is EITHER an employee OR a student — NEVER both at the same time
```

**Real examples of Disjoint:**
```
[ACCOUNT] → (d) → [SAVINGS, CURRENT, LOAN]
→ One account is of only one type

[SHAPE] → (d) → [CIRCLE, SQUARE, TRIANGLE]
→ A shape is exactly one type

[ANIMAL] → (d) → [MAMMAL, BIRD, REPTILE, AMPHIBIAN]
→ An animal belongs to exactly one classification
```

---

### 4.2 Overlapping Specialization (Inclusive)

**Rule:** An entity in the superclass can belong to **more than one** subclass simultaneously.

**Notation:** Letter `o` inside the ISA triangle.

```
        [PERSON]
             │
           (o)           ← o = overlapping
           / \
  [EMPLOYEE]  [STUDENT]

→ A person CAN be both an employee AND a student simultaneously
   (e.g., Raju works part-time and studies full-time)
```

**Real examples of Overlapping:**
```
[EMPLOYEE] → (o) → [MANAGER, ENGINEER, CONSULTANT]
→ An employee can be a manager AND an engineer

[VEHICLE] → (o) → [SPORTS_VEHICLE, LUXURY_VEHICLE, OFF_ROAD_VEHICLE]
→ A car like Ferrari Daytona can be BOTH sports AND luxury

[STUDENT] → (o) → [SCHOLARSHIP_HOLDER, SPORTS_STUDENT, HOSTEL_STUDENT]
→ A student can hold a scholarship AND be a sports student AND stay in hostel
```

---

## 📌 Pair 2: Total vs Partial

### 4.3 Total Specialization (Mandatory)

**Rule:** Every entity in the superclass **MUST** belong to at least one subclass. No entity can exist in the superclass without being in a subclass.

**Notation:** Double line between superclass and ISA triangle.

```
      [PERSON]
     ═════════        ← double line = total
          │
        (ISA)
         / \
[EMPLOYEE]  [STUDENT]

→ Every PERSON entry MUST be either an Employee or a Student (or both, if overlapping)
→ A PERSON who is neither an Employee nor Student cannot exist in the DB
```

**Real examples of Total:**
```
[ANIMAL] (total) → [WILD_ANIMAL, DOMESTIC_ANIMAL]
→ Every animal must be either wild or domestic (there's no "other")

[SHAPE] (total) → [2D_SHAPE, 3D_SHAPE]
→ Every shape must be either 2D or 3D
```

---

### 4.4 Partial Specialization (Optional)

**Rule:** Some entities in the superclass **may not** belong to any subclass.

**Notation:** Single line between superclass and ISA triangle.

```
      [PERSON]
     ─────────        ← single line = partial
          │
        (ISA)
         / \
[EMPLOYEE]  [STUDENT]

→ Some PERSON records are neither employees nor students
  (e.g., a retired person, a child, a visitor in the system)
→ Those records exist only in the PERSON table (no subclass)
```

---

## 📌 The 4-Type Combination Table

| Combination | Meaning | Example |
|-------------|---------|---------|
| **Disjoint + Total** | Every entity must be in exactly ONE subclass | Every TRIANGLE must be Equilateral, Isosceles, or Scalene — one only |
| **Disjoint + Partial** | Entity is in ONE or NO subclass | PERSON can be Employee or Student or neither (retired people) |
| **Overlapping + Total** | Entity must be in at least ONE subclass, can be in many | Every VEHICLE must be at least one type (Car/Bus/Truck), can be multiple |
| **Overlapping + Partial** | Entity may be in multiple subclasses or none | EMPLOYEE may be a Manager, Consultant, both, or neither |

---

## 📌 Complete Specialization Notation Summary

```
        [SUPERCLASS]
        ──────────         ← Partial (single) / Total (double) connection
              │
          ┌──ISA──┐
          │  d/o  │        ← d = disjoint / o = overlapping
          └───────┘
           /     \
     [Sub1]       [Sub2]
```

---

# 5. Aggregation — Relationship Within a Relationship

## 🔍 The Problem Aggregation Solves

In standard ER modeling, **relationships can only exist between entities** — not between a relationship and another entity.

**But what if you need exactly that?**

**Scenario:**
```
Problem: "Which MANAGER supervises which EMPLOYEE-PROJECT assignment?"

The "assignment" is already captured by the relationship:
EMPLOYEE ─◇ WORKS_ON ◇─ PROJECT

But now we need a MANAGER to be related to this entire "assignment" (relationship) — not just to EMPLOYEE or PROJECT individually.
```

You can NOT draw a line from `MANAGER` directly to the `WORKS_ON` diamond — ER rules don't allow it.

---

## 🔍 The Solution — Aggregation

**Aggregation** treats an **entire relationship set (along with its associated entities) as a single higher-level entity** — essentially boxing it up so it can participate in another relationship.

> 📖 **Dr. Chopra says:** "Aggregation is used when a relationship itself needs to be related to another entity. We abstract the relationship and its entities into a higher-level entity, which then participates in another relationship."

---

## 📌 Aggregation — Step by Step

**Step 1: You have a basic relationship:**
```
[EMPLOYEE] ─────◇ WORKS_ON ◇───── [PROJECT]
```

**Step 2: You need a MANAGER to be related to each EMPLOYEE-PROJECT assignment:**

**Step 3: Box the relationship + entities into an aggregate:**
```
┌──────────────────────────────────────────┐
│            AGGREGATION BLOCK             │
│   [EMPLOYEE] ──◇ WORKS_ON ◇── [PROJECT]  │
└──────────────────────┬───────────────────┘
                       │
                  ◇ SUPERVISED_BY ◇
                       │
                   [MANAGER]
```

The dashed box represents the **aggregated entity** — it is now treated as a single entity that can participate in the `SUPERVISED_BY` relationship with `MANAGER`.

---

## 📌 Adding Attributes to Aggregation

The `SUPERVISED_BY` relationship (between the aggregation and MANAGER) can also have attributes:

```
┌──────────────────────────────────────────┐
│   [EMPLOYEE] ──◇ WORKS_ON ◇── [PROJECT]  │
│                    │                     │
│                  Hours ← attribute of    │
│                          WORKS_ON        │
└──────────────────────┬───────────────────┘
                       │
               ◇ SUPERVISED_BY ◇
                       │       │
                   [MANAGER]  EvaluationScore  ← attribute of SUPERVISED_BY
                              SupervisionDate
```

---

## 📌 When to Use Aggregation?

**Use Aggregation when:**
1. A relationship itself needs to participate in another relationship
2. You cannot directly connect an entity to a relationship (ER rules don't allow it)
3. Adding the extra relationship to one of the existing entities doesn't make semantic sense

**More Real Examples:**

**Example 1 — Company Project Reviews:**
```
Problem: "A REVIEWER reviews an EMPLOYEE's work on a PROJECT"
→ The review is about the EMPLOYEE-PROJECT relationship, not just EMPLOYEE or PROJECT alone

Solution:
┌─────────────────────────────────────┐
│  [EMPLOYEE] ─◇ WORKS_ON ◇─ [PROJECT] │
└──────────────────┬──────────────────┘
                   │
           ◇ REVIEWED_BY ◇
                   │         │
             [REVIEWER]   ReviewDate
                          Comments
                          Rating
```

**Example 2 — Hospital Treatment Management:**
```
Problem: "INSURANCE covers a specific DOCTOR-PATIENT treatment"
→ The insurance is not just for the patient — it covers the specific TREATMENT (the relationship between doctor and patient)

Solution:
┌──────────────────────────────────────────┐
│  [DOCTOR] ──◇ TREATS ◇── [PATIENT]       │
│                  │                       │
│             Diagnosis                   │
│             TreatmentDate               │
└──────────────────┬───────────────────────┘
                   │
          ◇ COVERED_BY ◇
                   │         │
            [INSURANCE]   ClaimAmount
                          CoverageType
```

---

## 📌 Aggregation vs Ternary Relationship

A common question: "Can't we just use a ternary relationship instead?"

| Feature | Ternary Relationship | Aggregation |
|---------|---------------------|-------------|
| **When to use** | When 3 entities are all directly related to each other | When 2 entities already have a relationship, and that relationship needs to connect to another entity |
| **Captures** | Direct 3-way association | Association between an association and an entity |
| **Example** | Supplier-Part-Project (all three are independent) | Manager who supervises Employee-Project assignment (assignment already exists as a relationship) |
| **Semantics** | All three are equal players | Two entities + their relationship form a unit; another entity relates to that unit |

---

# 6. Weak Entity — Deep Dive

(Revisited from Day 3 — now covering everything completely)

## 🔍 Full Definition

A **Weak Entity** is an entity that:
- **Has no primary key of its own**
- **Cannot exist without** its associated strong (owner) entity
- Is **identified by** combining its **Partial Key (Discriminator)** with its **owner entity's Primary Key**
- Is connected to its owner via an **Identifying Relationship**

---

## 📌 Complete Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Weak Entity** | Entity with no own PK, depends on owner | DEPENDENT, ORDER_ITEM, ROOM |
| **Owner Entity (Identifying Entity)** | The strong entity that the weak entity depends on | EMPLOYEE, ORDER, HOTEL |
| **Partial Key (Discriminator)** | Attribute(s) that partially identify the weak entity within one owner | DependentName, ItemNo, RoomNo |
| **Identifying Relationship** | The relationship connecting weak entity to its owner | HAS, CONTAINS, INCLUDES |
| **Full Key** | `Partial Key + Owner's PK` — uniquely identifies the weak entity globally | (EmpID + DependentName) |

---

## 📌 Deep Example 1 — EMPLOYEE and DEPENDENT

**Scenario:** A company tracks employee dependents (family members) for insurance purposes.

```
[EMPLOYEE]                        ╔══DEPENDENT══╗
EmpID (PK)   ══════◈ HAS ◈══════  DependentName (Partial Key)
Name                              Relationship
Salary                            DOB
Department                        Age
```

**Why DEPENDENT is a Weak Entity:**

1. **No own PK:**
   - `DependentName` alone is NOT unique. Two different employees can both have a child named "Rohan". So "Rohan" alone can't identify a specific dependent.

2. **Existence dependency:**
   - If Employee with EmpID=101 leaves the company and their record is deleted, all their dependents are meaningless and should also be deleted.

3. **Partial Key:**
   - `DependentName` is the **discriminator** — it distinguishes dependents within a SINGLE employee's family
   - Employee 101's children: Rohan, Priya → DependentName distinguishes them WITHIN this employee

4. **Full Key = (EmpID + DependentName):**
   - (101, "Rohan") → Rohan who depends on Employee 101
   - (202, "Rohan") → Different Rohan, depends on Employee 202
   - Now globally unique!

**In Database:**
```sql
CREATE TABLE DEPENDENT (
    EmpID          INT,
    DependentName  VARCHAR(50),
    Relationship   VARCHAR(20),   -- Child, Spouse, Parent
    DOB            DATE,
    PRIMARY KEY (EmpID, DependentName),    -- Composite PK using owner's PK + partial key
    FOREIGN KEY (EmpID) REFERENCES EMPLOYEE(EmpID) ON DELETE CASCADE
    -- ON DELETE CASCADE: If employee is deleted, all their dependents are auto-deleted
);
```

---

## 📌 Deep Example 2 — ORDER and ORDER_ITEM

**Scenario:** An e-commerce order contains multiple items (products).

```
[ORDER]                           ╔══ORDER_ITEM══╗
OrderID (PK)   ════◈ CONTAINS ◈══ ItemLineNo (Partial Key)
CustomerID                        ProductID
OrderDate                         Quantity
TotalAmount                       UnitPrice
                                  Subtotal
```

**Why ORDER_ITEM is a Weak Entity:**
- `ItemLineNo` (1, 2, 3...) alone is NOT unique — every order has items 1, 2, 3...
- An ORDER_ITEM without an ORDER is meaningless (can't exist)
- Full Key = `OrderID + ItemLineNo`

**In Database:**
```sql
CREATE TABLE ORDER_ITEM (
    OrderID     INT,
    ItemLineNo  INT,    -- 1, 2, 3... within this order
    ProductID   INT,
    Quantity    INT,
    UnitPrice   DECIMAL(10,2),
    PRIMARY KEY (OrderID, ItemLineNo),         -- Composite PK
    FOREIGN KEY (OrderID) REFERENCES ORDER(OrderID) ON DELETE CASCADE,
    FOREIGN KEY (ProductID) REFERENCES PRODUCT(ProductID)
);
```

---

## 📌 More Weak Entity Examples

| Weak Entity | Owner (Strong) | Partial Key | Full Key | Why weak? |
|-------------|---------------|-------------|----------|-----------|
| `DEPENDENT` | `EMPLOYEE` | DependentName | EmpID + DependentName | No meaning without employee |
| `ORDER_ITEM` | `ORDER` | ItemLineNo | OrderID + ItemLineNo | Item is part of an order |
| `ROOM` | `HOTEL` | RoomNo | HotelID + RoomNo | Room 101 exists in context of hotel |
| `QUESTION` | `EXAM` | QuestionNo | ExamID + QuestionNo | Question belongs to specific exam |
| `SEAT` | `FLIGHT` | SeatNo | FlightNo + SeatNo | Seat exists within a flight |
| `FLOOR` | `BUILDING` | FloorNo | BuildingID + FloorNo | Floor exists within building |
| `CHAPTER` | `BOOK` | ChapterNo | BookID + ChapterNo | Chapter belongs to a book |

---

## 📌 Cascade Operations — What Happens When Owner is Deleted

Since weak entities **depend on** their owner, the database should automatically handle deletions:

```sql
-- ON DELETE CASCADE: Delete owner → auto-delete all weak entities
FOREIGN KEY (EmpID) REFERENCES EMPLOYEE(EmpID) ON DELETE CASCADE;

-- ON DELETE RESTRICT (default): Prevent deletion if weak entities exist
FOREIGN KEY (EmpID) REFERENCES EMPLOYEE(EmpID) ON DELETE RESTRICT;
-- This would BLOCK deleting an employee if they have dependents
```

---

# 7. Converting ER Diagrams to Relational Tables

## 🔍 Why This Matters

After designing the ER diagram (conceptual design), you must convert it into actual relational tables (logical design) before writing SQL. This is a **systematic, rule-based process** — not guesswork.

> 📖 **Dr. Chopra's rule:** "Every entity becomes a table. Every attribute becomes a column. Every relationship becomes either a foreign key or a separate table."

---

## 📌 Rule 1 — Strong Entity → Table

**Rule:** Each strong entity set becomes a separate table. Attributes become columns. The key attribute becomes the Primary Key.

**Example:**
```
ER: STUDENT(RollNo, Name, Email, Age)

SQL:
CREATE TABLE Student (
    RollNo  INT          PRIMARY KEY,
    Name    VARCHAR(100) NOT NULL,
    Email   VARCHAR(100) UNIQUE,
    Age     INT          CHECK(Age > 0)
);
```

**Composite attributes:** Each sub-attribute becomes a separate column:
```
ER: STUDENT has composite attribute Address {Street, City, State, Pin}

SQL:
CREATE TABLE Student (
    RollNo  INT PRIMARY KEY,
    Name    VARCHAR(100),
    Street  VARCHAR(100),    -- sub-attributes of Address
    City    VARCHAR(50),
    State   VARCHAR(50),
    Pin     VARCHAR(6)
);
```

**Derived attributes:** Do NOT store them — calculate when needed:
```
ER: STUDENT has derived attribute Age (from DateOfBirth)

SQL:
CREATE TABLE Student (
    RollNo      INT PRIMARY KEY,
    Name        VARCHAR(100),
    DateOfBirth DATE           -- Store DOB, NOT Age
    -- Calculate Age in queries: TIMESTAMPDIFF(YEAR, DateOfBirth, CURDATE())
);
```

**Multi-valued attributes:** Create a separate table:
```
ER: STUDENT has multi-valued attribute PhoneNumbers

SQL:
CREATE TABLE StudentPhone (
    RollNo      INT,
    PhoneNumber VARCHAR(15),
    PRIMARY KEY (RollNo, PhoneNumber),
    FOREIGN KEY (RollNo) REFERENCES Student(RollNo)
);
```

---

## 📌 Rule 2 — Weak Entity → Table

**Rule:** Weak entity becomes a table with its Partial Key + Owner's Primary Key forming the composite primary key. Owner's PK is also a Foreign Key with CASCADE.

**Example:**
```
ER: DEPENDENT (DependentName, DOB, Relationship)
    Weak entity of EMPLOYEE, Partial Key = DependentName

SQL:
CREATE TABLE DEPENDENT (
    EmpID          INT,
    DependentName  VARCHAR(50),
    DOB            DATE,
    Relationship   VARCHAR(20),
    PRIMARY KEY (EmpID, DependentName),   -- Composite PK
    FOREIGN KEY (EmpID) REFERENCES EMPLOYEE(EmpID) ON DELETE CASCADE
);
```

---

## 📌 Rule 3 — 1:1 Relationship → Foreign Key

**Rule:** Add the Primary Key of one entity as a Foreign Key in the other table. Choose the side that has **Total Participation** (every entity must participate) to hold the FK, so it can be NOT NULL.

**Example:**
```
ER: EMPLOYEE manages DEPARTMENT (1:1)
    Every DEPARTMENT must have a MANAGER (total for DEPARTMENT)
    Not every EMPLOYEE is a manager (partial for EMPLOYEE)

→ Put ManagerID (FK to EMPLOYEE) in the DEPARTMENT table:

CREATE TABLE DEPARTMENT (
    DeptID    INT PRIMARY KEY,
    DeptName  VARCHAR(100),
    ManagerID INT UNIQUE NOT NULL,           -- Total + 1:1 = UNIQUE + NOT NULL
    FOREIGN KEY (ManagerID) REFERENCES EMPLOYEE(EmpID)
);
```

**Alternatively (if 1:1 and both partial):** Merge into one table if the relationship is very tight:
```sql
-- Merge PERSON and PASSPORT into one table if every person has exactly one passport:
CREATE TABLE PERSON_DETAILS (
    PersonID     INT PRIMARY KEY,
    Name         VARCHAR(100),
    PassportNo   VARCHAR(20) UNIQUE   -- Passport attributes merged in
);
```

---

## 📌 Rule 4 — 1:N Relationship → Foreign Key on N Side

**Rule:** Add the Primary Key of the "1" side entity as a Foreign Key in the "N" side table.

**Example:**
```
ER: DEPARTMENT has EMPLOYEES (1:N)
    One department, many employees
    Each employee belongs to one department

→ Add DeptID (FK) to EMPLOYEE table (the N side):

CREATE TABLE EMPLOYEE (
    EmpID   INT PRIMARY KEY,
    Name    VARCHAR(100),
    Salary  DECIMAL(10,2),
    DeptID  INT,                        -- FK on the N side
    FOREIGN KEY (DeptID) REFERENCES DEPARTMENT(DeptID)
);
```

**Memory trick:** "FK goes on the MANY side" — the many employees each store which one department they belong to.

---

## 📌 Rule 5 — M:N Relationship → New Junction Table

**Rule:** Create a brand-new table containing the primary keys of BOTH entities. Together they form the composite primary key of the junction table.

**Example:**
```
ER: STUDENT enrolls in COURSE (M:N)
    Relationship attributes: Semester, Marks

SQL:
CREATE TABLE ENROLLMENT (
    RollNo    INT,
    CourseID  INT,
    Semester  VARCHAR(20),              -- Relationship attribute
    Marks     DECIMAL(5,2),             -- Relationship attribute
    PRIMARY KEY (RollNo, CourseID),     -- Composite PK
    FOREIGN KEY (RollNo)   REFERENCES STUDENT(RollNo),
    FOREIGN KEY (CourseID) REFERENCES COURSE(CourseID)
);
```

---

## 📌 Rule 6 — Generalization/Specialization → Tables

**There are 3 approaches:**

### Approach A: Table for each entity (including superclass)
```sql
CREATE TABLE PERSON (
    PersonID INT PRIMARY KEY,
    Name VARCHAR(100),
    Age INT
);

CREATE TABLE EMPLOYEE (
    PersonID INT PRIMARY KEY,      -- Also FK to PERSON
    Salary DECIMAL(10,2),
    Department VARCHAR(50),
    FOREIGN KEY (PersonID) REFERENCES PERSON(PersonID)
);

CREATE TABLE STUDENT (
    PersonID INT PRIMARY KEY,      -- Also FK to PERSON
    RollNo VARCHAR(20),
    GPA DECIMAL(3,2),
    FOREIGN KEY (PersonID) REFERENCES PERSON(PersonID)
);
```
✅ Best for overlapping specialization. Each subclass is a separate table.

---

### Approach B: Only subclass tables (no superclass table)
```sql
CREATE TABLE EMPLOYEE (
    PersonID   INT PRIMARY KEY,
    Name       VARCHAR(100),     -- Superclass attributes repeated
    Age        INT,
    Salary     DECIMAL(10,2),
    Department VARCHAR(50)
);

CREATE TABLE STUDENT (
    PersonID INT PRIMARY KEY,
    Name     VARCHAR(100),       -- Superclass attributes repeated
    Age      INT,
    RollNo   VARCHAR(20),
    GPA      DECIMAL(3,2)
);
```
✅ Best for total, disjoint specialization. No joins needed.
❌ Attribute duplication if shared attributes change.

---

### Approach C: One merged table with type indicator
```sql
CREATE TABLE PERSON (
    PersonID  INT PRIMARY KEY,
    Name      VARCHAR(100),
    Age       INT,
    PersonType VARCHAR(10),      -- 'EMPLOYEE' or 'STUDENT'
    -- Employee-specific:
    Salary    DECIMAL(10,2),     -- NULL for students
    Department VARCHAR(50),      -- NULL for students
    -- Student-specific:
    RollNo    VARCHAR(20),       -- NULL for employees
    GPA       DECIMAL(3,2)       -- NULL for employees
);
```
✅ Simplest — one table for everything.
❌ Many NULL values — wastes space, confusing.

---

## 📌 Complete ER to Table Conversion — Quick Reference

| ER Element | SQL Conversion Rule |
|-----------|---------------------|
| Strong Entity | One table; key → PRIMARY KEY |
| Weak Entity | Table with (owner PK + partial key) as composite PK; ON DELETE CASCADE |
| Simple attribute | One column |
| Composite attribute | Multiple columns (one per sub-attribute) |
| Multi-valued attribute | Separate table with entity PK + attribute value |
| Derived attribute | Not stored; computed in queries |
| 1:1 Relationship | FK in the total-participation side; add UNIQUE |
| 1:N Relationship | FK in the "N" side table |
| M:N Relationship | New junction table with composite PK |
| Relationship with attributes | Attributes go in FK table (1:N) or junction table (M:N) |
| Specialization/Generalization | Separate tables (recommended) OR merged single table |

---

# 8. ER vs UML — Comparison

## 🔍 Why Compare?

ER Diagrams are used by **database designers**. UML (Unified Modeling Language) Class Diagrams are used by **software engineers / OOP developers**. They model the same real-world concepts but use different notation.

## 📌 Complete Comparison Table

| Concept | ER Diagram | UML Class Diagram |
|---------|-----------|------------------|
| **Entity / Class** | Rectangle with name | Box with three sections (name, attributes, methods) |
| **Attribute** | Ellipse (oval) connected to entity | Listed inside the class box |
| **Key attribute** | Attribute name underlined | Marked with `<<PK>>` or underlined |
| **Relationship** | Diamond with name | Association line with label |
| **Cardinality notation** | `1`, `N`, `M` on ends of lines | `1`, `*`, `0..1`, `1..*`, `0..*` |
| **Generalization / Inheritance** | ISA triangle | Hollow arrow (empty arrowhead) pointing to superclass |
| **Multi-valued attribute** | Double ellipse ◎ | `{ordered}` or `{set}` annotation |
| **Derived attribute** | Dashed ellipse | `/` prefix before attribute name (e.g., `/age`) |
| **Weak entity** | Double rectangle | No direct equivalent (use dependency) |
| **Aggregation** | Box around relationship | Aggregation diamond on association line |
| **Composition** | Not separately defined | Filled diamond — strong ownership |

---

## 📌 Cardinality Notation Comparison

| Relationship | ER Style | UML Style |
|-------------|----------|-----------|
| One to One | `1 ─── 1` | `1 ── 1` or `0..1 ── 1` |
| One to Many | `1 ─── N` | `1 ── *` or `1 ── 1..*` |
| Many to Many | `M ─── N` | `* ── *` |
| Zero or One | Not standard | `0..1` |
| One or More | Not standard | `1..*` |

**UML is more precise** — it distinguishes between "zero or one" (optional) and "exactly one" (mandatory) directly in the notation.

---

## 📌 UML Class Diagram Example

```
┌──────────────────────────────┐
│          <<Class>>           │
│           STUDENT            │   ← Class name
├──────────────────────────────┤
│ <<PK>> StudentID: int        │   ← Key attribute
│ Name: string                 │   ← Simple attribute
│ /Age: int                    │   ← Derived attribute (/ prefix)
│ {set} PhoneNumbers: string   │   ← Multi-valued attribute
│ Address: Address             │   ← Composite attribute (ref to another class)
├──────────────────────────────┤
│ register(): void             │   ← Methods (not in ER)
│ getGPA(): float              │
└──────────────────────────────┘
```

---

# 9. Full Answers to All Practice Questions

## ✅ Easy Questions

---

### Q1. What is the difference between Generalization and Specialization?

**Answer:**

| Aspect | Specialization | Generalization |
|--------|---------------|----------------|
| **Direction** | Top-Down (General → Specific) | Bottom-Up (Specific → General) |
| **Process** | Start with one general entity, create specific subclasses | Start with multiple specific entities, find common attributes, create a general superclass |
| **Purpose** | To capture distinguishing features of subsets | To eliminate redundancy when multiple entities share attributes |
| **Design trigger** | "Some members of this entity set have extra attributes that others don't" | "These separate entities have too many attributes in common" |
| **Result** | New subclasses below the original entity | New superclass above the original entities |
| **ER Symbol direction** | ISA triangle with arrows going DOWN | ISA triangle with arrows going UP |

**Analogy:**
- **Specialization** = You have "Fruit" and you divide it into Mango, Apple, Banana (top-down)
- **Generalization** = You have Mango, Apple, Banana and you realize they're all Fruits so you create the Fruit concept (bottom-up)

**Key Fact:** Both produce the **same ER diagram structure** — the difference is only in the design approach, not the final result.

---

### Q2. What is a Partial Key? Give an example.

**Answer:**

A **Partial Key** (also called **Discriminator**) is an attribute of a weak entity that **partially identifies** it within the set of entities related to the same owner entity.

**Key properties:**
- Unique **within the context of one owner** (not globally unique)
- Combined with the owner's Primary Key → forms the **Full Key** (globally unique)
- Represented in ER diagram with a **dashed underline** (unlike regular key attributes which have solid underlines)

**Example 1 — DEPENDENT:**
```
Weak Entity: DEPENDENT
Partial Key: DependentName

Within Employee 101's family:
Rohan ← unique (Employee 101 has only one Rohan)
Priya ← unique

Across the entire database:
"Rohan" appears for Employee 101, 203, 445... → NOT unique globally

Full Key = (EmpID + DependentName):
(101, "Rohan") → Globally unique ✅
(203, "Rohan") → Different entry, also unique ✅
```

**Example 2 — ORDER_ITEM:**
```
Weak Entity: ORDER_ITEM
Partial Key: ItemLineNo (1, 2, 3...)

Within Order #501: Items 1, 2, 3 → unique within this order
Within Order #502: Also has Items 1, 2, 3 → same numbers, different order

Full Key = (OrderID + ItemLineNo)
(501, 1) → Item 1 of Order 501 → Globally unique ✅
(502, 1) → Item 1 of Order 502 → Different entry ✅
```

---

### Q3. When do you use Aggregation in ER modeling?

**Answer:**

You use **Aggregation** when:

**Primary reason:** A **relationship** needs to participate as an entity in **another relationship** — which standard ER doesn't allow.

**Specifically, use Aggregation when:**

1. **A relationship-entity connection is needed:**
   A third entity needs to be associated not with individual entities, but with the **combination** of two entities connected by a relationship.

2. **The relationship already exists and has its own meaning:**
   The existing relationship (e.g., EMPLOYEE-WORKS_ON-PROJECT) has independent significance, and now you need another relationship (MANAGER-SUPERVISED_BY-[that assignment]).

3. **A ternary relationship doesn't capture the semantics correctly:**
   If using a ternary relationship loses important meaning (e.g., the "assignment" itself has attributes and separate existence), use aggregation instead.

**When to use Ternary instead:**
If three entities are all independently and directly related (like Supplier-supplies-Part-to-Project), use a ternary relationship. No aggregation needed.

**Decision rule:**
```
Question: "Does the third entity relate to BOTH of the original entities independently?"
  → YES → Ternary relationship
  → NO, it relates to their COMBINATION (the relationship) → Aggregation
```

---

## ✅ Medium Questions

---

### Q4. ER Diagram for a Banking System with Weak Entity

**Requirements:**
- CUSTOMER(CustID, Name, Phone)
- ACCOUNT(AccountNo, Balance, Type) — Strong Entity
- TRANSACTION(TxnNo, Amount, Date) — Weak Entity, depends on ACCOUNT
- CUSTOMER owns ACCOUNT (1:N)

**ER Diagram:**

```
CustID(U)  Name   PhoneNos◎
    │        │        │
[CUSTOMER] ══1══◇ OWNS ◇══N══ [ACCOUNT]
                                  │    │    │
                              AccNo(U) Bal  Type

[ACCOUNT] ════1════◈ HAS_TXN ◈════N════ ╔TRANSACTION╗
                                         TxnNo (partial key)
                                         Amount
                                         Date
                                         Type (CREDIT/DEBIT)

Legend:
(U) = Key attribute (underlined)
◎   = Multi-valued
═══ = Total participation
─── = Partial participation
◈   = Identifying Relationship (double diamond)
╔══╗ = Weak Entity (double rectangle)
```

**Explanation of Design Decisions:**

| Decision | Reasoning |
|----------|-----------|
| TRANSACTION is weak | A transaction cannot exist without the account it belongs to; TxnNo alone isn't unique globally (every account has TxnNo 1, 2, 3...) |
| CUSTOMER has total participation in OWNS | Every customer record exists because they own (or will own) an account — a customer with no account is questionable (depends on bank policy) |
| ACCOUNT has partial participation in OWNS | An account can theoretically be created before being linked to a specific customer (e.g., joint accounts, setup in progress) |
| M:N between CUSTOMER and ACCOUNT | In reality, a customer can have multiple accounts; one account can be jointly owned by multiple customers (joint accounts) — but Question says 1:N (one customer, many accounts), so we follow that |

---

### Q5. Generalization/Specialization for University Faculty

**Scenario:** FACULTY, PART_TIME_FACULTY, and VISITING_FACULTY all share Name and EmployeeID.

**This calls for Generalization** — we take specific entities (FACULTY, PART_TIME_FACULTY, VISITING_FACULTY) and generalize them into a common entity.

**Step 1: Identify what's common:**
- Name, EmployeeID → present in ALL three types

**Step 2: Identify what's unique:**
- FACULTY: FullTimeSalary, TenureStatus, ResearchPublications, OfficeNo
- PART_TIME_FACULTY: HourlyRate, MaxHoursPerWeek, Department
- VISITING_FACULTY: HomeInstitution, VisitDuration, VisitingFellowship

**Step 3: Create Generalization:**

```
[FACULTY] + [PART_TIME_FACULTY] + [VISITING_FACULTY]
                       ↓
               [UNIVERSITY_STAFF]
               EmpID (PK), Name
               (bottom-up generalization)

Then Specialize back down:
               [UNIVERSITY_STAFF]
                     │  │
                  (d, p)         ← Disjoint and Partial
                  / ISA \
          ┌──────┤  △   ├──────┐
          ↓      └─────┘       ↓             ↓
    [FACULTY]  [PART_TIME_FACULTY]  [VISITING_FACULTY]
    FullTimeSalary  HourlyRate       HomeInstitution
    TenureStatus    MaxHrsPerWeek    VisitDuration
    Publications    Department       Fellowship
```

**Type: Disjoint + Partial:**
- **Disjoint:** A staff member is either Full-time Faculty OR Part-time OR Visiting (not more than one at a time — they have different contracts)
- **Partial:** Some staff might be classified just as UNIVERSITY_STAFF (admin who is not faculty) — not in any subclass

---

## ✅ Hard (Exam Level) Questions

---

### Q6. Convert ER to SQL Tables

**ER given:**
- STUDENT(RollNo, Name) — Strong Entity
- COURSE(CourseID, Title) — Strong Entity
- ENROLLS(RollNo, CourseID, Semester, Marks) — M:N relationship

**Full SQL Answer:**

```sql
-- Step 1: Strong Entity STUDENT
CREATE TABLE STUDENT (
    RollNo  INT          PRIMARY KEY,
    Name    VARCHAR(100) NOT NULL
);

-- Step 2: Strong Entity COURSE
CREATE TABLE COURSE (
    CourseID INT          PRIMARY KEY,
    Title    VARCHAR(200) NOT NULL
);

-- Step 3: M:N Relationship ENROLLS → Junction Table
-- Rules applied:
-- a) Contains PKs of both entities as FKs
-- b) Composite PK = (RollNo + CourseID)
-- c) Relationship attributes (Semester, Marks) also go in this table
CREATE TABLE ENROLLS (
    RollNo    INT,
    CourseID  INT,
    Semester  VARCHAR(20)  NOT NULL,       -- e.g., 'Sem4-2026'
    Marks     DECIMAL(5,2) CHECK(Marks >= 0 AND Marks <= 100),
    PRIMARY KEY (RollNo, CourseID),        -- Composite key
    FOREIGN KEY (RollNo)
        REFERENCES STUDENT(RollNo)
        ON DELETE CASCADE,                  -- If student deleted, remove enrollments
    FOREIGN KEY (CourseID)
        REFERENCES COURSE(CourseID)
        ON DELETE CASCADE                   -- If course deleted, remove enrollments
);
```

**Sample Data to verify correctness:**
```sql
INSERT INTO STUDENT VALUES (101, 'Raju'), (102, 'Priya'), (103, 'Rahul');
INSERT INTO COURSE VALUES (1, 'DBMS'), (2, 'OS'), (3, 'SE');

-- Raju takes DBMS and OS:
INSERT INTO ENROLLS VALUES (101, 1, 'Sem4-2026', 85.5);
INSERT INTO ENROLLS VALUES (101, 2, 'Sem4-2026', 78.0);

-- DBMS has Raju and Priya:
INSERT INTO ENROLLS VALUES (102, 1, 'Sem4-2026', 90.0);

-- Verify M:N:
SELECT s.Name, c.Title, e.Marks
FROM STUDENT s
JOIN ENROLLS e ON s.RollNo = e.RollNo
JOIN COURSE c ON e.CourseID = c.CourseID;
-- Result: Raju-DBMS-85.5, Raju-OS-78.0, Priya-DBMS-90.0
```

---

### Q7. Aggregation ER Diagram — Manager Evaluates Employee-Project Assignment

**Scenario:** "A company tracks which Manager managed which Employee-Project assignment, and also records the evaluation score given by that manager."

**Full Aggregation ER Design:**

**Step 1: The existing relationship:**
```
[EMPLOYEE] ──◇ WORKS_ON ◇── [PROJECT]
                   │
                 Hours (how many hours this employee works on this project)
                 StartDate
```

**Step 2: Box it into an Aggregation (ASSIGNMENT):**
```
┌────────────────────────────────────────────────────┐
│                   ASSIGNMENT                       │
│   [EMPLOYEE] ────◇ WORKS_ON ◇──── [PROJECT]        │
│                        │                           │
│                      Hours                         │
│                      StartDate                     │
└────────────────────────────┬───────────────────────┘
                             │
                     ◇ SUPERVISED_BY ◇
                             │              │
                        [MANAGER]       EvalScore     ← relationship attribute
                             │          EvalDate
                       ManagerID (PK)   Comments
                       Name
                       Department
```

**Reading the diagram:**
- Every EMPLOYEE-PROJECT pair (an assignment) can be supervised by a MANAGER
- The manager gives an **EvaluationScore** and **Comments** for that specific assignment
- This evaluation belongs to the SUPERVISOR relationship, not to MANAGER, EMPLOYEE, or PROJECT alone

**Converting to Tables:**

```sql
-- Step 1: Basic entities
CREATE TABLE EMPLOYEE (
    EmpID   INT PRIMARY KEY,
    Name    VARCHAR(100),
    Salary  DECIMAL(10,2)
);

CREATE TABLE PROJECT (
    ProjectID   INT PRIMARY KEY,
    ProjectName VARCHAR(200),
    Budget      DECIMAL(15,2)
);

CREATE TABLE MANAGER (
    ManagerID  INT PRIMARY KEY,
    Name       VARCHAR(100),
    Department VARCHAR(50)
);

-- Step 2: The aggregated relationship WORKS_ON (M:N between EMPLOYEE and PROJECT)
CREATE TABLE WORKS_ON (
    EmpID      INT,
    ProjectID  INT,
    Hours      INT,
    StartDate  DATE,
    PRIMARY KEY (EmpID, ProjectID),
    FOREIGN KEY (EmpID)      REFERENCES EMPLOYEE(EmpID),
    FOREIGN KEY (ProjectID)  REFERENCES PROJECT(ProjectID)
);

-- Step 3: The SUPERVISED_BY relationship (connects MANAGER to the aggregation WORKS_ON)
-- The aggregation (EmpID, ProjectID) acts as a compound FK here
CREATE TABLE SUPERVISED_BY (
    EmpID      INT,
    ProjectID  INT,
    ManagerID  INT,
    EvalScore  DECIMAL(4,2),   -- 0.00 to 10.00
    EvalDate   DATE,
    Comments   TEXT,
    PRIMARY KEY (EmpID, ProjectID, ManagerID),
    FOREIGN KEY (EmpID, ProjectID) REFERENCES WORKS_ON(EmpID, ProjectID),
                                    -- References the aggregation
    FOREIGN KEY (ManagerID) REFERENCES MANAGER(ManagerID)
);
```

**This is the power of Aggregation:** The `SUPERVISED_BY` table's FK points to `WORKS_ON` — which represents the aggregated relationship. This captures exactly that "a manager supervises an assignment (not just an employee or a project)."

---

# 📌 QUICK REVISION CHEAT SHEET

```
╔══════════════════════════════════════════════════════════════════╗
║                      DAY 4 CHEAT SHEET                          ║
╠══════════════════════════════════════════════════════════════════╣
║  SPECIALIZATION vs GENERALIZATION:                               ║
║  Specialization = Top-Down → Break general into specific        ║
║  Generalization = Bottom-Up → Combine specific into general     ║
║  Both produce same ER structure — ISA triangle                  ║
╠══════════════════════════════════════════════════════════════════╣
║  ISA CONSTRAINTS:                                               ║
║  d = Disjoint    → entity in ONLY ONE subclass                  ║
║  o = Overlapping → entity in MULTIPLE subclasses                ║
║  ═ (double line) = Total → must be in at least one subclass     ║
║  ─ (single line) = Partial → may not be in any subclass         ║
╠══════════════════════════════════════════════════════════════════╣
║  AGGREGATION:                                                    ║
║  Use when: Relationship needs to relate to another entity       ║
║  How: Box the relationship + entities → treat as one entity     ║
║  Result: The boxed aggregation can now join another relationship ║
╠══════════════════════════════════════════════════════════════════╣
║  WEAK ENTITY:                                                    ║
║  No own PK; Partial Key + Owner PK = Full Key                   ║
║  Double rectangle = weak entity                                 ║
║  Double diamond = Identifying relationship                      ║
║  FK has ON DELETE CASCADE (owner deleted → weak deleted)        ║
╠══════════════════════════════════════════════════════════════════╣
║  ER → TABLE CONVERSION RULES:                                   ║
║  Strong entity → table (PK = key attribute)                     ║
║  Weak entity → table (composite PK = partial + owner PK)        ║
║  1:1 → FK in total-participation side + UNIQUE constraint       ║
║  1:N → FK in the "N" side table                                 ║
║  M:N → New junction table (composite PK from both sides)        ║
║  Multi-valued attr → Separate table                             ║
║  Derived attr → Don't store; calculate in queries               ║
╠══════════════════════════════════════════════════════════════════╣
║  ER vs UML:                                                      ║
║  ER: Rectangle, Ellipse, Diamond                                ║
║  UML: Class box, Attributes listed inside, Association line     ║
║  ER 1:N = UML 1..*   |   ER M:N = UML * *                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

*Notes inspired by Dr. Rajiv Chopra's "Database Management Systems" — Oxford University Press*
*Enhanced with diagrams, SQL implementations, and exam-level answers for BCA Sem 4*
