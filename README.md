[](README.md)# Library Book Issue, Fine and Reservation System

A beginner-friendly, menu-driven **C++17 console application** for
managing library books, members, book issuing, returns, overdue fines,
and reservations. This project demonstrates important Object-Oriented
Programming (OOP) concepts, including constructors, deep copy, dynamic
memory allocation, destructors, `static` members, and `const` members.

## Project Information

  Item            Details
  --------------- -------------------------------------------------
  Project title   Library Book Issue, Fine and Reservation System
  Domain          Library Management
  Language        C++
  Standard        C++17
  Application     Console-based (no GUI)
  Main classes    `Book`, `Member`, `Library`

## Features

-   Add books with a unique book ID and title.
-   Register library members.
-   Demonstrate default, parameterized, and copy constructors.
-   Issue books to registered members.
-   Return books and calculate overdue fines.
-   Reserve books that are currently issued.
-   Automatically offer a returned book to the next waiting reservation.
-   Display all books and members.
-   Demonstrate deep copying of a member's dynamically allocated
    issued-book list.
-   Track the number of currently alive `Member` objects using a static
    data member.
-   Release dynamically allocated memory in the destructor.

## OOP Concepts Demonstrated

  -----------------------------------------------------------------------
  Concept                             Where it is used
  ----------------------------------- -----------------------------------
  Class and objects                   `Book`, `Member`, and `Library`

  Default constructor                 `Member()`

  Parameterized constructor           `Member(int, const string&)`

  Copy constructor                    `Member(const Member&)`

  Deep copy                           Copy constructor allocates separate
                                      arrays and copies values

  Dynamic memory allocation           `new[]` for issued-book IDs and due
                                      days

  Destructor                          `~Member()` uses `delete[]`

  Static data member                  `Member::liveMembers`

  Const data members                  `Book::bookId` and
                                      `Member::memberId`
  -----------------------------------------------------------------------

### How deep copy works

Each `Member` object owns its own dynamically allocated arrays:

-   `issuedBookIds` stores the IDs of books issued to that member.
-   `dueDays` stores the corresponding due day for each issued book.

When the copy constructor is called, it allocates new arrays and copies
the values from the original object. The copied member therefore has
independent memory. Modifying the copied list does not modify the
original list.

## Project Structure

``` text
Library-Management-Project/
├── LibraryBookIssueFineReservation.cpp
├── README.md
├── Library_Project_Report.docx
├── Library_Project_Presentation.pptx
└── Sample_Output.txt
```

The `.cpp` file contains the complete source code. The report and
presentation are supporting college-submission documents.

## Requirements

-   A C++ compiler that supports C++17.
-   GCC/MinGW on Windows, or GCC/Clang on Linux and macOS.
-   A terminal or command prompt.

## Compile and Run

### Windows (PowerShell with GCC/MinGW)

Open PowerShell in the folder containing the source file.

Compile:

``` powershell
g++ -std=c++17 LibraryBookIssueFineReservation.cpp -o LibrarySystem.exe
```

Run:

``` powershell
.\LibrarySystem.exe
```

### Linux

Compile:

``` bash
g++ -std=c++17 LibraryBookIssueFineReservation.cpp -o LibrarySystem
```

Run:

``` bash
./LibrarySystem
```

### macOS

If a C++17-compatible compiler is installed:

``` bash
clang++ -std=c++17 LibraryBookIssueFineReservation.cpp -o LibrarySystem
./LibrarySystem
```

## Menu Options

When the program starts, it displays the following menu:

``` text
1. Add book
2. Register member (parameterized constructor)
3. Demonstrate default constructor
4. Issue book
5. Return book and calculate fine
6. Reserve book
7. Display all books
8. Display all members
9. Demonstrate deep copy
10. Show static member count
0. Exit
```

Choose an option by entering its number and follow the prompts.

## Fine Calculation Rules

-   Standard loan period: **14 days**.
-   Fine: **Rs. 10 per overdue day**.
-   No fine is charged when a book is returned on or before its due day.

Formula:

``` text
Late days = max(0, Current day - Due day)
Fine = Late days * 10
```

Example: If the due day is 24 and the book is returned on day 27:

``` text
Late days = 27 - 24 = 3
Fine = 3 * Rs. 10 = Rs. 30
```

The program uses manually entered day numbers for a simple
demonstration; it does not use calendar dates.

## Demonstrating Deep Copy

1.  Add a book and register a member.
2.  Issue the book to that member.
3.  Select menu option `9` (Demonstrate deep copy).
4.  Enter the member ID.
5.  The program creates a copy using the copy constructor.
6.  It adds a test entry to the copied member's list only.
7.  Compare the original and copied member displays. The original list
    remains unchanged.

The temporary copied object is destroyed when the demonstration ends,
and its destructor releases its own arrays.

## Sample Session

``` text
Book added successfully.
Member registered successfully.
Book issued successfully. Due day: 24.

Book returned successfully.
Late days: 3
Fine: Rs. 30

Creating deep copy...
Original member: Book ID 101, Due day 44
Copied member:   Book ID 101, Due day 44

Added test book 9999 to copied member only.
Original after modification: Book ID 101 only
Copy after modification: Book ID 101 and Book ID 9999

Deep copy works: original list remains unchanged.
```

See `Sample_Output.txt` for a sample session.

## Important Notes and Limitations

-   This is a **console application**, not a web application or a
    separate network backend/API.
-   It does not use a database or save records to files. Book and member
    records exist in memory only and are lost when the program exits.
-   The current day is entered manually as an integer.
-   The default constructor is demonstrated using a temporary object.
    Registered members use the parameterized constructor because
    `memberId` is a `const` data member and cannot be changed after
    construction.
-   The project is intended for learning and demonstration, not as a
    production library system.

## Possible Future Enhancements

-   Save and load records using file handling.
-   Use a database such as MySQL or SQLite.
-   Add member login and librarian authentication.
-   Use actual calendar dates for due-date and fine calculation.
-   Add search, edit, and report features.
-   Build a graphical or web-based interface.

## Author

**Name:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\
**Roll Number:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\
**Class / Semester:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\
**College:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## License

This project is prepared for educational and college-submission
purposes.
