# Fitness Card

Write a program that checks if the money initially available is enough to pay for a card for monthly access to the gym. The price of the card depends on the gender of the client and the sport they practice.
Gender|Gym|Boxing|Yoga|Zumba|Dances|Pilates
------|---|------|----|-----|------|-------
men|$42|$41|$45|$34|$51|$39
women|$35|$37|$42|$31|$53|$37

All student cards (under 19 years inclusive) have a 20% discount.
## Input
There will be four lines of input:
- The money we have - a **real** number in the range [10.00… 1000.00]
- Gender - **char** ('**m**' for man and '**f**' for a woman)
- Age - **integer** in the range [5… 105]
- Sport - **text** (one of the table above)
## Output
- If the money is enough, print:

**"You purchased a 1 month pass for {sport}."**
- If the money is not enough you need to calculate how much more money is needed:

**"You don't have enough money! You need $ {money} more."**

Format to the second decimal place.
## Examples
Input|Output|Comments
-----|------|--------
50<br>m<br>23<br>Gym|You purchased a 1 month pass for Gym.|The customer is a man who wants to buy a Gym card, which costs $42 and he has $50.<br>He is 23 years old and does not get a discount.<br>$42 <= $50 so he has enough money to buy a card.
20<br>f<br>15<br>Yoga|You don't have enough money! You need $13.60 more.|
10<br>m<br>50<br>Pilates|You don't have enough money! You need $29.00 more.|