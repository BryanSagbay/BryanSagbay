The 5 basic SQL queries (often referred to as core commands or CRUD operations plus table creation) are SELECT, INSERT, UPDATE, DELETE, and CREATE. 

TO THE NEW
 +1
These five commands allow you to build a database table and manage the data inside it. 

GeeksforGeeks
 +1
1. CREATE (Build a Table)
Creates a new table or database structure and defines its columns and data types. 

SitePoint
 +1
sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    Department VARCHAR(50)
);
Usa el código con precaución.
2. INSERT (Add Data)
Adds new rows of data into an existing table. 

DbVisualizer
sql
INSERT INTO Employees (EmployeeID, FirstName, Department)
VALUES (1, 'Jane', 'Marketing');
Usa el código con precaución.
3. SELECT (Read Data)
Retrieves specific columns or all records from a table. (This is often paired with clauses like WHERE, GROUP BY, ORDER BY, and JOIN to filter and organize data.) 

YouTube
·Uplatz
 +3
sql
SELECT FirstName, Department 
FROM Employees 
WHERE Department = 'Marketing';
Usa el código con precaución.
4. UPDATE (Modify Data)
Changes existing records in a table. Always include a WHERE clause so you don't accidentally overwrite every row. 

DbVisualizer
 +1
sql
UPDATE Employees 
SET Department = 'Sales' 
WHERE EmployeeID = 1;
Usa el código con precaución.
5. DELETE (Remove Data)
Removes specific rows from a table based on a condition. 

DbVisualizer
 +1
sql
DELETE FROM Employees 
WHERE EmployeeID = 1;
Usa el código con precaución.
(Note: If you are focusing purely on data analysis rather than database management, the 5 essential query clauses to learn first are SELECT, WHERE, JOIN, GROUP BY, and ORDER BY.) 
<div align="center">
 <!-- TYPING ANIMATION -->
        <a href="https://github.com/BryanSagbay"> <img
                src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&width=600&lines=Software+Engineer;MSc+Artificial+Intelligence;Full+Stack+Developer;Always+building+something+new+%E2%9A%A1"
                alt="Typing SVG" />
        </a>
    </div>
        <br />
    <div align="center">
        <!-- BADGES -->
        <a href="https://www.linkedin.com/in/bryan-sagbay-1b9912267/" target="_blank">
            <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0A66C2"
                alt="LinkedIn" />
        </a>
        <img
            src="https://komarev.com/ghpvc/?username=BryanSagbay&style=for-the-badge&color=7c3aed&label=PROFILE+VIEWS" />
        <img
            src="https://img.shields.io/github/followers/BryanSagbay?style=for-the-badge&color=5b21b6&labelColor=1e1b4b&label=FOLLOWERS" />
    </div>
    <br>
    <br>
    <div align="center">
        <a href="https://skillicons.dev">
            <img
                src="https://skillicons.dev/icons?i=python,java,js,react,angular,flutter,postgres,mysql,mongodb,firebase&theme=dark" />
        </a>
        <a href="https://skillicons.dev">
            <img
                src="https://skillicons.dev/icons?i=redis,tensorflow,pytorch,sklearn,opencv,docker,vercel,git,github,linux&theme=dark" />
        </a>
    </div>
    <!-- FOOTER -->
    <img width="100%"
        src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:00d2ff,50:3a7bd5,100:9333ea&descAlignY=100&descAlign=100&fontAlign=50&animation=blink&section=footer" />
</div>
