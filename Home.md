#Battleships

##Team Details

Members: 
* Hugh Rutland - 9989951
* Maddy Cochrane - 9993908
* Jason Tash - 2071436
* Sana Shoghi - 7663900
* Mazen Gazaz - 4938887

##Overview of the Gameplay

Seek out your enemy's battleships and sink their fleet in the console game based on the classic board game.  

Created in a style reminiscent of the childhood favourite, filled with chunky plastic boards and bright colours.
Includes sounds like explosions and splashes to add a more real life feel to the game.

##Game flow 

This diagram shows a basic outline of how the player will navigate the game.

[[images/flowDiagram.png]]

##User Interface Details

The start screen will display the name of the game (Battleships) in a similar style to the logo for the original game (but obviously not infringing on copyright).   
  
This will lead (without any user interaction) into the main menu which has a number of options available for the user to select with their mouse. These options are game rules, about/credits, options, new game and quit.   
  
Clicking on game rules will send the player to a screen explaining the rules of the game. These rules will be a number of screens that the user can navigate through by clicking a “next” button in the bottom right corner and a “back” button in the bottom left corner. The top left corner will have a button that will take the user back to the main menu at any time. When the player has read all of the rules, they will be taken back to the main menu.   
  
The about/credits screen contains a rolling screen with the details of the game and a list of all the people involved in development and their roles. This can be exited at any time with a click of a mouse which will take the user back to the main menu.   
  
The options menu allows the player to change the settings of the game. This includes things like sounds, music etc. Navigation is through the mouse and the user can return to the menu once they are happy with their settings.  
  
New game will take the player to a menu where they can select their difficulty. This screen contains three options: “easy”, “medium” and “hard” The player selects one with their mouse. After this they are taken directly to the play screen.   
  
The play screen has a number of things on it. The player can see their own board, which takes up the bulk of the screen. There is a timer and a score in the top right corner. The player interacts with the board using clicks and arrow keys. The top left corner has a button which takes the user to the in-game menu.   
  
The in-game menu can be navigated using the mouse. It has an option to forfeit the game which will return the user to the main menu. The player can also return to the game when they are ready.   
  
When the game is over the player is taken to the win/loss screen which they can acknowledge with any key. This will take them to the high scores where the user can input their name (if relevant) or return to the menu by pressing a button at the bottom of the screen.   
  
The final option on the main menu is the quit option which will close the program.

##Gameplay mechanics

####Setup:
1. Each player has two grids on their screen, one is your primary grid, the other is your secondary grid
2. Before starting, choose where you want to place your boats on your primary grid, no boats are allowed to overlap
3. Some boats are different sizes, each player with have the same number of each type/size of boat

####Rules:
1. Players alternate turns, choosing a tile they want to ‘shoot’ at each turn
2. If the tile selected contains a boat or part of a boat it is a ‘hit’, if it doesn’t contain any boats, it is a ‘miss’
3. If you get a hit, place a red mark on the tile you selected on your secondary grid
4. If you get a miss, place a white mark on the tile you selected on your secondary grid
5. The winner is the player who destroys all the opponents boats before the other does the same

##Assets

####Images: 
* A graphic is needed for each type of boat (aircraft carrier - 5 spaces, battleship - 4 spaces, submarine - 3 spaces, patrol boat - 2 spaces)
* Background tiles (water)
* Hit animation (explosion played over the top of tile location)
* Miss animation (splash of water played over tile location)
* Win banner
* Lose banner
* Menu buttons and slider graphics
* Background screens for all menu and information pages

####Sounds
* Hit sound
* Miss sound
* Boat sinking sound
* Win sound
* Lose sound
* Firing sound (for when player selects and confirms a tile to shoot at)
* Button click sound

