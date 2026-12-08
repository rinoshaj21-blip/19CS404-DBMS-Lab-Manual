# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="1373" height="615" alt="Screenshot 2026-12-02 112951" src="https://github.com/user-attachments/assets/57fff03e-dc41-4ac6-9820-d8ddd89ce2e4" />


```sql
SELECT Specialty,
    COUNT(*) AS TotalDocto
FROM Doctors
GROUP BY Specialty
ORDER BY Specialty;
```

**Output:**

<img width="887" height="770" alt="Screenshot 2026-12-02 113001" src="https://github.com/user-attachments/assets/364072f1-09cd-4bed-a37f-9df1828b832e" />


**Question 2**
---
<img width="1228" height="451" alt="Screenshot 2026-12-02 113531" src="https://github.com/user-attachments/assets/91822d6b-07f8-4082-86b6-62eddfda8340" />


```sql
SELECT Diagnosis,
    COUNT(*) AS DiagnosisCount
FROM MedicalRecords
GROUP BY Diagnosis
ORDER BY DiagnosisCount DESC
LIMIT 1;
```

**Output:**

<img width="997" height="410" alt="Screenshot 2026-12-02 113018" src="https://github.com/user-attachments/assets/15d880ec-5202-44c6-b620-b1dec8e10ebc" />


**Question 3**
---
<img width="1042" height="691" alt="Screenshot 2026-12-02 113025" src="https://github.com/user-attachments/assets/52971534-0f1c-4e6c-a635-e1f65cbb6f85" />


```sql
SELECT strftime('%Y-%m-%d',AppointmentDateTime) AS AppointmentDate,
    COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY AppointmentDate
ORDER BY AppointmentDate;
```

**Output:**

<img width="873" height="748" alt="Screenshot 2026-12-02 113043" src="https://github.com/user-attachments/assets/0c9cbdd3-1c86-436f-a377-04be1ed6d224" />


**Question 4**
---
<img width="1042" height="546" alt="Screenshot 2026-12-02 113052" src="https://github.com/user-attachments/assets/cc31e3be-88c0-4419-839c-d639495926b0" />


```sql
SELECT name AS Employee_Name,age AS Age
FROM employee
ORDER BY age ASC
LIMIT 1;
```

**Output:**

<img width="842" height="398" alt="Screenshot 2026-12-02 113059" src="https://github.com/user-attachments/assets/20602543-c8cb-4b2d-a344-b6d5da3d5499" />


**Question 5**
---
<img width="1245" height="506" alt="Screenshot 2026-12-02 113106" src="https://github.com/user-attachments/assets/07a5fc22-f870-477b-86bd-c027c96b57b3" />


```sql
SELECT COUNT(DISTINCT city) AS unique_cities
FROM customer;
```

**Output:**

<img width="786" height="400" alt="Screenshot 2026-12-02 113116" src="https://github.com/user-attachments/assets/11224a20-7976-4e57-9461-2fd2adf7addd" />

**Question 6**
---
<img width="1223" height="522" alt="Screenshot 2026-12-02 113122" src="https://github.com/user-attachments/assets/c370927c-7eec-4501-9c98-fe0aa271ab16" />


```sql
SELECT MAX(price)-MIN(price) AS price_diff
FROM fruits;
```

**Output:**

<img width="887" height="400" alt="Screenshot 2026-12-02 113131" src="https://github.com/user-attachments/assets/8435f0a7-d94a-44c9-b7db-33f78bd4749d" />


**Question 7**
---
<img width="957" height="488" alt="Screenshot 2026-12-02 113139" src="https://github.com/user-attachments/assets/8b9ed681-5b86-42a4-8aae-f0eb5fd81ad0" />


```sql
SELECT SUM(income) AS total_income
FROM employee
WHERE age>=40;
```

**Output:**

<img width="677" height="401" alt="Screenshot 2026-12-02 113146" src="https://github.com/user-attachments/assets/c5ecc1da-c3d7-4016-a624-31bd51eec4ae" />


**Question 8**
---
<img width="1407" height="567" alt="Screenshot 2026-12-02 113154" src="https://github.com/user-attachments/assets/a922b085-3057-4f1e-bbee-1318c07e68d4" />


```sql
SELECT age,MIN(income) AS Income
FROM employee
GROUP BY age
HAVING Income<1000000;
```

**Output:**

<img width="742" height="512" alt="Screenshot 2026-12-02 113201" src="https://github.com/user-attachments/assets/77420d28-e990-4506-be48-e98d274f0172" />


**Question 9**
---
<img width="1380" height="492" alt="Screenshot 2026-12-02 113209" src="https://github.com/user-attachments/assets/0cf85aa6-ed63-46dd-8a1e-5f36542d6842" />


```sql
SELECT category_id,SUM(price) AS Total_Cost
FROM products
GROUP BY category_id
HAVING Total_Cost >50;
```

**Output:**

<img width="790" height="428" alt="Screenshot 2026-12-02 113218" src="https://github.com/user-attachments/assets/bc45c9c5-a4d4-40ce-9159-e5a59a099d78" />


**Question 10**
---
<img width="1396" height="512" alt="Screenshot 2026-12-02 113225" src="https://github.com/user-attachments/assets/e0372085-f217-483a-85d5-9c7106aa66d6" />

```sql
SELECT category_id,
    COUNT(*) AS 'COUNT'
FROM products
GROUP BY category_id
HAVING category_id>2;
```

**Output:**

<img width="882" height="435" alt="Screenshot 2026-12-02 113232" src="https://github.com/user-attachments/assets/8ceac354-da4f-4309-8dcf-953a4c5cb98a" />

## Grade

<img width="1362" height="107" alt="Screenshot 2026-12-02 113928" src="https://github.com/user-attachments/assets/2b9ca671-2c5c-431c-aede-320dc042b3d2" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
