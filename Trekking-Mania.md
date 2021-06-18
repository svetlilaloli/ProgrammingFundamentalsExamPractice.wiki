# Trekking Mania

Hikers from all over the country gather in groups and mark the next peaks to climb. According to the size of the group, the hikers will climb various peaks:

- Group of up to 5 people - Musala
- Group from 6 to 12 - Mont Blanc
- Group from 13 to 25 - Kilimanjaro
- Group from 26 to 40 - K2
- Group of 41 or more - Everest

Write a program that calculates the percentage of climbers climbing each peak.
## Input 
- On the first line, you will receive the **number of groups** of climbers - an **integer** in the range [1 ... 1000]
- For each group on a separate line you will receive **the number of people in the group** - an **integer** in the range [1 ... 1000]
## Output
Print 5 lines on the console, each containing a percentage between 0.00% and 100.00% to the nearest second decimal place.

First row - the percentage of climbing Musala<br>
Second row - the percentage of climbing Mont Blanc<br>
Third row - the percentage of climbing Kilimanjaro<br>
Fourth row - the percentage of climbers K2<br>
Fifth row - the percentage of climbing Everest<br>
## Examples
Input|Output|Comments
-----|------|--------
10<br>10<br>5<br>1<br>100<br>12<br>26<br>17<br>37<br>40<br>78|1.84%<br>6.75%<br>5.21%<br>31.60%<br>54.60%|All people 10 + 5 + 1 + .... + 78 = 326<br>6/326 * 100 = 1.84% climbing Musala<br>22/326 * 100 = 6.75% climbing Mont Blanc<br>17/326 * 100 = 5.21% climbers for Kilimanjaro<br>103/326 * 100 = 31.60% climbing K2<br>178/326 * 100 = 54.60% climbing Everest
5<br>25<br>41<br>31<br>250<br>6|0.00%<br>1.70%<br>7.08%<br>8.78%<br>82.44%|

