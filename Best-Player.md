# Best Player

Peter wants you to write a program to find out who is the best player in the World Cup. The information you receive will be the player and how many goals he has scored. You are asked to print who is the player with the most goals and whether he scored a hat-trick. A hat-trick is when a player scores 3 or
more goals. If the player has scored 10 or more goals, the program must stop.
## Input
You will receive lines of input from the console until the "END" command is given:
- Player name - **text**
- Number of goals scored - a positive **integer** in the range [1 … 10000]
## Output
Print 2 lines on the console:
- On the first line:

**"{player name} is the best player!"**
- On the second line:
    - If the best player has scored a hat-trick:

  **"He has scored {goals} goals and made a hat-trick !!!"**
    - If the best player has not scored a hat-trick:

  **"He has scored {goals} goals."**
## Examples
Input|Output|Comments
-----|------|--------
Neymar<br>2<br>Ronaldo<br>1<br>Messi<br>3<br>END|Messi is the best player!<br>He has scored 3 goals and made a hat-trick !!!|First is Neymar with 2 goals and at the moment he is the best player, then Ronaldo with 1 goal, then Messi, who has scored 3 goals. Messi has scored the most goals, he also scored a hat-trick
Silva<br>5<br>Harry Kane<br>10|Harry Kane is the best player!<br>He has scored 10 goals and made a hat-trick !!!|
Rooney<br>1<br>Junior<br>2<br>Paolinio<br>2<br>END|Junior is the best player!<br>He has scored 2 goals.|
Petrov<br>2<br>Drogba<br>11|Drogba is the best player!<br>He has scored 11 goals and made a hat-trick !!!|
Zidane<br>1<br>Felipe<br>2<br>Johnson<br>4<br>END|Johnson is the best player!<br>He has scored 4 goals and made a hat-trick !!!