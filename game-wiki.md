**Movement**
movement will be simple just using the arrow keys
**Game overview**
rocks will fall from the top of the screen that the player will doge using the arrow keys the score goes up the more rocks miss you and the more you doge the higher your score goes but if the player gets hit by one the games ends and the player is given there score
**Win condition**
There is no win condition other than getting the highest score the player can.
**Lose condition**
when the player hits a rock the game ends
**Control**
the player uses the arrow keys to move around to dodge the rocks
**Difficulty**
The game will have 3 difficulties, easy, medium and hard. The harder the difficulty the more bombs will fall and the game will move faster.
**Player variables**
Player Variables
var pXpos var pYpos const PSIZE var pXspeed var pYspeed var sans = new Image(); sans.src = 'img/sans.png'
**Background variables**
var backgroundheight var backgroundwidth var background = new Image(); var gameEnd = new Image(); background.src = 'img/Background.jpg'; gameEnd.src = 'img/gameEnd.jpg';
**Movement variables**
var leftKeyPressed = false; var RightKeyPressed = false; var UpKeyPressed = false; var DownkeyPressed