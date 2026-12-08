# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
<img width="1430" height="637" alt="Screenshot 2026-12-02 115526" src="https://github.com/user-attachments/assets/69dac6cb-bfca-4ead-8849-b17bed44f0b4" />


```sql
SELECT *
FROM ORDERS
WHERE purch_amt >(
       SELECT AVG(purch_amt)
       FROM ORDERS
       WHERE ord_date='2012-10-10'
);
```

**Output:**

<img width="1273" height="528" alt="Screenshot 2026-12-02 115543" src="https://github.com/user-attachments/assets/685223ee-9dab-47ef-9f24-90dedde55ff7" />


**Question 2**
---
<img width="1437" height="840" alt="Screenshot 2026-12-02 115553" src="https://github.com/user-attachments/assets/a36e95ba-2206-4af0-86cc-1d7c49d25085" />


```sql
SELECT 
    ord_no, 
    purch_amt, 
    ord_date, 
    salesman_id
FROM 
    orders
WHERE 
    salesman_id IN (
        SELECT salesman_id 
        FROM salesman 
        WHERE commission = (
            SELECT MAX(commission) 
            FROM salesman
        )
    );

```

**Output:**

<img width="1100" height="557" alt="Screenshot 2026-12-02 115604" src="https://github.com/user-attachments/assets/3174b733-82bd-4a37-b34b-172a5967c8b0" />


**Question 3**
---
<img width="1253" height="520" alt="Screenshot 2026-12-02 115616" src="https://github.com/user-attachments/assets/504d5e00-a9ad-43c1-b68f-7bcbf8f14859" />


```sql
SELECT medication_id,medication_name,dosage
FROM Medications
WHERE dosage = (
      SELECT MAX(dosage)
      FROM Medications
);

```

**Output:**

<img width="1188" height="485" alt="Screenshot 2026-12-02 115624" src="https://github.com/user-attachments/assets/ea72a47a-4634-4e05-a378-7d4afd1fb5ca" />


**Question 4**
---
<img width="1373" height="646" alt="Screenshot 2026-12-02 115634" src="https://github.com/user-attachments/assets/ea83f181-4204-41da-90c1-1f6657f5904f" />


```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS='Delhi'AND AGE<30
ORDER BY ID ASC;
```

**Output:**

<img width="1277" height="462" alt="Screenshot 2026-12-02 115645" src="https://github.com/user-attachments/assets/ca709554-586b-4665-9088-766ed4df91a1" />


**Question 5**
---
<img width="1346" height="706" alt="Screenshot 2026-12-02 115654" src="https://github.com/user-attachments/assets/a5200e2d-dbab-4bfa-8847-489be099905d" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY>4500;
```

**Output:**

<img width="1261" height="527" alt="Screenshot 2026-12-02 115704" src="https://github.com/user-attachments/assets/61db8f82-83c5-4992-91c9-560b1689a996" />


**Question 6**
---
<img width="1351" height="701" alt="Screenshot 2026-12-02 115711" src="https://github.com/user-attachments/assets/758b48f2-3ee7-4fcd-af5d-6abb4d67fbc4" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY<2500;
```

**Output:**
<img width="1266" height="552" alt="Screenshot 2026-12-02 115718" src="https://github.com/user-attachments/assets/81a43d42-f900-4c92-a58b-5ccb7cca5f35" />


**Question 7**
---
<img width="1391" height="620" alt="Screenshot 2026-12-02 115726" src="https://github.com/user-attachments/assets/47c6bf1b-efcb-436f-bcd0-ded6d05a109c" />


```sql
SELECT id, name, age, city, income
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);

```

**Output:**

<img width="1270" height="507" alt="Screenshot 2026-12-02 115735" src="https://github.com/user-attachments/assets/aee0615b-6f46-4f1f-825f-8c4c540743a3" />


**Question 8**
---
<img width="1252" height="766" alt="Screenshot 2026-12-02 115746" src="https://github.com/user-attachments/assets/7ffc2ece-ab37-4d6e-ae59-5a24e5e3ab52" />


```sql
SELECT *
FROM CUSTOMERS
WHERE AGE<30;
```

**Output:**

<img width="1272" height="655" alt="Screenshot 2026-12-02 115756" src="https://github.com/user-attachments/assets/4ab44f05-f20e-4734-843d-bcd17610d424" />


**Question 9**
---
<img width="1302" height="571" alt="Screenshot 2026-12-02 115805" src="https://github.com/user-attachments/assets/d43ef72e-db5c-49dc-a3a7-a5c294686d55" />


```sql
SELECT id, name, city, email, phone
FROM customer
WHERE city <> (
    SELECT city
    FROM customer
    ORDER BY id DESC
    LIMIT 1
);

```

**Output:**

<img width="1286" height="583" alt="Screenshot 2026-12-02 115814" src="https://github.com/user-attachments/assets/fd9ca5e8-e052-42b9-95c1-c191db498b0c" />

**Question 10**
---
<img width="1315" height="488" alt="Screenshot 2026-12-02 115823" src="https://github.com/user-attachments/assets/e153702b-ae9a-4c52-b5f9-dcd408bba94e" />


```sql
SELECT department_id,department_name
FROM Departments
WHERE LENGTH(department_name)>(
       SELECT AVG(LENGTH(department_name))
       FROM Departments
);
```

**Output:**

<img width="1087" height="478" alt="Screenshot 2026-12-02 115830" src="https://github.com/user-attachments/assets/eb0e187a-578c-4d74-98f5-bd7d38447040" />

## Grade
<img width="1372" height="88" alt="Screenshot 2026-12-02 120849" src="https://github.com/user-attachments/assets/d6b27012-9d39-4714-9b1a-aa8f04da40d3" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
