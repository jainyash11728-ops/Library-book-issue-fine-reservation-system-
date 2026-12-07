Library Management System

Developer Information

- Developer: Yash Jain
- Project Name: Library Management System
- Programming Language: C++
- Project Type: Console-Based Application

1. Project Overview

The Library Management System is a C++ console-based application designed to manage library operations efficiently. It allows users to add books, register members, issue and return books, reserve unavailable books, and calculate fines for late returns.

The project demonstrates important Object-Oriented Programming (OOP) concepts and Dynamic Memory Management in C++.

2. Project Objectives

- Manage book records efficiently.
- Register and manage library members.
- Maintain issued book information.
- Calculate fines for late book returns.
- Provide a reservation facility.
- Demonstrate deep copy and move operations.
- Understand dynamic memory allocation and deallocation.

3. Main Features

Book Management

- Add new books using Book ID and title.
- Display all registered books.
- Check book availability.
- Maintain reservation information.

Member Management

- Register members using default constructor.
- Register members using parameterized constructor.
- Display member details.
- Maintain issued book records.

Book Issue

- Issue available books to registered members.
- Set a 14-day return period.
- Prevent issuing unavailable books.
- Prevent a member from issuing the same book twice.

Book Return and Fine Calculation

- Return issued books.
- Calculate late return days.
- Calculate fines automatically.
- Fine rate: Rs. 10 per late day.
- Automatically issue returned books to the next eligible reserved member.

Book Reservation

- Reserve unavailable books.
- Maintain reservation order.
- Prevent duplicate reservations by the same member.

Deep Copy Demonstration

- Create a copy of an existing member.
- Allocate separate memory for issued book records.
- Modify the copied member independently.
- Verify that the original member remains unchanged.

4. OOP Concepts Used

Concept| Implementation
Class and Object| Book, Member, Library
Default Constructor| Member()
Parameterized Constructor| Member(int, string)
Copy Constructor| Deep copying member records
Destructor| Releases dynamically allocated memory
Encapsulation| Private member variables
Dynamic Memory Allocation| new and delete[]
Copy Assignment| operator=
Move Constructor| Transfers ownership of memory
Move Assignment| Transfers resources between objects

5. Data Structures Used

- Structure: IssuedBook stores Book ID and due day.
- Vector: Stores books, members, and reservations.
- Dynamic Array: Stores issued book records.
- Linear Search: Finds books and members using their IDs.

6. Fine Calculation

The project uses the following formula:

Late Days = Current Day - Due Day

Fine = Late Days × Rs. 10

If a book is returned before or on its due day, no fine is charged.

7. Technologies and Header Files

- C++
- iostream
- vector
- string
- algorithm

8. Software Requirements

- Windows / Linux / macOS
- GCC or MinGW C++ Compiler
- Visual Studio Code or any C++ IDE

9. Project Structure

Library-Management-System/
│
├── main.cpp
└── README.md

10. How to Compile and Run

Step 1: Compile the program

g++ main.cpp -o library

Step 2: Run the program

Windows:

library.exe

Linux / macOS:

./library

11. Main Menu Options

1. Add Book
2. Add Member (Default Constructor)
3. Add Member (Parameterized Constructor)
4. Issue Book
5. Return Book and Calculate Fine
6. Reserve Book
7. Display All Books
8. Display All Members
9. Demonstrate Deep Copy
10. Exit

12. Learning Outcomes

- Understanding Object-Oriented Programming in C++.
- Implementing constructors and destructors.
- Understanding deep copy and move semantics.
- Managing dynamic memory using pointers.
- Working with vectors and structures.
- Implementing a real-world library management application.

13. Conclusion

This project provides a practical implementation of C++ programming concepts through a Library Management System. It demonstrates how classes, constructors, destructors, dynamic m
