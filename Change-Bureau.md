# ChangeBureau

Some time ago Peter bought bitcoin. He will now go on a trip to Europe and will need euros. Except for bitcoins he also has Chinese yuans. He wants to exchange his money in euros for the trip. 

Write a program that calculates how many euros he can buy considering the following exchange rates:
- 1 bitcoin = 1168 BGN 
- 1 CNY = 0.15 USD
- 1 USD = 1.76 BGN
- 1 EUR = 1.95 BGN

The exchange office has a commission of 0 to 5 percent of the final amount in euros.
# Input
3 numbers are read from the console:
- On the **first** line - the number of bitcoins. **Integer** in the interval [0… 20]
- On the **second** line - the number of Chinese yuan. **Real** number in the interval [0.00… 50 000.00]
- On the **third** line - the commission. **Real** number in the range [0.00 ... 5.00]
## Output
Print on the console 1 number - the result of the currency exchange. Format the result to the **second** digit after the decimal point.
## Example
Input|Output|Comments
-----|------|--------
1<br>5<br>5|569.67|1 bitcoin = 1168 BGN<br>5 CNY = 0.75 USD<br>0.75 USD = 1.32 BGN<br>1168 + 1.32 = 1169.32 BGN = 599.651282051282 EUR<br>Commission: 5% of 599.651282051282 = 29.9825641025641<br>Result: 599.651282051282 - 29.9825641025641 = 569.668717948718<br>euro ~ 569.67
20<br>5678<br>2.4|12442.24|
7<br>50200.12<br>3|10659.47|