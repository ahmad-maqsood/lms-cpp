
Readme · MD
# LMS: Learning Management System in C++
 
A console-based Learning Management System with a student portal and an admin (teacher) portal. Built as the CS-409 Object-Oriented Programming project at the University of Agriculture, Faisalabad (BSSE 3rd semester, Fall 2025).
 
Everything lives in one file, `main.cpp`. Records are stored in plain text files in `data/` and are loaded at startup and saved when the program exits.
 
## Features
 
**Students**
- Create an account with a name and a 13-digit CNIC (no dashes). The program generates an AG number (`2024ag` + 4 random digits) and a 5-digit password and shows them once.
- Log in with AG number or CNIC plus password
- View own info and GPA / CGPA, change password, submit a review
**Admin**
- View all students, or look one up by AG number or CNIC
- Edit a student's info or remove a student
- Read all submitted reviews
- View and edit the admin's own info (protected by a security question)
- Switch to another account without restarting
**Accounts and recovery**
- After 3 failed logins, the program offers a password reset
- A reset needs the student's AG number and a recovery key
**Validation**
- Names: letters and spaces only, stored in upper case
- CNIC: exactly 13 digits
- Duplicate CNICs are rejected, and generated AG numbers are checked for uniqueness
- New passwords: at least 5 characters (students), at least 8 (admin)
## Build and run
 
```
g++ -std=c++17 main.cpp -o main
./main
```
 
On Windows, run `main.exe`. Run it from the repository root, because the data files are read from the relative path `data/`.
 
The program clears the screen with `system("cls")`, which only works on Windows. On Linux or macOS, replace every `system("cls")` with `system("clear")` before compiling.
 
## Demo accounts
 
- **Admin:** AG# `2021ag2248`, password `CS-409-OOP`
- **Pre-loaded students:** log in with the first 7 digits of the CNIC as the username, as noted in the comment at the top of `main.cpp`
- Recovery keys are also listed in that comment
These are hardcoded demo credentials for the course project, not real accounts.
 
## How it is organized
 
Classes form an inheritance chain:
 
```
data           reads all files in the constructor, writes them in the destructor
└── main        registration, login, password reset
    ├── adminPortal
    └── (student portal)
```
 
`data` keeps each field in its own `std::vector<std::string>` (names, AG numbers, CNICs, passwords, GPAs, CGPAs, reviews). The vectors are parallel: index `i` in every vector is the same student.
 
## Known limitations
 
This is a course project, so it takes shortcuts a real system could not.
 
- **Passwords are stored and shown in plain text.** The admin's student list prints every student's password.
- **Recovery keys and the admin password are hardcoded in the source**, so anyone with the code can reset any student's password once they know an AG number.
- **Data is saved only on a normal exit.** Closing the window or a crash loses that session's changes.
- **Missing or empty data files can crash the program.** Many loops use `size() - 1`, which underflows on an empty vector, and the admin constructor reads `adminData[0]` without checking.
- **Parallel vectors are fragile.** One out-of-sync file shifts every record after it.
- **Windows-only screen clearing** (see above).
  
## Credits
 
Ahmad Maqsood, Moiz Aftab and Ahmed Ilyas. Course: CS-409 Object-Oriented Programming, instructor Sir Saeed Rasheed. Submitted 8 December 2025.
 
