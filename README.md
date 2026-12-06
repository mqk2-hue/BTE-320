# College Student Expense Splitter
** BTE 320 Final Project - Matthew Kadenacy and Sofia Scialli

This program helps friends split expenses equally. Each person enters their name and who they paid, and the program calculates everyone's equal share and who would pay who.

## How to Run
1. Open project in Google Collab and run each code box
2. Enter each group member's name
3. For each expense, enter a description, the person's name, a category, and the ammount
4. Press Enter on a blank expense description to finish and see all the expenses, category totals, individual balances, and suggested payments.

## How it Works
- The Person class tracks each person's payments and calculates their balance
- The Expense class stores the details after each payment
- All calculations use whole cents
- When the total cannot be divided evenly, the program gives the leftover cents to the people in the order that they were entered
- Pandas groups payments by category and adds their amounts to show where the group spent its money
