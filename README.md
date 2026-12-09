**What it does**
This program manages and tracks the orders that come in to an online coffee company. Some of it's features include totaling each order, calculating the average order value, prints customer receipts, applies member discounts, checks stock for products that need to be ordered, and has a new addition that allows for customers order's to be searched by their name. 

**How to run**
  Download order_tracker.py
  Open file in VS Code
  Run the program and look at the results in the terminal.

**Bugs I found and fixed**
  For the member discount it originally had added the discount instead of subtracting so they would have ended  up paying more instead of less.
  I removed the minus one from the grand total average order value so that the average is now correct.
  In the receipt part the word address was spelled wrong so I made sure to correct it. 
  I removed the minus one from the stock report so that every item is checked now. 

**What I changed**
  I broke the program down into separate functions to make sure the code is easier to read. I also made sure to replaced vague variable names with more descriptive ones.
  I added a new function find_orders(customer), which searches for a customer's orders. The code demonstrates it by searching for Cara's order.
