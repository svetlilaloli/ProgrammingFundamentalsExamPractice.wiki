# Cat Walking

Dany has to walk her cat daily, but she can't figure out how many minutes are enough. Knowing how many calories a cat eats per day, how many times, and for how long Dany walks the cat, write a program that calculates whether the walk is sufficient. For every minute of the walk, the cat burns 5 calories. The walk is enough if the cat burns 50% of the calories consumed.
## Input
The input will be read from the console and will contain exactly 3 lines:
- On the first line - minutes walk per day - an **integer** in the interval [1 ... 50]
- On the second line - the number of walks per day - an **integer** in the interval [1… 10]
- On the third line - the calories consumed by the cat per day - an **integer** in the range [100… 4000]
## Output
Print one line on the console:
- If the calories burned during the walk are more than or equal to 50% of the calories consumed during the day:

**"Yes, the walk for your cat is enough. Burned calories per day: {total burned calories from the walk}."**

- If the calories burned during the walk are less than 50% of the calories consumed during the day:

**"No, the walk for your cat is not enough. Burned calories per day: {total calories burned from the walk}."**
## Examples
Input|Output|Comments
-----|------|--------
30<br>3<br>600|Yes, the walk for your cat is enough. Burned calories per day: 450.|The cat walked 3 times for 30 minutes => total minutes walk -> 30 * 3 = 90 minutes<br>Total calories burned in one day of walking -> 90 * 5 = 450<br>50% of the calories consumed per day are: 50% of 600 = 300<br>450 > 300 => the walk is enough
15<br>2<br>500|No, the walk for your cat is not enough. Burned calories per day: 150.|