       
Visión general creada por IA

Examples of SQL are statements used to build, read, change, and remove data in a relational database—starting with SELECT, INSERT, UPDATE, DELETE, and CREATE.

Reading and filtering data

• Grab everything from a table: SELECT * FROM employees;
• Filter and sort rows:sql
SELECT first_name, last_name
FROM employees
WHERE department = 'Sales'
ORDER BY last_name DESC;
Usa el código con precaución.
(Uses WHERE to filter and ORDER BY to sort, defaulting to ascending if you omit DESC.)

Adding, changing, and deleting rows

• Insert a row: INSERT INTO Mattress_table (brand_name, cost) VALUES ('A', '499');
• Update existing rows: Preview with SELECT first, then run UPDATE with a WHERE clause so you don't overwrite the wrong records.
• Remove rows: Use DELETE carefully (ideally after backing up or checking a matching SELECT).

Combining tables and summarizing

• Join related tables: Use INNER JOIN, LEFT JOIN, RIGHT JOIN, or FULL OUTER JOIN to match rows across tables on a shared column (like customer_id or orderno).
• Group and aggregate: Combine GROUP BY and HAVING with functions like COUNT(), SUM(), AVG(), MIN(), and MAX() for totals and averages.

Creating structure

• Create a database and table:sql
CREATE DATABASE test_db;
CREATE TABLE greetings (
  id INT PRIMARY KEY,
  message VARCHAR(255)
);
Usa el código con precaución.
(Data definition commands also include ALTER, DROP, and TRUNCATE.)
For hands-on practice, check out the W3Schools SQL Examples interactive editor or the LearnSQL 20 Basic SQL Query Examples walkthrough.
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
