Assignment 5 — SQL and Database
1. Design Student, Course, and Enrollment tables with primary keys and foreign-key relationships.
2. Insert at least ten student records and five course records.
3. Write SELECT queries using WHERE, IN, BETWEEN, and LIKE.
4. Write INNER JOIN and LEFT JOIN queries to display student-course information.
5. Use GROUP BY, HAVING, COUNT, and AVG to produce a course-wise report.
6. Demonstrate a transaction using COMMIT and ROLLBACK in a test database.


Normalization 

The database is normalized to reduce redundancy and improve data integrity.
- Student stores only student details.
- Course stores only course information.
- Enrollment links students and courses using foreign keys and stores marks.
This design satisfies Third Normal Form (3NF) because each table stores information about a single entity, and non-key attributes depend only on the primary key.


Transaction Behavior

Transactions ensure that database operations are performed safely.
- COMMIT permanently saves all changes made during a transaction.
- ROLLBACK cancels all uncommitted changes and restores the database to its previous state.
Transactions help maintain data consistency and integrity, especially when multiple operations are performed together.
