# Agency Profit

Write a program that calculates the profit of an airline ticket agency. The agency
sells airline tickets to various airlines. You will receive information about the number of tickets sold
for adults and the number of sold children's tickets. The net price of an adult ticket is determined by
the airline, and the children's ticket is 70% cheaper. The agency adds to the net price of each ticket
service fee. The final profit of the Agency is 20% of the total price of all tickets.
## Input
5 lines are read from the console:
1. Name of the airline - **text**
2. Number of tickets for adults - an **integer** in the range [1 … 400]
3. Number of children's tickets - an **integer** in the range [25 … 120]
4. Net ticket price for an adult - a **real** number in the range [100.0 … 1600.0]
5. The price of the service fee - a **real** number in the range [10.0 … 50.0]

## Output
Print the final sales profit on the console in the following format:

**"The profit of your agency from {airline name} tickets is {profit for agency} lv."**

The price of the profit should be formatted to the **second** digit after the decimal point.

## Sample input and output
Input|Output|Comments
-----|------|--------
WizzAir<br>15<br>5<br>120<br>40|The profit of your agency from WizzAir tickets is 556.00 lv.|Net cost of child ticket: 120 - 70% = 36 lv.<br>Ticket price for an adult with service fee: 120 + 40 = 160 lv.<br>Price of children's ticket with service fee: 36 + 40 = 76 lv.<br>The total price of all tickets: (5 * 76) + (15 * 160) = 2780 lv.<br>Profit: 20% of 2790 = 556 lv.
Ryanair<br>60<br>23<br>158.96<br>39.12|The profit of your agency from Ryanair tickets is 2776.28 lv
