# Welcome to the GumBallBattle wiki !

GummBallBattle is a cooperation project in game developement. The game is a compilation of minigames with 2 to 8 players. You can download and install minigames made by other people or make your own minigames. The project are made to make the developement of minigames easy and simple.

## Summary : 

* [Install minigame](https://github.com/JejeB/GummBallBattle/wiki#install-a-new-minigame)
* [Create your own minigame](https://github.com/JejeB/GummBallBattle/wiki#create-your-own-minigame)

## Install a new minigame
For install a minigame you have to integrate in the game code the new minigame you want to add. 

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
After that you have to change the number of game by increase it by one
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

## Create your own minigame
This section explain the different class and variable that ho need to create a game and add it to GummBallBattle.
A full game tutorial will come later

### Starting

A minigame is compose by two class : one class player extend from `Players.js` and one game class extend from `Game.js`. You can use the template `Model` you containt `ModelPlayer.js` and `ModelGame.js`.

### Test your minigame
To test your minigame you have two possibility. First launch your game in the GummBallBattle main program and change the switch to have only your minigame availbe or use the GummBallBattleDev version. The two solutions will be cover.

**Testing with GummBallBattle** 

To launch only your game ( _Model is this case_ ) you can change the switch function in `GameList.js`, so the switch will choose everytime your game. To do that change the switch and the case of your game parameter to match everytime.
```javascript
switch (1) {
         case 1:
            var playerGame
            playerGame=[]
            for (var i = 0; i < players.length; i++) { // Need to copy the data of every player
              playerGame.push(new ModelPlayer(i,players[i]))
            }
            return new ModelGame(playerGame)
          break;
```
Now launch `index.html` and GummBallBattle will run but with only one minigame, the ModelGame is a template who do nothing just print in console when a player press a key.
This method work but you will have to configure all key for the players every test and it could be long. That why is easyer to test with the GummBallBattle dev version.

**Testing with GummballBattle dev version**

Download the GummballBattle dev version [here](https://github.com/JejeB/GummBallBattleDevVersion). This version setup already two player and run the game immediately. 
If you want to add new player add this code in `sketch.js` in function `initPlayers`. 
```javascript
var player3 = new Player ();
    player3.setLeftKey('c')
    player3.setRightKey('v')
    player3.setColor(color(0,250,0))
    players.push(new ModelPlayer(2,player3)) // Add player3 in the players array
```
 > Here we keep the name Model for the game, keep it also when your develope your game but rename it after when you add it in GummBallBattle

### The Player class
There are different function and variable that you can use to your game. Let's have a look on `ModelPlayer.js`
```javascript
class ModelPlayer extends Player{
  constructor(numPlayer,player) {
    super(numPlayer)
    //Set active Touch for each player
    this.numPlayer=numPlayer;
    this.leftKey=player.getLeftKey()
    this.rightKey=player.getRightKey() // You don't need to touch this
    this.colorm=player.getColor();
    this.score=player.getScore()
    //Setup your own variable here


  }
  //Function call when the player press is right key
  rightPressed(){
    print("J"+this.numPlayer +"pressed right")
  }
  //Function call when the player press is left key
  leftPressed(){
    print("J"+this.numPlayer +"pressed left")
  }
}
```
**Variable who can be use in game**
* **numPlayer** : the number of the player the first players is player 0.
* **colorm** : the color of the player, the type color is the P5 color type [more info here](https://p5js.org/reference/#/p5/color).
* **leftKey** : containt the char of the left key
* **rightKey** : containt the char of the left key

### The Game class

The game class is where you will code your game. Let's have a look on `ModelGame.js`
```javascript
class ModelGame extends Game{
  constructor(players){
    super(players) // The game need th players list to be created to setup the key handler

  }
// This function is call in the infinite loop, is where all the display will be done
  show(){
    background(200,0,200)
    fill(0,0,0)
    text("THIS IS A MODEL FOR GAME AND ITS DOING NOTHING ",400,400)
  }
}

```

**Variables**

* **players** : Its the array who containt every players
* **typeOfGame** : String that can have only two value `"Classement"` or `"Winners"`. There are two type of game : Classement game are game similar to a racing with a first place a second place ect... Winners game have no classement there are only player who have succed the game or fail it.
* **tabWinner** : Array of int who containt the description of the winner. For a classement game is containt the place of the player corresponding to there place if players3 is first `tabWinner[2]=1`. If it is a Winners game the tab containt 1 for a winner an 0 for a looser if players3 succed `tabWinner[2]=0`.
* **isFinish** : Boolean that tell to the main programm if the game is finish. Be careful of fill tabwinner before set is finish to `true`
 


## Issue
If you add any issu feel free to ask me on github  
 


