# Tournament Of Christmas

Write a program that tracks your team's performance at a Christmas charity tournament. Every day you receive names of games until the "Finish" command. By winning a game you win 20 BGN for a charity. You need to calculate how much money you have earned at the end of the day. If you have more games won than lost - you are the winner of the day and increase the money won that day by 10%. At the end of the tournament, if you have won most of the days, you win the tournament and you get an additional 20%.<br>
You will never have an equal number of won and lost games.
## Input
On the **first** line of input you will receive **the number of days** of the tournament from the console - an **integer** in the range [1 … 20]<br>
Until you receive the "**Finish**" command, read from the console:
- Sport - **text**
- Result - **text** with options: "**win**" or "**lose**"
## Output
- If you have won the tournament, print: "**You won the tournament! Total raised money: {raised money}**"
- If you have lost the tournament, print: "**You lost the tournament! Total raised money: {raised money}**"

The money should be formatted to the **second** decimal place.
## Examples
Input|Output|Comments
-----|------|--------
2<br>volleyball<br>win<br>football<br>lose<br>basketball<br>win<br>Finish<br>golf<br>win<br>tennis<br>win<br>badminton<br>win<br>Finish|You won the tournament! Total raised money: 132.00|The tournament is 2 days.<br>The first day:<br>We play volleyball and win -> BGN 20.<br>We play football and lose -> BGN 0.<br>We play basketball and win -> BGN 20.<br>We get the Finish command and the games for the day are over. Earned money 20 + 0 + 20 = BGN 40. We have won more games than lost, so we increase the money from the day by 10% -> BGN 44.<br>Second day:<br>We play golf and win -> BGN 20.<br>We play tennis and win -> BGN 20.<br>We play badminton and win -> BGN 20.<br>We get the Finish command and the games for the day are over. Earned money 20 + 20 + 20 = BGN 60. We only have won games so we increase the money of the day by 10% -> BGN 66.<br>The money earned from the two days: 44 + 66 = BGN 110.<br>Since we have more wins than losses, we win the tournament and we increase the money by 20% -> BGN 132.
3<br>darts<br>lose<br>handball<br>lose<br>judo<br>win<br>Finish<br>snooker<br>lose<br>swimming<br>lose<br>squash<br>lose<br>table tennis<br>win<br>Finish<br>volleyball<br>win<br>basketball<br>win<br>Finish|You lost the tournament! Total raised money: 84.00