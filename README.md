Common SQL examples are short statements that create tables, pull and filter rows, combine data across tables, and add, update, or delete records.

Reading & Filtering Data

• Grab specific columns:sql
SELECT first_name, last_name FROM employees ORDER BY last_name;
Usa el código con precaución.
* **Filter with conditions (`WHERE`, `IN`, `LIKE`, `BETWEEN`):**
  ```sql
  SELECT studentID, FullName, sat_score
  FROM student
  WHERE (studentID BETWEEN 1 AND 5 OR FullName LIKE '%Maximo%')
    AND sat_score NOT IN (1000, 1400);

Adding, Updating & Deleting Rows

• Insert a row:sql
INSERT INTO greetings (id, message) VALUES (1, 'Hello, World!');
Usa el código con precaución.
* **Update existing data** (always double-check your `WHERE` clause so you don't overwrite the whole table) [0.7.2, 0.7.7]:
  ```sql
  UPDATE employees SET role = 'Senior Analyst' WHERE id = 42;
• Delete rows (preview with SELECT first):sql
DELETE FROM sessions WHERE expired = true;
Usa el código con precaución.

Grouping, Summaries & Joins

• Totals and filtering groups (SUM, COUNT, GROUP BY, HAVING):sql
SELECT region, SUM(revenue) AS total_sales
FROM invoices
GROUP BY region
HAVING SUM(revenue) > 10000;
Usa el código con precaución.
* **Joining tables (`INNER`, `LEFT`, `RIGHT`, `FULL`):**
  ```sql
  SELECT c.name, o.total
  FROM accounts c
  LEFT JOIN receipts o ON c.id = o.account_id;

Table Setup

• Create a table:sql
CREATE TABLE notes (
  note_id INT PRIMARY KEY,
  body VARCHAR(255)
);
Usa el código con precaución.

For hands-on practice, check out the interactive [W3Schools SQL Examples](https://www.w3schools.com/sql/sql_examples.asp) [0.7.2], [LearnSQL Query Examples](https://learnsql.com/blog/basic-sql-query-examples/) [0.7.6], or [freeCodeCamp SQL Examples](https://www.freecodecamp.org/news/sql-example/) [0.7.4].

<FollowUp>
If you want to tailor these examples, let me know:
* Your **database system** (PostgreSQL, MySQL, SQLite, SQL Server, etc.)
* Your **goal** (reporting, app queries, schema design)

I can rewrite the queries to match your exact dialect and tables.
</FollowUp>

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
