# 🎓 Student Management System (SQL)

A database-driven project designed to efficiently manage and organize student information using *SQL*.  
This project focuses on performing essential academic operations such as student registration, course management, attendance tracking, and grade recording — ensuring structured and accessible data storage.

---

## 🚀 Features

- 🧩 *Relational Database Design:*  
  Built normalized tables for students, courses, attendance, and grades to ensure minimal redundancy and improved data integrity.

- 🔍 *SQL Operations:*  
  Supports complete CRUD operations (Create, Read, Update, Delete) for managing student and course records.

- 📊 *Advanced Queries:*  
  Implemented joins, subqueries, and aggregate functions to generate analytical reports — such as student performance summaries and course enrollment lists.

- 🔐 *Data Integrity:*  
  Used primary keys, foreign keys, unique constraints, and indexing for efficient and consistent database performance.

- ⚙ *Scalability:*  
  Designed to be extended for additional modules like faculty management, timetables, and fee tracking.

---

## 🧱 Database Schema

*Main Tables:*
- students – Stores student details (ID, name, age, department, contact info).  
- courses – Contains course codes, titles, and credits.  
- enrollments – Maps students to the courses they have taken.  
- attendance – Tracks student attendance records.  
- grades – Stores exam scores and final grades.

---

## 🛠 Technologies Used

- *Database:* MySQL / SQL  
- *Tools:* MySQL Workbench / phpMyAdmin  
- *Optional Frontend Integration:* PHP, Python (for UI connectivity)

---

## 💻 Sample SQL Queries

```sql
-- Retrieve all students with their enrolled courses
SELECT s.student_name, c.course_title
FROM students s
JOIN enrollments e ON s.student_id = e.student_id
JOIN courses c ON e.course_id = c.course_id;

-- Get average marks per student
SELECT student_id, AVG(grade) AS avg_score
FROM grades
GROUP BY student_id
ORDER BY avg_score DESC;

-- Update student contact information
UPDATE students
SET contact_no = '9876543210'
WHERE student_id = 102;
