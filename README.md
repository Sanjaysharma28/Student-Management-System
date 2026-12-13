# Student-Management-System

Student Management System

A command-line application built with Python and MySQL to manage student information and academic records.

Features
CRUD operations: add, view, update and delete student records
SQL queries (parameterised) to store, search and retrieve student details
Search by roll number or by name
Input validation for roll number, name, email, phone, department, year and CGPA
Exception handling for invalid input, duplicate records, database errors and connection failures
Transactions with commit and rollback so a failed write never leaves partial data
Tech stack

Python 3.8+, MySQL 8 (or MariaDB), mysql-connector-python

Setup
Install and start MySQL.
Install the dependency:
bash
pip install -r requirements.txt
Set your database credentials (the database and table are created automatically):
bash
# macOS / Linux
export DB_USER=root
export DB_PASSWORD=your_password

# Windows (PowerShell)
$env:DB_USER="root"; $env:DB_PASSWORD="your_password"

Optional: DB_HOST (default localhost), DB_PORT (default 3306), DB_NAME (default student_db).

Run:
bash
python student_management.py

schema.sql contains the same table definition if you prefer to create it manually.

Menu
1. Add student
2. View all students
3. Search student
4. Update student
5. Delete student
6. Exit
Database schema
Column	Type	Notes
id	INT, auto-increment	Primary key
roll_no	VARCHAR(20)	Unique, required
name	VARCHAR(100)	Required
email	VARCHAR(100)	Unique, required
phone	VARCHAR(15)	Optional, 10 digits
department	VARCHAR(50)	Required
year_of_study	TINYINT	1 to 4
cgpa	DECIMAL(4,2)	0 to 10
created_at	TIMESTAMP	Defaults to now
Project structure
student-management-system/
├── student_management.py   # application (validation, SQL layer, menu)
├── schema.sql              # table definition
├── requirements.txt
└── README.md
