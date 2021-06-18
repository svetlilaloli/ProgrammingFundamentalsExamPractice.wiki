# Care Of Puppy

Annie found a puppy so she needs to take care of it until she finds someone to adopt him. The puppy eats daily a certain amount of food. Write a program that checks if the amount of food that is purchased for the puppy will be enough until the puppy is adopted.
## Input
Read from the console:
- The purchased amount of food for the puppy in kilograms - an **integer** in the range [1 … 100]
- On the next lines, until you receive the "**Adopted**" command, you will receive how many grams the puppy eats at each feeding - an **integer** in the range [10 … 1000]
## Output
Print one line on the console:
- If the amount of food is enough, print: **"Food is enough! Leftovers: {leftovers} grams."**
- If the amount of food is not enough, print: **"Food is not enough. You need {more food} grams more."**
## Examples
Input|Output|Comments
-----|------|--------
4<br>130<br>345<br>400<br>180<br>230<br>120<br>Adopted|Food is enough! Leftovers: 2595 grams.|The purchased amount of food is 4 kg = 4 * 1000 = 4000 grams.<br>The total amount of food the puppy ate before adoption is: 130 + 345 + 400 + 180 + 230 + 120 = 1405 grams.<br>This amount is less than originally purchased (4000 grams) => food remains, which is 4000 - 1405 = 2595 grams.
3<br>1000<br>1000<br>1000<br>Adopted|Food is enough! Leftovers: 0 grams.|
2<br>999<br>456<br>999<br>999<br>123<br>456<br>Adopted|Food is not enough. You need 2032 grams more.|