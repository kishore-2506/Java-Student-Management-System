# Student Management System (Java)

A beginner-friendly, menu-driven console application for managing student records using Core Java.

## Features

- Add a student
- View all students
- Search for a student by ID
- Delete a student by ID
- Prevent duplicate student IDs
- Basic input validation

## Technologies and concepts

- Java
- Classes and objects
- Encapsulation
- ArrayList
- Loops and conditional statements
- Methods
- CRUD-style operations

## Requirements

- JDK 8 or later
- A terminal or Java IDE (such as IntelliJ IDEA, Eclipse, or VS Code)

## Run the project

Open a terminal in the project folder and run:

```bash
javac -d out src/Main.java
java -cp out Main
```

On Windows PowerShell or Command Prompt, the same commands work if the JDK `bin` folder is added to PATH.

## Notes

Student records are stored in memory using an `ArrayList`. They are cleared when the program exits. Database or file-based persistence can be added as a future improvement.

## Example menu

```text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. View All Students
3. Search Student by ID
4. Delete Student
5. Exit
Enter your choice:
```

## Author

Add your name here before publishing the repository.
