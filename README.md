# Simple Banking System (Python)

This is my first complete Object-Oriented Programming (OOP) project in Python.

At the time of building this project, I had recently started learning OOP concepts.  
Instead of limiting myself to small exercises, I decided to design and implement a simple but complete banking system to apply everything I had learned in a real scenario.

---

## Features
- Multiple banks (Melli, Saderat, Sepah, etc.)
- Customers can have accounts in multiple banks
- Each bank account has its own password
- Deposit, withdraw, and close account operations
- Full customer overview (all accounts, total balance, available balance)
- Persistent data storage (save/load from file)
- Login system with master password
- Input validation and error handling

---

### Future-Ready Design Decisions
- The system includes a **blocked balance mechanism** at the account level.
- This logic is intentionally implemented to support **future banking features** such as:
  - Loans
  - Installments
  - Temporary balance holds
- Although loan-related features are not implemented yet, the balance architecture is already prepared for them.

---

## Project Structure
├── main.py # Application entry point (menus and user interaction)
├── person.py # Person and customer-related logic
├── bank.py # Bank service logic
├── account_m.py # Account operations
├── decorators.py # Simple decorators used in the project
└── customer.txt # Persistent data storage


---

## What I Learned
- Proper separation of responsibilities between classes
- Practical use of composition over tightly coupled logic
- Handling circular imports using postponed type hints
- Designing safer input handling with `try/except`
- Refactoring flawed initial designs into cleaner solutions

---

## Known Limitations
- Custom exceptions could improve error handling
- Decorators are intentionally simple
- Overall architecture can be further optimized

These limitations reflect my knowledge level at the time of development and serve as a baseline for future improvements.

---

## Time Invested
Approximately **25 hours** over one week.

---

This project represents my first serious step toward building real Python applications.
Future projects will reflect more advanced design patterns and cleaner architecture.

---

## How to Run
```bash
python main.py

