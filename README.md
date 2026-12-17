# Student Record Management System

## Project Overview
The **Student Record Management System** is a console-based application developed using the C programming language. It helps manage student information through a role-based login system.

The application provides different access levels for Admin, Staff and Guest users.

## Features

- **Login Authentication:** Secure login with username and password verification.
- **Role-Based Access:** Three user roles – Admin, Staff and Guest.
- **Add Student:** Add new student records with roll number, name and marks.
- **Display Records:** View all available student records.
- **Search Student:** Search student details using name or roll number.
- **Update Records:** Modify existing student information.
- **Delete Records:** Remove student records.
- **File Handling:** Store and retrieve student information using text files.
- **Login Attempts:** Maximum of three login attempts.

## User Roles

| Role | Permissions |
|---|---|
| Admin | Add, display, search, update and delete records |
| Staff | Display, search and update records |
| Guest | Display and search records |

## Technologies Used

- C Programming
- Structures
- Functions
- File Handling
- Pointers
- String Handling
- Conditional Statements and Loops

## Project Structure

```text
Student-Record-Management-System/
│
├── SRMS.c
├── students.txt
├── .gitignore
└── README.md
```

**Note:** `credentials.txt` is required by the current program at runtime, but should not be committed to a public repository. Create your own local credentials file.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Student-Record-Management-System
```

### 3. Compile the Program

```bash
gcc SRMS.c -o SRMS
```

### 4. Run the Application

On Windows:

```bash
SRMS.exe
```

On Linux/macOS:

```bash
./SRMS
```

## File Storage Format

**students.txt**

Stores student information in the following format:

```text
RollNumber Name Marks
```

**credentials.txt**

The application expects credentials in this format:

```text
Username Password Role
```

Roles: `ADMIN`, `STAFF`, `GUEST`.

Credentials are currently stored as plain text. This is a learning project and should not be used for real student data or production authentication without security improvements.

## Learning Outcomes

- Understanding file handling in C.
- Implementing role-based access control.
- Working with structures and functions.
- Performing CRUD operations.
- Developing menu-driven applications.

## Author

Developed as a C programming project to practice file handling, structures and basic student record management.
