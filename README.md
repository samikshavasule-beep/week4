# Yuva Intern — Week 4: File Handling (Expense Tracker)

A Python console-based Expense Tracker completed for **Week 4** of the **Yuva Intern Python Programming Winter Internship**, demonstrating persistent data storage using CSV files.

## Features

- **Add Expense:** Record date (`YYYY-MM-DD`), category, and amount (Rs.), saved immediately to `expenses.csv`
- **View All Expenses:** Display all saved records loaded from the CSV file
- **Category Totals:** Aggregate spending per category using dictionaries
- **Monthly Summary:** Show total spent, highest-spending category, and average spend per day
- **Persistent Storage:** Automatically reloads saved data across sessions

## Project Structure

```text
.
├── expense_tracker.py     # Main CSV-based Expense Tracker app
├── expenses.csv           # Saved expense records (auto-created or preloaded)
├── week4_notebook.ipynb   # Google Colab notebook (if uploaded)
└── README.md
