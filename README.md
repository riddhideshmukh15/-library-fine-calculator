# 📚 Library Fine Management System

## 📌 Description
The Library Fine Management System is a menu-driven Python project designed to manage library fines for students who return books late. It calculates fines based on late days, stores student records, tracks payment status, and allows users to search for student records.

## ✨ Features

1. **Calculate Fine:** Calculates fines according to the number of late days.
2. **View All Records:** Displays all student records, including student names, book names, late days, fine amounts, and payment status.
3. **Pay Fine:** Allows users to mark unpaid fines as paid.
4. **Search Student:** Searches for a student by name and displays their book details, fine amount, and payment status.
5. **Exit:** Safely exits the program.

## 💰 Fine Calculation Rules

| Late Days | Fine |
|---|---|
| 0 days | ₹0 |
| 1–5 days | ₹2 per day |
| 6–10 days | ₹5 per additional day |
| More than 10 days | ₹10 per additional day |

## 🛠️ Technologies Used
- Python 3
- Lists
- While Loop
- For Loop
- If-Else Statements
- Conditional Statements
- Enumerate Function
- String Methods (`lower()`)
- User Input and Output

## ▶️ How to Run

1. Install Python on your computer.
2. Clone or download this repository.
3. Open the project folder in VS Code.
4. Run the following command:

```bash
python library_fine.py
```

5. Select an option from the menu to manage library fine records.

## 🎯 Learning Outcomes
- Understanding list operations and nested lists.
- Implementing menu-driven programs.
- Using loops and conditional statements.
- Performing case-insensitive student searches.
- Managing records and updating payment status.
- Applying fine calculation logic.

## 👩‍💻 Author
Created as a beginner-friendly Python project to practice programming concepts and improve logical thinking.
