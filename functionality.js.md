Functionality is best understood reading from the bottom up here.

```javascript
function setPlayerMoney(passPlayerMoney) 
```
This is a tradition way all my game pass money from one game to the next using local storage. It also will apply monetary values to the UI when needed.

```javascript
function checkForBingo() 
```

This starts off with a for loop through each player. From there, each success square is compiled/added up. Every time a square "B" is called, for example, the "theB" variable is incremented one time. Same goes for all the other letters and numbers is each square called. these are acquired by iterating through each player "alert-success" squares individually and gathering the data sets "data-rowid" and "data-columnid." There are also 2 array that represent the diagonal wins, which are not increment. However they are arrays which get a win pushed to them. Once their length equals five, that's a diagonal win. All the variables mention ed that have been adding up are then listed into an array where the javascript search for a 5. If a 5 appears there is a winner. If player1 has no 5 they have lost   playerMoney = (playerMoney - bet);, otherwise player1 has won   playerMoney = (playerMoney + bet);. Either way, the setPlayerMoney() function will be called. 





```javascript
function startCalling()
```

First the "select next" button is disabled to avoid error during this process. Similar to before we provide a rule for each column to follow based on the number allows in each column (see below) in runGame() function. then, the javascript pick a number within the range of each column, it must be a number that has not been called therefore, the id is compared to each number in the "calledPublically" array. If it has not been called, it is added to the list and any player that has this square is awarded the green "alert-success" class, except for the  user. They must find their own squares while the variable, runAuto, is false.
At the bottom of this function the "upToFour" variable is incremented so the next iteration will know which column is assign which numbers and checkForBingo() is fired off.


```javascript
function verifysquare(squareInfo)
```
First this function needs to find out if somebody has already won. This is done by using the javascript spread operator and adding up all player results. If a 5 exists anywhere here. This game is already over and we convey this with a standard globalAlert(), which comes in from our game network."
nest the "squareInfo" variable, which was passed into this function is compared to each square already called. If this square was indeed called, the "alert-success" class is added. and the app checks for bingo. Otherwise, the "alert-danger" class is added for 3 seconds. this will cause the square to go red temporarily.

Finally, the startCalling() function is called.



```javascript
function runGame(target) 
```

runGame() builds out the boards with the numbers. First it resets any array or announcement from earlier games. Next, there is a loop that resets the winning user's background color back to the start color. Now, a for loop goes through each column, which is actually a HTML UL tag with line items. While iterating through these line items I am assign ing numbers based on the iteration index. Each column has a specific list from where the column can select a number. if the iteration number equal one, start, or the variable "a" is 16 and this selection ends at thirty, represented as "b." 31-45 for 2, 60-46 for iteration 3 and 61-75 for the last column AKA iteration 4.

The first iteration is reserved for th title letter, such as "B" for "BINGO." After that the line items are written. Based on the "target" variable, different HTML is written. For example, the function "verifysquare()" is only written in if the target is "player1." Once this HTML is built and applied to the UI, the function startCalling() is called.



```javascript
function startGame(playerBet)
```

Sets all counters to the start position. Removes all "alert-success" classes to clear the boards. Once all the UI has been reset the runGame() function is ran for each player.
