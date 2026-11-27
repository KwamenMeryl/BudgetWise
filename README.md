BudgetWise

Question:
How much was spent in each expense category, what is the total spending, and does the spending remain within a budget of €600?

Data:
The program reads data from an expenses.csv file containing the following fields: date,category,amount

Example:
date,category,amount
2024-01-01,Food,12.50
2024-01-02,Rent,350.00
2024-01-03,Transport,8.75

Valid categories are:
Rent
Food
Transport
Study
Leisure
Other

Run Command
Run the program from the terminal:
python expenses.py

The program reads expenses.csv, analyses the expenses, and creates output/category_totals.csv.

Findings

The program:
Calculates total spending by category.
Calculates total spending across all transactions.
Calculates the remaining budget from €600.
Identifies the category with the highest spending.
Reports whether the user is within or over budget.
Exports category totals to a CSV file.

Example output:
Summary
Transactions: 3
Total spent: €371.25
Remaining budget: €228.75
Largest category: Rent
Status: Within budget

Limitation
The program only accepts amounts in the format xx.xx and only allows the predefined categories. Any other category or invalid amount format will cause the program to stop with an error.