# 🏫 School Management System (Java OOP Project)

This is a simple School Management System built using Java to demonstrate core Object-Oriented Programming concepts like encapsulation, inheritance, abstraction, and polymorphism.

## 📁 Project Structure


## 💡 Features

- Track students and teachers
- Calculate total money earned and spent by the school
- Add new teachers and students dynamically
- Display financial statistics

## 👩‍🏫 Classes & Responsibilities

- `Student` - stores id, name, grade, and fees paid
- `Teacher` - stores id, name, salary, and salary received
- `School` - maintains list of students and teachers, handles finances
- `Main` - contains main method to run and test the program

## 🔁 OOP Concepts Used

- ✅ Encapsulation: All class fields are private with getters/setters
- ✅ Abstraction: Each class has clear responsibilities
- ✅ Inheritance: (not used directly here, but can be extended)
- ✅ Polymorphism: Can be used by overriding `toString()` or extending classes later

## ✅ Sample Output

```text
Satya paid fees of $5000
Total money earned by the school: $5000

Mani has received salary of $2000
Total money spent by the school: $2000
Total money left: $3000
classDiagram
    class School {
        List~Teacher~ teachers
        List~Student~ students
        int totalMoneyEarned
        int totalMoneySpent
    }

    class Teacher {
        int id
        String name
        int salary
        int salaryEarned
    }

    class Student {
        int id
        String name
        int grade
        int feesPaid
        int feesTotal
    }

    School --> Teacher
    School --> Student
 
## 🛠 How to Run

> You can run the code using any Java IDE (IntelliJ, VS Code) or from terminal.

```bash
javac *.java
java Main
