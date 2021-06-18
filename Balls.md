# Balls

In a box, there is an indefinite number of balls of different colors, which give a different number of points. The task is to take out N balls that will be read from the console, given that the different color affects our points as follows:
- If the ball is "**red**" our points increase by 5.
- If the ball is "**orange**" our points increase by 10.
- If the ball is "**yellow**" our points increase by 15.
- If the ball is "**white**" our points increase by 20.
- If the ball is "**black**" our points are divided by 2, rounding to the smaller integer.
- If the ball is any **other** color, the points are not manipulated and the program keeps going.
## Input 
1. Read from the console an integer N, which is the number of balls in the range (0-1000).
2. Then read N number of colors.
## Output
Print on the console the following lines of output:<br>
"**Total points: {total points}**"<br>
"**Points from red balls {red balls points}**"<br>
"**Points from orange balls {orange balls points}**"<br>
"**Points from yellow balls {yellow balls points}**"<br>
"**Points from white balls {white balls points}**"<br>
"**Other colors picked: {count of other balls}**"<br>
"**Divides from black balls: {number of times the points have been divided by 2}**"
## Examples
Input|Output|Comments
-----|------|--------
3<br>white<br>black<br>pink|Total points: 10<br>Points from red balls: 0<br>Points from orange balls: 0<br>Points from yellow balls: 0<br>Points from white balls: 1<br>Other colors picked: 1<br>Divides from black balls: 1|Number 3 was read from the console, which is the number of balls, which we have to take out.<br>The first ball is "white", which means that to our points we add 20.<br>The second ball is "black", which means that we divide the points by 2, which looks like this:<br>20/2 = 10 - the new value of our points.<br>The third ball is "pink", which gives us no points.<br>There are no more balls to take out and we print out the result on the console.
5<br>red<br>red<br>ddd<br>ddd<br>ddd|Total points: 10<br>Points from red balls: 2<br>Points from orange balls: 0<br>Points from yellow balls: 0<br>Points from white balls: 0<br>Other colors picked: 3<br>Divides from black balls: 0