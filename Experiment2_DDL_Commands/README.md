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
-- Create a table named Bonuses with the following constraints:
BonusID as INTEGER should be the primary key.
EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
BonusAmount as REAL should be greater than 0.
BonusDate as DATE.
Reason as TEXT should not be NULL.

```sql
-- create table Bonuses(BonusID Integer Primary Key, 
                        EmployeeID Integer, 
                        BonusAmount Real check(BonusAmount > 0), 
                        BonusDate Date, 
                        Reason text not null);
```

**Output:**

<img width="1252" height="385" alt="image" src="https://github.com/user-attachments/assets/82b258c1-3cef-4b7f-b26f-febed813608f" />


**Question 2**
---
-- Insert the below data into the Student_details table, allowing the Subject and MARKS columns to take their default values.

RollNo      Name          Gender      
----------  ------------  ----------  
204         Samuel Black  M          

Note: The Subject and MARKS columns will use their default values.

```sql
-- insert into Student_details(RollNo , Name , Gender) Values (204,"Samuel Black","M");
   SELECT RollNo, Name, Gender 
   FROM Student_details 
   WHERE RollNo = 204;
```

**Output:**

<img width="1252" height="410" alt="image" src="https://github.com/user-attachments/assets/0b05a7d0-6364-4807-a3e8-9e6a5a39ad55" />


**Question 3**
---
-- Create a table named Employees with the following columns:

EmployeeID as INTEGER
FirstName as TEXT
LastName as TEXT
HireDate as DATE

```sql
--  create table Employees(EmployeeID INTEGER,FirstName TEXT,LastName TEXT,HireDate DATE);
```

**Output:**

<img width="1262" height="420" alt="image" src="https://github.com/user-attachments/assets/873abd21-bd6c-4520-ba9f-50ec67e46157" />


**Question 4**
---
-- Insert all customers from Old_customers into Customers

Table attributes are CustomerID, Name, Address, Email

```sql
-- insert into Customers(CustomerID, Name, Address, Email) Select CustomerID, Name, Address, Email from Old_customers;
   select * from Customers;
```

**Output:**

<img width="1252" height="388" alt="image" src="https://github.com/user-attachments/assets/734d96ee-3101-495a-807d-7b041b26a843" />


**Question 5**
---
-- Write an SQL command can to add a column named email of type TEXT to the customers table

```sql
-- Alter Table customers add column email TEXT;
```

**Output:**

<img width="1262" height="395" alt="image" src="https://github.com/user-attachments/assets/623a5903-ee12-4634-bad5-dd1a8097263a" />


**Question 6**
---
-- Create a table named Employees with the following constraints:

EmployeeID should be the primary key.
FirstName and LastName should be NOT NULL.
Email should be unique.
Salary should be greater than 0.
DepartmentID should be a foreign key referencing the Departments table.

```sql
--create table Employees(EmployeeID Integer Primary key, 
                       FirstName Text not null,
                       LastName text not null,
                       Email text Unique,
                       Salary Integer check (Salary>0),
                       DepartmentID Integer,
                       Foreign key(DepartmentID) References Departments(DepartmentID));
```

**Output:**

<img width="1257" height="530" alt="image" src="https://github.com/user-attachments/assets/91d3aae3-a246-4497-9691-cd3a3c5ecce2" />


**Question 7**
---
-- Write a SQL query to Add a new ParentsNumber column  as number and Adhar_Number as Number in the Student_details table.



```sql
--alter table student_details add column ParentsNumber number;
 alter table student_details add column Adhar_Number number;
 
```

**Output:**

<img width="1256" height="500" alt="image" src="https://github.com/user-attachments/assets/7a7476aa-28dd-49c0-a346-a3bd91b626fb" />


**Question 8**
---
-- In the Books table, insert a record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

ISBN             Title                      Author           Publisher   Year
---------------  -------------------------  ---------------  ----------  ----------
978-1234567890   Introduction to AI         John Doe
978-9876543210   Deep Learning              Jane Doe         TechPress   2022
978-1122334455   Cybersecurity Essentials   Alice Smith                  2021

```sql
-- insert into books(ISBN, Title, Author, Publisher, Year)Values("978-1234567890","Introduction to AI","John Doe",Null,null); 
insert into books(ISBN, Title, Author, Publisher, Year)Values("978-9876543210","Deep Learning","Jane Doe","TechPress",2022);
insert into books(ISBN, Title, Author, Publisher, Year)Values("978-1122334455","Cybersecurity Essentials","Alice Smith",Null,2021);
	
SELECT * FROM Books;
```

**Output:**

<img width="1263" height="403" alt="image" src="https://github.com/user-attachments/assets/ee297a25-79b7-4d85-a73c-e52b558c831e" />


**Question 9**
---
-- Insert a customer with CustomerID 301, Name Michael Jordan, Address 123 Maple St, City Chicago, and ZipCode 60616 into the Customers table.

```sql
-- insert into Customers Values(301,"Michael Jordan","123 Maple St","Chicago",60616);
   SELECT * FROM Customers WHERE CustomerID = 301;

```

**Output:**

<img width="1257" height="345" alt="image" src="https://github.com/user-attachments/assets/cc6b5116-79d4-41af-8264-7574c770c5ab" />


**Question 10**
---
-- Write a SQL Query for inserting the below values in the table Customers

ID               NAME             AGE  ADDRESS     SALARY      
---------------  ---------------  ---  ----------  ----------  
1                Ramesh           32   Ahmedabad   2000
2                Khilan           25   Delhi       1500
3                Kaushik          23   Kota        2000
 

```sql
-- INSERT INTO Customers (ID, NAME, AGE, ADDRESS, SALARY) VALUES (1, 'Ramesh', 32, "Ahmedabad", 2000);
INSERT INTO Customers (ID, NAME, AGE, ADDRESS, SALARY) VALUES (2, 'Khilan', 25, "Delhi", 1500); 
INSERT INTO Customers (ID, NAME, AGE, ADDRESS, SALARY) VALUES (3, 'Kaushik', 23, "Kota", 2000); 

SELECT * FROM Customers;
```

**Output:**

<img width="1262" height="392" alt="image" src="https://github.com/user-attachments/assets/bdc205a1-6dc9-4b36-8931-b59e670bcf65" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
