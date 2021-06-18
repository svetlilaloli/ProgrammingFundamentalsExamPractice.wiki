# Food For Pets

Annie has two pets - a dog and a cat. Write a program that makes statistics on pets' food for a certain number of days. Every day the dog and the cat eat a different amount of their common food. Every third day they receive a prize - biscuits. The amount of biscuits is 10% of the total food eaten for the day.
Your program should print statistics on the number of biscuits they ate, what percentage of the initial amount of food they ate and what percentage of the food ate the dog and how much the cat ate.
## Input
The input is read from the console.
- On the first line will be given the **number of days** - an **integer** in the range [1 … 30]
- On the second line will be given the total amount of food - a **real** number in the range [0.00 … 10000.00]

Then for **each day** read:
 - The amount of food eaten by the dog - an **integer** in the range [10 … 500]
 - The amount of food eaten by the cat - an **integer** in the range [10 … 500]
## Output
Print on the console the following lines:

**"Total eaten biscuits: {number of biscuits eaten} gr."**<br>
**"{percentage of food eaten}% of the food has been eaten."**<br>
**"{percentage of food eaten by the dog}% eaten from the dog."**<br>
**"{percentage of food eaten by the cat}% eaten from the cat.**

The number of biscuits eaten must be rounded to the nearest whole number and the percentage of food must be formatted to the **second** decimal place.
## Examples
Input|Output|Comments
-----|------|--------
3<br>1000<br>300<br>20<br>100<br>30<br>110<br>40|Total eaten biscuits: 15gr.<br>60.00% of the food has been eaten.<br>85.00% eaten from the dog.<br>15.00% eaten from the cat.|There are 3 days and a total amount of food is 1000g.<br>On the first day:<br>The dog eats 300 g, the cat eats 20 g.<br>On the second day:<br>The dog eats 100 g, the cat eats 30 g.<br>On the third day:<br>The dog eats 110 g, the cat eats 40 g.<br>On this day they should also receive a prize - biscuits:<br>10% of 110 + 40 - 15 g.<br>Total food eaten: 600 g.<br>Food eaten by the dog: 510 g, by the cat: 90 g.<br>600g of 1000g = 60% of the food is eaten.<br>510g of 600g = 85% was eaten by the dog.<br>90g of 600g = 15% was eaten by the cat
3<br>500<br>100<br>30<br>110<br>25<br>120<br>35|Total eaten biscuits: 16gr.<br>84.00% of the food has been eaten.<br>78.57% eaten from the dog.<br>21.43% eaten from the cat.|