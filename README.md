# Canteen Billing & Sales Analyzer
CSE101 | Python capstone | Beginner-level console application

## Run in VS Code
1. Extract the ZIP and open the Canteen_Capstone folder in VS Code.
2. Open Terminal > New Terminal.
3. Run `python -m pip install -r requirements.txt`.
4. Run `python main.py` (use `py` instead of `python` on Windows if needed).
5. Choose 1 to see the menu, 2 to add an item, 5 to save a bill, or 6 to analyze sales. Close the graph windows to return to the menu.

## Files
- main.py: interactive menu and input validation
- models.py: MenuItem, Order, Bill, recursion and custom exception
- storage.py: JSON menu loader and CSV sales storage
- analysis.py: Pandas cleaning, NumPy statistics and Matplotlib charts
- generate_data.py: creates 80 synthetic records only if sales.csv does not already contain data
- menu.json: example food prices; sales.csv: synthetic sales records (not real canteen data)
- charts/ and insights.txt: analysis of the included sample data
- Capstone_Report.pdf: report draft with actual captured console output; add your name/roll details and your own VS Code screenshots if faculty requires them.

## Demo
Choose 2, item 1, quantity 2; then choose 2, item 4, quantity 1. Choose 5. The total is Rs.40. The cart clears and a new order is appended to the CSV. Choose 6 for analysis. The figures change after a new order.

## Viva
- Why JSON? It stores the structured menu in an easy-to-read format.
- Why CSV? It stores rows of sales, which Pandas can read directly.
- Where is encapsulation? MenuItem.__price and Order.__cart.
- Where is inheritance? Bill inherits Order.
- Where is polymorphism? Bill overrides display() and calls super().display().
- What is recursion? recursive_total calls itself until the index equals the length of the list.
- Where are data structures? Cart dictionary, list of line amounts, CSV row tuple, set of categories.
- What is a lambda? An anonymous function used to sort best sellers by units sold.
- Why groupby? It combines sales sharing a date, category, hour or order ID.
- Why NumPy? It computes total revenue and mean bill value from the order totals.
- How do you handle errors? int() conversion catches ValueError; InvalidOrderError rejects invalid item codes, quantities and removals.
- Are sample results actual sales? No; all 80 starter records are generated for demonstration.
