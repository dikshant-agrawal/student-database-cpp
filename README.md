# Student Database — C++ Course & Enrollment Manager

A console-based student administration system in C++: students, courses (weekly and block), addresses, and enrollments with grades.

## What it does
Manages a database of students and courses through a simple console UI. Supports weekly recurring courses and block courses, student address data, enrollment with grade updates, and persistence.

## Features
- Class hierarchy: `Student`, `Address`, `Course` → `WeeklyCourse` / `BlockCourse`, `Enrollment`, `StudentDb`
- `SimpleUI` console front end (add/list students, enroll, grade, search)
- Clean separation of model and UI
- Doxygen documentation and UML diagrams

## Tech stack
C++ (C++17), STL, Doxygen, Eclipse CDT project.

## Build & run
```bash
g++ -std=c++17 myCode/*.cpp -o studentdb
./studentdb
```

