# Aluminum Joinery

Company-manufacturer of aluminum windows accepts orders for manufacturing and installation with the following price list for one piece. 

Size|Price per item|Discount
----|--------------|--------
90X130|110 BGN|More than 30 -> 5%<br>More than 60 -> 8%
100X150|140 BGN|More than 40 -> 6%<br>More than 80 -> 10%
130X180|190 BGN|More than 20 -> 7%<br>More than 50 -> 12%
200X300|250 BGN|More than 25 -> 9%<br>More than 50 -> 14%

The company only accepts wholesale orders (**over 10**). Depending on the number of joinery ordered, the company makes a different discount to its customers.
The company also offers **delivery** for 60 BGN.
If the order exceeds **99 pieces** - on the final price an **additional 4% discount** is charged (after the delivery charge, if any).
When ordering **less than 10 pcs. "Invalid order"** to be written on the console.
## Input
There will be three lines of input:
1. The number of joinery - an **integer** in the range [0..1000];
2. Type of joinery - **text** "90X130" or "100X150" or "130X180" or "200X300";
3. Delivery method - **text** "With delivery" or "Without delivery"
## Output
Print on the console the value of the order, in the following format:

**"{Total value of the order} BGN"**

Format the result to the **second** digit after the decimal point.
## Examples
Input|Output|Comments
-----|------|--------
40<br>90X130<br>Without delivery|4180.00 BGN|The total price is: 40 pcs. * 110 BGN = 4400.00 BGN<br>For more than 30 pcs. – 5% discount. 4400 – 5% = 4180.00 BGN<br>Without delivery -> no delivery charged.
105<br>100X150<br>With delivery|12758.40 BGN|Total price: 105 pcs. * 140 BGN = 14700.00 BGN<br>For more than 80 pcs. – 10% discount -> 13230.00 BGN<br>With delivery - 13230.00 + 60.00 = 13290.00 BGN<br>For more than 99 pcs. – 4% additional discount = 12758.40 BGN
2<br>130X180<br>With delivery|Invalid order|Order less than 10 pieces
