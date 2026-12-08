# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
<img width="1112" height="501" alt="Screenshot 2026-12-02 105814" src="https://github.com/user-attachments/assets/e402edee-78d7-4419-ba98-7fc4c65c008f" />


```sql
UPDATE Suppliers
SET address='58 Lakeview, Magnolia'  
WHERE supplier_id=5;

```

**Output:**
<img width="1222" height="486" alt="Screenshot 2026-12-02 105822" src="https://github.com/user-attachments/assets/1f97a441-d24e-46a3-8bd9-549ffc9f9da5" />


**Question 2**
---
<img width="1393" height="640" alt="Screenshot 2026-12-02 105837" src="https://github.com/user-attachments/assets/e3dd89da-c066-4de0-b5b4-a22c8a79e63f" />


```sql
UPDATE PRODUCTS
SET reorder_lvl=reorder_lvl*0.7
WHERE product_name LIKE '%cream%' AND quantity>reorder_lvl;
```

**Output:**

<img width="1242" height="590" alt="Screenshot 2026-12-02 105850" src="https://github.com/user-attachments/assets/7b2bca9a-e455-41aa-855f-5c7d5c52519f" />


**Question 3**
---
<img width="1266" height="821" alt="Screenshot 2026-12-02 105858" src="https://github.com/user-attachments/assets/4e9a745f-d385-44fb-98b9-961e07eacc1c" />


```sql
UPDATE sales
SET sell_price=sell_price+3
WHERE product_id IN (
    SELECT product_id 
    FROM products
    WHERE supplier_id =4
);
```

**Output:**

<img width="1222" height="466" alt="Screenshot 2026-12-02 105907" src="https://github.com/user-attachments/assets/23bf59ec-e4b9-4eeb-a13b-3a7e9288adc5" />


**Question 4**
---
<img width="1343" height="528" alt="Screenshot 2026-12-02 105919" src="https://github.com/user-attachments/assets/7baef0f0-6672-4942-8277-dc6e0d8b31b2" />


```sql
UPDATE SALES
SET total_sell_price=quantity*sell_price
WHERE product_id=10;
```

**Output:**
<img width="1251" height="597" alt="Screenshot 2026-12-02 105929" src="https://github.com/user-attachments/assets/87172aa7-f32c-4344-b165-ec4040ae1c34" />


**Question 5**
---
<img width="1288" height="672" alt="Screenshot 2026-12-02 105937" src="https://github.com/user-attachments/assets/c6ff1416-0d8f-4738-b205-211f756e1be4" />


```sql
UPDATE Employees
SET hire_date='2024-01-24'
WHERE department_id=50;
```

**Output:**

<img width="1227" height="385" alt="Screenshot 2026-12-02 105945" src="https://github.com/user-attachments/assets/645947ee-b6a9-44b4-a7e8-d0f66ee7c085" />


**Question 6**
---
<img width="1397" height="546" alt="Screenshot 2026-12-02 110343" src="https://github.com/user-attachments/assets/1a77a520-7e26-4275-86c5-39d95d38d93b" />


```sql
DELETE FROM Doctors
WHERE specialization IN ('Pediatrics' , 'Cardiology') AND last_name='Brown';
```

**Output:**

<img width="1237" height="832" alt="Screenshot 2026-12-02 110356" src="https://github.com/user-attachments/assets/7ab63f2b-3235-4c07-85e4-4f907b3c6504" />


**Question 7**
---
<img width="1258" height="516" alt="Screenshot 2026-12-02 110406" src="https://github.com/user-attachments/assets/8aa1a9da-37cd-48d6-9d80-0c6361d7d78a" />


```sql
DELETE FROM customer
WHERE CUST_COUNTRY NOT IN ('India','USA') ;
```

**Output:**
<img width="1233" height="648" alt="Screenshot 2026-12-02 110415" src="https://github.com/user-attachments/assets/2f192d2b-2e5a-4979-9cfc-d376b7b9ca86" />


**Question 8**
---
<img width="1427" height="540" alt="Screenshot 2026-12-02 110424" src="https://github.com/user-attachments/assets/f3594ed7-dbe7-4891-9ac8-9dd7215aac10" />


```sql
DELETE FROM Customer
WHERE GRADE=2 AND CUST_NAME LIKE 'M%' AND PAYMENT_AMT<3000;
```

**Output:**

<img width="1237" height="498" alt="Screenshot 2026-12-02 110432" src="https://github.com/user-attachments/assets/58af0f73-32d5-4df1-afa7-7205fb18de58" />


**Question 9**
---
<img width="1023" height="577" alt="Screenshot 2026-12-02 110440" src="https://github.com/user-attachments/assets/ddbbae79-8668-4d9b-8d3c-1e7bf5b99d55" />


```sql
DELETE FROM Doctors 
WHERE last_name IS NULL;
```

**Output:**

<img width="1256" height="812" alt="Screenshot 2026-12-02 110449" src="https://github.com/user-attachments/assets/967acc92-8309-46b7-a139-a8ce9e319a04" />


**Question 10**
---
<img width="1403" height="527" alt="Screenshot 2026-12-02 110458" src="https://github.com/user-attachments/assets/38439f29-abff-44ba-bffb-c181455e0e53" />


```sql
DELETE FROM Customer
WHERE CUST_COUNTRY = 'UK' AND WORKING_AREA= 'London' AND GRADE <3;

```

**Output:**

<img width="1243" height="587" alt="Screenshot 2026-12-02 110508" src="https://github.com/user-attachments/assets/b688a301-4f70-461e-be86-9df99e4835db" />

## Grade

<img width="1361" height="72" alt="Screenshot 2026-12-02 110930" src="https://github.com/user-attachments/assets/ac0eb0d0-52ff-4dd7-a9d5-3445a3da2e62" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
