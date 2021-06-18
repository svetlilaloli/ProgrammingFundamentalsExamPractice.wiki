# Energy Booster

The season for climbing alpine peaks begins and all climbers stock up on energy gels for the climb. The company offers small (2 pcs.) and big (5 pcs.) sets of energy gels. The price of a gel depends on the fruit it is made of. Depending on the size of the set, the price is different. 
Size|Watermelon|Mango|Pineapple|Raspberry
----|----------|-----|---------|---------
2 pcs. (small)|56/pc.|36.66/pc.|42.10/pc.|20/pc.
5 pcs. (big)|28.70/pc.|19.60/pc.|24.80/pc.|15.20/pc.

Read from the console the fruit, the size of the package (small or big), as well as how many sets are ordered.<br>
Write a program that calculates the total price for the order.

For orders:
- from 400 BGN to 1000 BGN incl. there is a 15% discount
- for more than 1000 BGN orders the discount is 50%
## Input
There will be three lines of input:
1. Fruit - **text** - "Watermelon", "Mango", "Pineapple" or "Raspberry"
2. Set size - **text** "small" or "big"
3. Number of sets - **integer** in the range [1 … 10000]
## Output
Print on the console the total price, formatted to the second decimal place as shown: 

**"{price} lv."**
## Examples
Input|Output|Comments
-----|------|--------
Watermelon<br>big<br>4|487.90 lv.|The price of a large package of watermelon gels is 5 * 28.70 = BGN 143.50<br>The price of 4 sets: BGN 574<br>400 <= 574 <= 1000 -> the customer receives a 15% discount<br>15% of 574 = BGN 86.1 discount<br>Final price: 574 - 86.1 = BGN 487.9
Pineapple<br>small<br>1|84.20 lv.|
Raspberry<br>small<br>50|1000.00 lv.|
Mango<br>big<br>8|666.40 lv.|