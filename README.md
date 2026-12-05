Roomies
Less roommate drama. More feeling at home.

Created by Lindsay Neal and Jisela Newman for the BTE 320 Pair-Programming Project.

Roomies is a Python notebook that helps roommates organize shared purchases, repayments, household supplies, and chores. We built it to make shared responsibilities easier to track in one place.
Features
- Household setup: Add roommates and reject blank or repeated names.
- Shared purchases: Split costs evenly or by custom percentages, with the option to leave roommates out of a purchase. Custom percentages must total 100% within the code's tolerance; otherwise, the purchase is not saved.
- Balances and repayments: View purchase history, see who owes money, record repayments, and display unpaid debts as reminders. A positive balance means someone is owed money; a negative balance means they owe money.
- Chores: Turn tasks on or off, add custom chores worth 1–3 effort points, and assign active chores from heaviest to lightest to the roommate with the lowest point total. A perfectly equal split is not always possible.
- Supplies: Track whether paper towels, dish soap, and trash bags are In stock, Low, or Out. Record the last buyer when marking an item In stock and view a restock list.
- Pandas tables: Display purchase history, balances, chores, assignments, and supply information in readable tables.
How to run
Use Google Colab or a Jupyter notebook environment with Python 3 and Pandas installed.
1. Open Roomies_update.ipynb in your notebook environment.
2. Run Block 1 to import Pandas and define the classes and table helper.
3. Run Block 2 to define the input helpers.
4. Run Block 3 and enter the number of roommates and their names.
5. Run Block 4 and select a menu option from 1–11. Follow the prompts and choose 11 to quit.
Use whole numbers for roommate counts, menu selections, and chore points. Enter roommate names with the same capitalization used during setup. When adding a purchase, press Enter at the exclusion prompt to include everyone, or enter names separated by commas. Enter y for an even split or n for custom percentages.
Code structure
Block	Purpose
1	Defines Roommate, Expense, Chore, SharedItem, and Household, plus the show() function for Pandas tables.
2	Defines ask_number() and ask_name() for numeric input and existing roommate names.
3	Creates a household and collects roommate names.
4	Runs the interactive menu and handles user choices.


The project uses classes and objects, dictionaries, lists, sets, loops, conditionals, comprehensions, exception handling, and Pandas. It does not use external APIs, web frameworks, or machine learning.
Example
If Alex pays $30 for cleaning supplies shared equally with Bailey and Casey, each person's share is $10. Alex's balance becomes +$20, while Bailey and Casey each have −$10. Recording Bailey's $10 repayment changes Bailey's balance to $0 and Alex's to +$10.
Current limitations
Household data is kept in memory, with no save/reload feature. Rerunning Block 3 creates a fresh household and clears its data; restarting the runtime also loses that data. Reminders are displayed in the notebook, not sent as notifications. Updating a supply does not automatically record an expense—add that purchase separately through the menu.
