# Add Bags

Mimi bought plane tickets but later decided to add some luggage. Luggage charges are calculated based on the weight of checked luggage:
- up to 10 kg - 20% of the price of luggage over 20 kg
- between 10kg and 20kg incl. - 50% of the price of luggage over 20 kg.
- over 20 kg - the fee is read from the console

Depending on the number of days left to the trip, the price increases:
- more than 30 days - the price of luggage increases by 10%
- between 7 and 30 days incl. - the price of luggage increases by 15%
- less than 7 days - the price of luggage increases by 40%

Write a program that calculates how much Mimi will have to pay, based on the above conditions.
## Input
4 lines are read from the console:
1. The price of luggage over 20 kg - a **real** number in the range [10.0… 80.0]
2. Kilograms of luggage - a **real** number in the range [1.0… 32.0]
3. Days before the trip - an **integer** in the range [1… 60]
4. Number of bags - an **integer** in the range [1… 10]
## Output
Print on the console the price that Mimi will have to pay for the luggage, in the following format:

**"The total price of bags is: {the price of luggage} lv."**

The price should be formatted to the **second** digit after the decimal point.
## Examples
Input|Output|Comments
-----|------|--------
30<br>18<br>15<br>2|The total price of bags is: 34.50 lv.|The price for 18 kg luggage: 30/2 = 15 lv.<br>There are 15 days to the trip, so the price goes up with 15%: 17.25 BGN<br>Total amount to be paid: 17.25 * 2 = 34.50 BGN
25.50<br>5<br>36<br>6|The total price of bags is: 33.66 lv.|
63.80<br>23<br>3<br>1|The total price of bags is: 89.32 lv.|