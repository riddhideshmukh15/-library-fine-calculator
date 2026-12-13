# 📚 Library Fine Management System

## Description
The Library Fine Management System is a Python-based project that helps manage student library fines. It allows users to calculate fines for late book returns, view records, mark fines as paid, search for students, and delete records.

## Features

1. **Calculate Fine** – Calculates the fine based on the number of late days.
2. **View All Records** – Displays all student records with book details, fine amount, and payment status.
3. **Pay Fine** – Allows users to mark an unpaid fine as paid.
4. **Search Student** – Searches for a student and displays their fine details.
5. **Delete Record** – Deletes a selected record from the system.
6. **Exit** – Closes the program.

## Fine Calculation Rules

| Late Days | Fine |
|---|---|
| 0 days | ₹0 |
| 1–5 days | ₹2 per day |
| 6–10 days | ₹2 for first 5 days + ₹5 per additional day |
| More than 10 days | ₹35 + ₹10 per additional day |

## Concepts Used
- Python Lists
- While Loop
- For Loop
- If-Else Conditions
- Nested Conditions
- User Input and Output
- `append()` method
- `pop()` method
- `enumerate()` function
- `len()` function
- String Methods (`lower()`)

## How It Works
1. The program displays a menu of six options.
2. The user selects an operation.
3. Student name, book name, and late days are entered to calculate the fine.
4. Records are stored in a list.
5. Users can view, search, update payment status, or delete records.
6. The program continues until the user selects Exit.

## Future Improvements
- Store records permanently using file handling.
- Add student ID for better record management.
- Generate detailed fine receipts.
- Prevent duplicate student records.

## Language
Python 3

## Author
Riddhi Deshmukh




