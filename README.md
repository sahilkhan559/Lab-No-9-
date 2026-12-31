# Lab 9 – File Handling in C++

## Overview
This lab focuses on file handling in C++. It demonstrates how to create files, write data, read data, and append new records using C++ file stream classes.

## Objectives
- Understand file handling in C++.
- Create and write data into text files.
- Read and display data from files.
- Append new records without deleting existing data.
- Understand file stream classes.

## Concepts Covered
- `ofstream` – Writing data to files.
- `ifstream` – Reading data from files.
- `fstream` – Reading and writing data.
- `open()` – Opening a file.
- `close()` – Closing a file.
- `ios::app` – Appending data to an existing file.

## Lab Tasks

### Task 1: Write Student Records
Take student name and marks as input and save them in `student.txt`.

### Task 2: Read Student Records
Read data from `student.txt` and display it on the console.

### Task 3: Sum of Five Numbers
Store five numbers in a file, read them back, and calculate their sum.

### Task 4: Append Student Record
Add a new student name and age to an existing file without deleting previous records.

## Technologies Used
- Programming Language: C++
- Version Control: Git & GitHub

## How to Run

1. Clone or download this repository.
2. Open the project in Visual Studio Code.
3. Compile the C++ file:

```bash
g++ lab9-files.cpp -o lab9
```

4. Run the program:

```bash
./lab9
```

On Windows:

```bash
lab9.exe
```

## Learning Outcomes
After completing this lab, students can perform basic file operations in C++ and understand how to store and retrieve data permanently.

## Author
Muhammad Sahil

**Course:** Software Construction and Development (SCD)

**Lab:** 09 – File Handling
