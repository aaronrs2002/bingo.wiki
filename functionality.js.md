Functionality is best understood reading from the bottom up here.

```javascript
function setPlayerMoney(passPlayerMoney) 
```



```javascript
function checkForBingo() 
```


```javascript
function startCalling()
```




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
