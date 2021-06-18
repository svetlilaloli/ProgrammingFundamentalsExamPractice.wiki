# Suitcases Load

Write a program that helps load suitcases on an airplane. Every plane has a certain luggage compartment capacity. Until you receive the "**End**" command, you will receive each suitcase volume. The volume of every third suitcase should be increased by 10% due to the loss of space due to the way of loading. If the available space gets less than the volume of the suitcase loading must stop.
## Input
Initially, you will receive the capacity of the luggage compartment - **real** number in the range [100.0 … 6000.0]<br>
Then, until you receive the "**End**" command or until the luggage compartment is full, read one line at a time:
- Suitcase volume - a **real** number in the range [100.0 … 6000.0]
## Output
Print the following lines on the console:
- After receiving the "**End**" command print: **"Congratulations! All suitcases are loaded!"**
- If the volume of the suitcase is larger than the remaining space in the luggage compartment, print: **"No more space!"**
- Finally, print the statistics - how much luggage is loaded: **"Statistic: {number of luggage loaded} suitcases loaded."**
## Examples
Input|Output|Comments
-----|------|--------
550<br>100<br>252<br>72<br>End|Congratulations! All suitcases are loaded!<br>Statistic: 3 suitcases loaded.|The capacity is 550.<br>On the next line we get a volume of suitcase 100.<br>From the total volume we subtract the volume of the first suitcase and load it.<br>We already have a loaded suitcase.<br>Remaining space: 550 - 100 = 450.<br>On the next line, we get a volume of suitcase 252.<br>From the total volume we subtract the volume of the second suitcase and load it.<br>We have a second suitcase that has been loaded successfully.<br>Remaining space: 450 - 252 = 198.<br>On the next line, we get the volume of suitcase 72<br> as this is the third suitcase we need to increase its volume by 10% and it becomes 79.2.<br>From the total volume we subtract the volume of the third suitcase and load it.<br>We have a third successfully loaded suitcase.<br>Space left: 198 - 79.2 = 118.8<br>We receive the "End" command and print the corresponding output.
700.5<br>180<br>340.6<br>126<br>220|No more space!<br>Statistic: 3 suitcases loaded.|The capacity is 700.5<br>On the next line we get a volume of suitcase 180.<br>From the total volume we subtract the volume of the first suitcase and load it.<br>Remaining space: 700.5 - 180 = 520.5<br>We already have a loaded suitcase.<br>On the next line we get a suitcase volume of 340.6<br>From the total volume, we subtract the volume of the second suitcase and load it.<br>Remaining space: 520.5 - 340.6 = 179.9<br>We have a second suitcase that has been loaded successfully.<br>On the next line, we get the volume of suitcase 126 and because it is the third suitcase we need to increase its volume by 10% and it becomes 138.6<br>From the total volume, we subtract the volume of the third suitcase and load it.<br>Space left: 179.9 - 138.6 = 41.3<br>We have a third successfully loaded suitcase.<br>On the next line we get a volume of suitcase 220.<br>The volume of the suitcase is larger than the remaining space, so we finish loading suitcases.<br>We have 3 successfully loaded suitcases.
1200.2<br>260<br>380.5<br>125.6<br>305<br>End|Congratulations! All suitcases are loaded!<br>Statistic: 4 suitcases loaded.