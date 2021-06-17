# Supplies For School

The school year has already started and the head of 10B class - Ani has to buy a certain number of packs of pens, packs of felt-tipped pens, and a board cleaner liquid. She is a regular customer of an office store, and she has got a discount, which represents some percentage of the total.

Write a program that calculates how much money Annie will need to pay the bill, considering the following prices:
- A pack of pens - 5.80 BGN 
- A pack of felt-tipped pens - 7.20 BGN
- Board cleaning liquid - 1.20 BGN(per liter)
## Input
4 numbers are read from the console:
- On the **first** line - number of packs of pens. **Integer** in the interval [0 ... 100]
- On the **second** line - number of packs of felt-tipped pens. **Integer** in the interval [0 ... 100]
- On the **third** line - number of liters of board cleaning liquid. **Real** number in the interval [0.00… 50.00]
- On the **fourth** line - discount percentage. **Integer** in the interval [0 ... 100]
## Output
Print on the console how much money Annie will need to pay her bill.<br>
The result should be formatted to the **third** decimal place.
## Examples
Input|Output|Comments
-----|------|--------
2<br>3<br>2.5<br>25|27.150|Price of pens packs = 2 * 5.80 = 11.60<br>Price of felt-tipped pens packs = 3 * 7.20 = 21.60<br>Price of the cleaning liquid = 2.5 * 1.20 = 3.00<br>Price for all items = 11.60 + 21.60 + 3.00 = 36.20<br>Price with discount = 36.20 - (36.20 * 25) / 100) = 27.150
4<br>2<br>5<br>13|37.932|
7<br>8<br>0.5<br>45|54.340|