# Welcome to the GumBallBattle wiki !

GummBallBattle is a cooperation project in game developement. The game is a compilation of minigames with 2 to 8 players. You can download and install minigames made by other people or make your own minigames. The project are made to make the devellopement of minigames easy and simple.

## Summary : 

* Install a new minigame
* Create your own minigame
* Main Archetecture of the program

## Install a new minigame
For install a minigame you have to integrat in the game code the new minigame you want to add. 

### Download
Download( _there is no site of publication for now, it will come soon_ ) your minigame folder `NewMiniGame`. The folder will containt 2 javascript class one for the player of the game `NewMiniGamePlayer.js` and one for the game imself `NewGame.js`. Now add this folder in the `minigame` folder.

### Integrate the minigame
In `Menu` folder open the file `GameList.js`. To integrate your game in the code you have to make a new case in the switch. Copy past one case add replace the java script class with your new class and change the number of the case to make a new one.
```javascript
case <number of the game>: // Here put the number of your game, put the last game number+1
            var playerGame
            playerGame=[]
            for (var i = 0; i < players.length; i++) { // Need to copy the data of every player
              playerGame.push(new NewMiniGamePlayer(i,players[i])) // Change the new player class here
            }
            return new NewMiniGame(playerGame) // Change the new Game class here
          break;

```
After that you have to change the number of game
```javascript
chooseNextGame(players){
    var numberOfGame = 2 //here
    switch (int(random(0,numberOfGame))) { ...
```
> If you don't do this step the programm will run but your game will be never choose because it will be no reachable.
### Add the reference
Now you just have to make the reference to your newMiniGame in `index.html` so he can load the NewMiniGame javascript file. Open `index.html` and in the `<body>` add the reference of the javascript files.
```html
  <script src="minigames/NewMiniGame/NewMiniGamePlayer.js"></script>
  <script src="minigames/NewMiniGame/NewMiniGame.js"></script>
```

And that's it ! Your new MiniGame it's now add and available on your GummballBattle !
## Issue
If you add any issu feel free to ask me on github  
 


