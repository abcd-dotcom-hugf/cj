-- =========================
-- 1. CREATE TABLES
-- =========================

CREATE TABLE Department (
    Dept_ID INT NOT NULL,
    Dept_Name VARCHAR(100),
    PRIMARY KEY (Dept_ID)
);

CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Student_Name VARCHAR(100),
    Email VARCHAR(100),
    Age INT CHECK (Age >= 20),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);

CREATE TABLE Course (
    Course_ID INT PRIMARY KEY,
    Course_Name VARCHAR(100) NOT NULL,
    Credits INT CHECK (Credits >= 1 AND Credits <= 5),
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Department(Dept_ID)
);

CREATE TABLE Enrollments (
    Enrollment_ID INT PRIMARY KEY,
    Student_ID INT,
    Course_name VARCHAR(100) NOT NULL,
    Semester VARCHAR(20) NOT NULL,
    FOREIGN KEY (Student_ID) REFERENCES Student(Student_ID)
);

-- =========================
-- 2. INSERT DATA (5 RECORDS EACH)
-- =========================

INSERT INTO Department VALUES
(1, 'Computer'),
(2, 'Mechanical'),
(3, 'Civil'),
(4, 'Electrical'),
(5, 'IT');

INSERT INTO Student VALUES
(101, 'Amit', 'amit@gmail.com', 21, 1),
(102, 'Riya', 'riya@gmail.com', 22, 2),
(103, 'Rahul', 'rahul@gmail.com', 23, 1),
(104, 'Sneha', 'sneha@gmail.com', 24, 3),
(105, 'Vikram', 'vikram@gmail.com', 25, 5);

INSERT INTO Course VALUES
(201, 'DBMS', 4, 1),
(202, 'Thermodynamics', 3, 2),
(203, 'Structural Engg', 5, 3),
(204, 'Circuit Theory', 4, 4),
(205, 'Web Development', 3, 5);

INSERT INTO Enrollments VALUES
(301, 101, 'DBMS', 'Sem 3'),
(302, 102, 'Thermodynamics', 'Sem 4'),
(303, 103, 'DBMS', 'Sem 3'),
(304, 104, 'Structural Engg', 'Sem 5'),
(305, 105, 'Web Development', 'Sem 2');

-- =========================
-- 3. DISPLAY ALL TABLES
-- =========================

SELECT * FROM Department;
SELECT * FROM Student;
SELECT * FROM Course;
SELECT * FROM Enrollments;

-- =========================
-- 4. ADD UNIQUE CONSTRAINT
-- =========================

ALTER TABLE Student
ADD CONSTRAINT unique_email UNIQUE (Email);

-- =========================
-- 5. TEST UNIQUE CONSTRAINT (WILL FAIL)
-- =========================

INSERT INTO Student VALUES
(106, 'Test User', 'amit@gmail.com', 26, 1);





5.1
CREATE TABLE Customer (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    city VARCHAR(100)
);

CREATE TABLE Product (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(10,2)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (customer_id) REFERENCES Customer(customer_id),
    FOREIGN KEY (product_id) REFERENCES Product(product_id)
);
INSERT INTO Customer VALUES
(1, 'Amit', 'Pune'),
(2, 'Riya', 'Mumbai'),
(3, 'Rahul', 'Delhi');

INSERT INTO Product VALUES
(101, 'Laptop', 50000),
(102, 'Mouse', 500),
(103, 'Keyboard', 1500);

INSERT INTO Orders VALUES
(1001, 1, 101, 1),
(1002, 2, 102, 2);
SELECT 
    c.customer_name,
    p.product_name,
    o.quantity
FROM Customer c
INNER JOIN Orders o
    ON c.customer_id = o.customer_id
INNER JOIN Product p
    ON o.product_id = p.product_id;
    SELECT 
    c.customer_name,
    o.order_id,
    p.product_name,
    o.quantity
FROM Customer c
LEFT JOIN Orders o
    ON c.customer_id = o.customer_id
LEFT JOIN Product p
    ON o.product_id = p.product_id;
    SELECT 
    p.product_name,
    o.order_id,
    c.customer_name,
    o.quantity
FROM Orders o
RIGHT JOIN Product p
    ON o.product_id = p.product_id
LEFT JOIN Customer c
    ON o.customer_id = c.customer_id;
    SELECT 
    c.customer_name,
    p.product_name
FROM Customer c
CROSS JOIN Product p;



6.2
-- =========================
-- 1. CREATE TABLES
-- =========================

CREATE TABLE Customer (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    city VARCHAR(100)
);

CREATE TABLE Product (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (customer_id) REFERENCES Customer(customer_id),
    FOREIGN KEY (product_id) REFERENCES Product(product_id)
);

-- =========================
-- 2. INSERT RECORDS (5 EACH)
-- =========================

INSERT INTO Customer VALUES
(1, 'Amit', 'Pune'),
(2, 'Riya', 'Mumbai'),
(3, 'Rahul', 'Delhi'),
(4, 'Sneha', 'Nagpur'),
(5, 'Vikram', 'Pune');

INSERT INTO Product VALUES
(101, 'Laptop', 50000),
(102, 'Mobile', 20000),
(103, 'Mouse', 500),
(104, 'Keyboard', 1500),
(105, 'Monitor', 12000);

INSERT INTO Orders VALUES
(1001, 1, 101, 1),
(1002, 1, 104, 2),
(1003, 2, 102, 2),
(1004, 3, 103, 5),
(1005, 2, 105, 1);

-- =========================
-- 3. CUSTOMERS WHO PLACED ORDERS
-- =========================

SELECT DISTINCT c.customer_id, c.customer_name
FROM Customer c
JOIN Orders o ON c.customer_id = o.customer_id;

-- =========================
-- 4. CUSTOMERS WHO DID NOT PLACE ORDERS
-- =========================

SELECT c.customer_id, c.customer_name
FROM Customer c
LEFT JOIN Orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- =========================
-- 5. CUSTOMERS WITH TOTAL PURCHASE > 30000
-- =========================

SELECT 
    c.customer_id,
    c.customer_name,
    SUM(p.price * o.quantity) AS total_purchase
FROM Customer c
JOIN Orders o ON c.customer_id = o.customer_id
JOIN Product p ON o.product_id = p.product_id
GROUP BY c.customer_id, c.customer_name
HAVING total_purchase > 30000;

-- =========================
-- 6. PRODUCTS ABOVE AVERAGE PRICE
-- =========================

SELECT product_id, product_name, price
FROM Product
WHERE price > (SELECT AVG(price) FROM Product);

-- =========================
-- 7. CUSTOMERS WHO ORDERED AT LEAST ONE PRODUCT
-- =========================

SELECT DISTINCT c.customer_id, c.customer_name
FROM Customer c
JOIN Orders o ON c.customer_id = o.customer_id;



8

-- =========================
-- 1. CREATE TABLE
-- =========================

CREATE TABLE Employees2 (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) NOT NULL CHECK (salary > 0)
);

-- =========================
-- 2. TRIGGER: Validate salary before INSERT or UPDATE
--    (Prevents invalid salary like 0 or negative)
-- =========================

DELIMITER $$

CREATE TRIGGER before_emp_insert_update
BEFORE INSERT ON Employees2
FOR EACH ROW
BEGIN
    IF NEW.salary <= 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid salary: must be greater than 0';
    END IF;
END$$

DELIMITER ;

-- For UPDATE trigger (separate trigger in MySQL)

DELIMITER $$

CREATE TRIGGER before_emp_update
BEFORE UPDATE ON Employees2
FOR EACH ROW
BEGIN
    IF NEW.salary <= 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid salary: must be greater than 0';
    END IF;
END$$

DELIMITER ;

-- =========================
-- 3. TRIGGER: Prevent deleting high salary employees
-- (example: salary > 50000 cannot be deleted)
-- =========================

DELIMITER $$

CREATE TRIGGER before_emp_delete
BEFORE DELETE ON Employees2
FOR EACH ROW
BEGIN
    IF OLD.salary > 50000 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot delete employee with high salary (>50000)';
    END IF;
END$$

DELIMITER ;

-- =========================
-- 4. SAMPLE INSERT (TEST)
-- =========================

INSERT INTO Employees2 VALUES
(1, 'Amit', 40000),
(2, 'Riya', 60000),
(3, 'Rahul', 30000);
