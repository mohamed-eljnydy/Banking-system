# Banking System (Python + OOP + SQLite)

**Project I chose:** Option C, Banking System

This is a command-line banking program. It can create accounts, deposit, withdraw, transfer money between accounts, and print an account statement. All data is saved in a SQLite database (`bank.db`) and every operation is logged in a `transactions` table.

## What it does
- Create an account with an initial deposit and view its details
- Deposit and withdraw (the amount must be positive and a withdrawal cannot be more than the balance)
- Transfer money between two accounts in one step
- Log every deposit, withdrawal and transfer, and print a statement for any account
- Close (delete) an account

## How to run
1. Install Python 3 (only built-in libraries are used: `sqlite3` and `datetime`).
2. Open `banking_system.ipynb` in Jupyter Notebook, JupyterLab or VS Code.
3. Run the cells from top to bottom. Section 5 is a demo that runs automatically.
4. To use the interactive menu, remove the `#` before `main()` in the last cell and run it. The database file `bank.db` is created automatically the first time.
