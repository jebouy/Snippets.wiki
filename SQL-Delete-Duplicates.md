
CREATE TABLE Employees (
    EmployeeID INT,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50),
    Salary DECIMAL(10, 2)
);

INSERT INTO Employees (EmployeeID, FirstName, LastName, Department, Salary)
VALUES
    (1, 'John', 'Doe', 'HR', 50000.00),
    (2, 'Jane', 'Smith', 'Finance', 60000.00),
    (3, 'Mary', 'Johnson', 'HR', 55000.00),
    (4, 'Michael', 'Brown', 'IT', 65000.00),
    (5, 'Emily', 'Davis', 'Finance', 58000.00),
    (6, 'William', 'Lee', 'IT', 63000.00),
    (7, 'Olivia', 'Wilson', 'HR', 52000.00),
    (8, 'Sophia', 'Martinez', 'Finance', 58000.00),
    (9, 'James', 'Taylor', 'IT', 63000.00);

Delete Query
WITH RankedEmployees AS (
    SELECT
        EmployeeID,
        FirstName,
        LastName,
        Department,
        Salary,
        ROW_NUMBER() OVER (PARTITION BY Salary ORDER BY EmployeeID) AS RowNum
    FROM Employees
)
DELETE
FROM RankedEmployees
WHERE RowNum > 1;

Out put of select
| EmployeeID | FirstName | LastName  | Department | Salary   | RowNum |
|------------|-----------|-----------|------------|----------|--------|
| 1          | John      | Doe       | HR         | 50000.00 | 1      |
| 7          | Olivia    | Wilson    | HR         | 52000.00 | 1      |
| 3          | Mary      | Johnson   | HR         | 55000.00 | 1      |
| 2          | Jane      | Smith     | Finance    | 60000.00 | 1      |
| 5          | Emily     | Davis     | Finance    | 58000.00 | 1      |
| 8          | Sophia    | Martinez  | Finance    | 58000.00 | 2      |
| 9          | James     | Taylor    | IT         | 63000.00 | 1      |
| 6          | William   | Lee       | IT         | 63000.00 | 2      |
| 4          | Michael   | Brown     | IT         | 65000.00 | 1      |



