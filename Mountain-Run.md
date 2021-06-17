# Mountain Run

George decides to improve the record for the fastest climb to Mont Blanc. You will receive the record in seconds, that George has to improve, the distance in meters he has to climb, and the time in seconds for which he climbs 1 meter. Write a program that calculates how he did with the task, given that: the slope of the terrain slows him down every 50 m by 30 seconds. 

Calculate the time in seconds for which George will climb the distance to the top and the difference from the record.

When calculating how many times George will slow down as a result of the slope of the terrain, the result should be rounded down to the nearest whole number.
## Input
3 lines are read from the console:
1. The record in seconds - a **real** number in the range [0.00… 100000.00]
2. The distance in meters - a **real** number in the range [0.00… 100000.00]
3. The time in seconds for which he climbs 1 m - a **real** number in the range [0.00… 1000.00]
## Output
Print on the console:
- If George has improved the record:

**"Yes! The new record is {George's time} seconds."**

- If it has NOT improved the record:

**"No! He was {slow seconds} seconds slower."**

The result must be formatted to the **second** decimal place.
## Examples
Input|Output|Comments
-----|------|--------
10164<br>1400<br>25|No! He was 25676.00 seconds slower.|George has to climb 1400 m -> 1400 * 25 = 35000 sec.<br>Every 50 meters, 30 seconds are added to his time: (1400/50) * 30 = 840 sec.<br>Total time: 35000 + 840 = 35840 sec.<br>Because 10164 < 35840, he did not improve the record.<br>He was slower with: 35840 - 10164 = 25676 sec.
5554.36<br>1340<br>3.23|Yes! The new record is 5108.20 seconds.|George has to climb 1340 m -> 1340 * 3.23 = 4328.20 sec.<br>Every 50 meters, 30 seconds are added to his time: 1340/50 = 26.8<br>-> rounded down = 26 times add 30 seconds: 26 * 30 = 780 sec.<br>Total time: 4328.20 + 780 = 5108.20 sec.<br>The record is improved because 5108.20 < 5554.36
1377<br>389<br>3|No! He was 0.00 seconds slower.|