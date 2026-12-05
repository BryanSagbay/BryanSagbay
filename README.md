SQL (Structured Query Language) examples range from basic queries that read or change table data to more advanced commands for reporting and combining tables. 

LearnSQL.com
 +2
Reading and Filtering Data
Get all rows and columns:
sql
SELECT * FROM customers;
Usa el código con precaución.
Filter rows with WHERE and sort with ORDER BY:
sql
SELECT name, city FROM customers
WHERE country = 'Canada'
ORDER BY name ASC;
Usa el código con precaución.
Adding, Updating, and Deleting Data
Insert a new record:
sql
INSERT INTO customers (name, city, country)
VALUES ('Samira Patel', 'Toronto', 'Canada');
Usa el código con precaución.
Update existing values:
sql
UPDATE customers
SET city = 'Ottawa'
WHERE name = 'Samira Patel';
Usa el código con precaución.
Delete specific rows:
sql
DELETE FROM customers
WHERE name = 'Samira Patel';
Usa el código con precaución.
Summaries and Combining Tables
Count and group records (COUNT and GROUP BY):
sql
SELECT country, COUNT(*) AS customer_count
FROM customers
GROUP BY country;
Usa el código con precaución.
Join two tables (INNER JOIN):
sql
SELECT orders.order_id, customers.name, orders.total
FROM orders
INNER JOIN customers ON orders.customer_id = customers.id;
Usa el código con precaución.
For hands-on practice, you can try runnable snippets in the W3Schools SQL Examples editor or browse beginner queries in the LearnSQL 20 Basic SQL Query Examples guide. On r/SQL on Reddit, multiple users noted using window functions like NTH_VALUE for real-world reporting tasks such as ranking or pulling top items per order. 

W3Schools
 +2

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
