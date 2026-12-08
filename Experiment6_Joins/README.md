# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1446" height="837" alt="Screenshot 2026-12-02 151748" src="https://github.com/user-attachments/assets/ece234f3-b4fc-494a-be35-59e155977f30" />


```sql
SELECT c.cust_name AS "Customer Name",c.city,s.name AS Salesman,s.city,s.commission
FROM customer c
LEFT JOIN salesman s
ON c.salesman_id=s.salesman_id
WHERE c.city<>s.city AND s.commission > 0.12;
```

**Output:**

<img width="1260" height="718" alt="Screenshot 2026-12-02 151800" src="https://github.com/user-attachments/assets/51e90dec-f7d0-417f-9e70-d31cdc35c607" />


**Question 2**
---
<img width="1392" height="757" alt="Screenshot 2026-12-02 151821" src="https://github.com/user-attachments/assets/ec7ef4df-83ec-43da-a027-dbcd6278cdfa" />


```sql
SELECT n.*
FROM nurses n
INNER JOIN departments d
ON n.department_id=d.department_id
WHERE d.department_name='Pediatrics';
```

**Output:**

<img width="1268" height="497" alt="Screenshot 2026-12-02 151845" src="https://github.com/user-attachments/assets/b452cbff-1f27-4c5c-9852-12b730b6a3e3" />


**Question 3**
---
<img width="1267" height="857" alt="Screenshot 2026-12-02 151928" src="https://github.com/user-attachments/assets/42db7d3f-5b3e-4f70-adde-09359bd1b633" />


```sql
SELECT s.name AS Salesman,c.cust_name,c.city
FROM salesman s
INNER JOIN customer c
ON s.city=c.city;
```

**Output:**

<img width="1113" height="770" alt="Screenshot 2026-12-02 151940" src="https://github.com/user-attachments/assets/4f8c777b-943f-42d3-a856-0cbf5f7c54bf" />


**Question 4**
---
<img width="1445" height="527" alt="Screenshot 2026-12-02 151955" src="https://github.com/user-attachments/assets/a9233973-0758-4605-a10f-3660b23e6a50" />


```sql
SELECT s.name,c.cust_name,c.city,c.grade,s.salesman_id
FROM salesman s
LEFT JOIN customer c
ON c.salesman_id=s.salesman_id;
```

**Output:**

<img width="1282" height="837" alt="Screenshot 2026-12-02 152005" src="https://github.com/user-attachments/assets/d245b0f8-0ade-4a31-9a1f-33535a8c8bc3" />


**Question 5**
---
<img width="1455" height="451" alt="Screenshot 2026-12-02 152014" src="https://github.com/user-attachments/assets/8f666ffb-eb19-4032-85f0-07f0ba4b4609" />


```sql
SELECT s.name,c.cust_name,c.city,c.grade,c.salesman_id
FROM customer c
LEFT JOIN salesman s
ON c.salesman_id=s.salesman_id
WHERE c.grade<=100;
```

**Output:**

<img width="1270" height="650" alt="Screenshot 2026-12-02 152038" src="https://github.com/user-attachments/assets/77d180e9-de88-44ef-bc6f-199f35692a69" />


**Question 6**
<img width="1448" height="832" alt="Screenshot 2026-12-02 152052" src="https://github.com/user-attachments/assets/83953d22-1f1d-4d33-ac5d-b7e525a18cc3" />


---


```sql
SELECT
    o.ord_no,
    o.purch_amt,
    o.ord_date,
    c.cust_name,
    c.city AS customer_city,
    c.grade,
    s.name AS salesman_name,
    s.city AS salesman_city,
    s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1267" height="823" alt="Screenshot 2026-12-02 152104" src="https://github.com/user-attachments/assets/c900c34e-1d8d-4ad4-8674-8cd0eae809b4" />


**Question 7**
---
<img width="1442" height="722" alt="Screenshot 2026-12-02 152119" src="https://github.com/user-attachments/assets/8b676779-5234-4f5a-a74d-b691be73749d" />


```sql
SELECT p.*
FROM patients p
INNER JOIN appointments a
ON p.patient_id = a.patient_id
WHERE a.appointment_date BETWEEN '2024-01-01' AND '2024-01-31';
```

**Output:**

<img width="1267" height="508" alt="Screenshot 2026-12-02 152131" src="https://github.com/user-attachments/assets/0bc643ff-6996-42bc-b1c5-9581a603902e" />


**Question 8**
---
<img width="1446" height="841" alt="Screenshot 2026-12-02 152148" src="https://github.com/user-attachments/assets/44b71a86-9e7c-4cb6-bbc1-07da32eef015" />


```sql
SELECT
    c.cust_name,
    c.city, 
    c.grade,
    s.name AS Salesman,
    s.city 
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.grade < 300
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1282" height="830" alt="Screenshot 2026-12-02 152158" src="https://github.com/user-attachments/assets/d113755a-3199-4ff1-a043-9321a3f44fc0" />


**Question 9**
---
<img width="1458" height="766" alt="Screenshot 2026-12-02 152211" src="https://github.com/user-attachments/assets/16d20251-bf90-4040-9d6d-5281b0033276" />


```sql
SELECT
    p.first_name AS patient_name,
    t.*
FROM patients p
INNER JOIN test_results t
ON p.patient_id = t.patient_id;
```

**Output:**

<img width="1280" height="647" alt="Screenshot 2026-12-02 152220" src="https://github.com/user-attachments/assets/aa273fd4-f468-4a87-b018-caecca9b57dc" />


**Question 10**
---
<img width="1447" height="810" alt="Screenshot 2026-12-02 152323" src="https://github.com/user-attachments/assets/f53bad8a-0ea7-4010-995d-1ac677ae9fa4" />


```sql
SELECT
    c.cust_name,
    c.city ,
    c.grade,
    s.name AS Salesman,
    s.city 
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1291" height="817" alt="Screenshot 2026-12-02 152334" src="https://github.com/user-attachments/assets/c1445550-051e-4ffa-aad4-cbdddd33df51" />

## Grade

<img width="1361" height="85" alt="Screenshot 2026-12-02 152447" src="https://github.com/user-attachments/assets/d1e65bef-3a1b-4822-93e8-92c9232f142a" />


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
