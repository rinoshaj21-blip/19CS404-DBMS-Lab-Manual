# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--

<img width="1298" height="447" alt="Screenshot 2026-12-02 095959" src="https://github.com/user-attachments/assets/49e516f0-21f2-4a84-85d2-7faf6dc60209" />

```sql
INSERT INTO Customers(CustomerID, Name, Address)
VALUES (304 ,  'Peter Parker',  'Spider St'); 
```

**Output:**


<img width="1217" height="425" alt="Screenshot 2026-12-02 101141" src="https://github.com/user-attachments/assets/3c193120-4952-43b2-bb8d-764327d4329c" />


**Question 2**
---
<img width="1298" height="472" alt="Screenshot 2026-12-02 101256" src="https://github.com/user-attachments/assets/87ea950a-7529-41c6-8685-e65100f674b7" />


```sql
CREATE TABLE item(
    item_id TEXT PRIMARY KEY,
    item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
    icom_id VARCHAR(4),
    FOREIGN KEY (icom_id)
          REFERNCES company(com_id)
          ON UPDATE SET NULL 
          ON DELETE SET NULL
);


```

**Output:**

<img width="1242" height="447" alt="Screenshot 2026-12-02 101733" src="https://github.com/user-attachments/assets/c66338bf-f206-4ee6-a37a-ee65e8db7c76" />


**Question 3**
---
<img width="1417" height="378" alt="Screenshot 2026-12-02 101832" src="https://github.com/user-attachments/assets/1928204e-460e-4eb5-ae1c-876ca11b4921" />

```sql
CREATE TABLE Shipments(
    ShipmentID INTEGER PRIMARY KEY,
    ShipmentDate DATE,
    SupplierID INTEGER,
    OrderID INTEGER,
    FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
);






```

**Output:**


<img width="1247" height="335" alt="Screenshot 2026-12-02 101846" src="https://github.com/user-attachments/assets/e2fdddf9-2ece-4dd9-9af9-57ec82c7ee82" />



**Question 4**
---
<img width="1226" height="611" alt="Screenshot 2026-12-02 102222" src="https://github.com/user-attachments/assets/0e201f7d-0e19-46b7-83ca-b11fcdf73b4a" />

```sql
ALTER TABLE Student_details
ADD COLUMN Country TEXT;
```

**Output:**
<img width="1231" height="456" alt="Screenshot 2026-12-02 102256" src="https://github.com/user-attachments/assets/8ba23925-9665-4246-b54d-06b8452dedb2" />


**Question 5**
---
<img width="1210" height="470" alt="Screenshot 2026-12-02 102434" src="https://github.com/user-attachments/assets/2167f823-2b2b-47e8-b92d-667d533b7b53" />


```sql
CREATE TABLE Customers(
    CustomerID INTEGER,
    Name TEXT,
    Email TEXT,
    JoinDate DATETIME
);





```

**Output:**
<img width="1243" height="493" alt="Screenshot 2026-12-02 102445" src="https://github.com/user-attachments/assets/94294ffe-65a9-4162-90ff-1ea18484004d" />


**Question 6**
---
<img width="1022" height="395" alt="Screenshot 2026-12-02 102637" src="https://github.com/user-attachments/assets/618d5cca-a6a7-4eb8-b63a-39419a313824" />


```sql
INSERT INTO Employee(EmployeeID,Name,Position,Department ,Salary)
VALUES(2, 'John Smith', 'Developer',   'IT',         75000), 
(3           ,'Anna Bell',   'Designer',    'Marketing',   68000);

```


**Output:**

<img width="1250" height="447" alt="Screenshot 2026-12-02 102647" src="https://github.com/user-attachments/assets/b18e301e-c87f-4e22-923b-036992ed124f" />

**Question 7**
---
<img width="1407" height="328" alt="Screenshot 2026-12-02 102837" src="https://github.com/user-attachments/assets/e89b00a1-630c-4f02-989d-36e0bb12b023" />

```sql

CREATE TABLE Student_details_new(
    RollNo INTEGER PRIMARY KEY,
    Name VARCHAR(50),
    Gender CHAR(1),
    Subject VARCHAR(50),
    Email VARCHAR(50),
    MARKS INTEGER DEFAULT 0
);
INSERT INTO Student_details_new (RollNo, Name, Gender, Subject)
SELECT  RollNo, Name, Gender, Subject
FROM Student_details;
DROP TABLE Student_details;
ALTER TABLE Student_details_new RENAME TO Student_details;




```

**Output:**

<img width="1237" height="331" alt="Screenshot 2026-12-02 102848" src="https://github.com/user-attachments/assets/8ba90dfa-1eb7-4f52-9ea9-b9eb57aea6af" />



**Question 8**
---
<img width="1123" height="482" alt="Screenshot 2026-12-02 103021" src="https://github.com/user-attachments/assets/33e5b565-e556-4ce5-a405-8f9c40a4ff3a" />


```sql
INSERT INTO Student_details (RollNo,Name,Gender,Subject,MARKS)
SELECT RollNo,Name,Gender,Subject,MARKS 
FROM Archived_students;
```

**Output:**
<img width="1240" height="385" alt="Screenshot 2026-12-02 103031" src="https://github.com/user-attachments/assets/0ab2612b-c0f1-4e04-9d45-ec7235aa16d2" />



**Question 9**
---
<img width="1417" height="538" alt="Screenshot 2026-12-02 103228" src="https://github.com/user-attachments/assets/6779101e-504a-4e52-8fc8-fbb4d60eb352" />

```sql
CREATE TABLE products (
    product_id INTERGER PRIMARY KEY,
    product_name TEXT NOT NULL,
    list_price DECIMAL(10,2) NOT NULL,
    discount DECIMAL(10,2) NOT NULL DEFAULT 0,
    CHECK(
        list_price >= discount 
        AND discount >=0
        AND list_price >=0
        )
);

```

**Output:**

<img width="1216" height="377" alt="Screenshot 2026-12-02 103242" src="https://github.com/user-attachments/assets/5789490f-d8fb-4f96-99a7-9971ce4bee4b" />


**Question 10**
---

<img width="1420" height="412" alt="Screenshot 2026-12-02 104812" src="https://github.com/user-attachments/assets/b7bbf1e8-13ba-49f7-90b1-31d5f7a5eb4f" />


```sql

CREATE TABLE Attendance (
    AttendanceID INTEGER PRIMARY KEY,
    EmployeeID INTEGER,
    AttendanceDate DATE,
    Status TEXT CHECK(Status IN ('Present', 'Absent', 'Leave')),
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);


```

**Output:**
<img width="1222" height="370" alt="Screenshot 2026-12-02 104824" src="https://github.com/user-attachments/assets/baa35d6f-cc89-4e9c-85e8-7c5cdea58b0e" />


## Grade
<img width="1368" height="78" alt="Screenshot 2026-12-02 105102" src="https://github.com/user-attachments/assets/5b578dc0-ffc8-4230-acd9-71ce905f7977" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
