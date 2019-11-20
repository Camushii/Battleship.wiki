![This is an image of Battleship](https://ubistatic19-a.akamaihd.net/ubicomstatic/en-us/global/search-thumbnail/battleship-ubicom-search-thumbnail_mobile_259475.jpg)

# Need a list of all the files, and description of what each file is for. Decide where this is stored.
### Battleship.csproj
This is a Visual Studio .NET C# Project file extension. This file contains information about the files included in our Battleship project and assemblies used in it. This file will be automatically generated when we create
### Battleship.sln
This is a structure for organizing our Battleship project in Visual Studio. It contains the state information for projects in files and can add multiple projects inside one solution.
### src/DeploymentController.cs
Controls the players' actions during deployment phase.
### src/DiscoveryController.cs
Handles battle phase.
### src/EndingGameController.cs
Responsible for managing the interactions at the end of a game.
### src/GameController.cs
Responsible for controlling the game, managing user input, and displaying the current state of the game.
### src/GameLogic.cs
Main Program where every function is executed.
### src/GameResources.cs
Contains game resources such as images, musics and etc.
### src/GameState.cs
Represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
### src/HighScoreController.cs
Controls displaying and collecting high score data.
### src/MenuController.cs
Handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
### src/UtilityFunctions.cs
Includes a number of utility methods for drawing and interacting with the Mouse.
### src/Model/AIHardPlayer.cs
Create a Hard computer player.
### src/Model/AIMediumPlayer.cs 
Create a Medium computer player.
### src/Model/AIOption.cs
To set different AI levels.
### src/Model/AIPlayer.cs
Create a normal computer player.
### src/Model/AttackResult.cs
Gives the result after a shot has been made.
### src/Model/BattleShipsGame.cs
Controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
### src/Model/Direction.cs
Change direction of the ship.
### src/Model/ISeaGrid.cs
Defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
### src/Model/Player.cs
Has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attack.
### src/Model/ResultOfAttack.cs
Result of an attack.
### src/Model/SeaGrid.cs
A grid upon which the ships are deployed.
### src/Model/SeaGridAdapter.cs
Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
### src/Model/Ship.cs
Has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
### src/Model/ShipName.cs
Name of all the ships.
### src/Model/Tile.cs
Tile knows its location on the grid, if it is a ship and if it has been shot before.
### src/Model/TileView.cs
The values that are visable for a given tile.

# Need to find and list functional issues. What works the way it should and what does not? 
### AIEasyPlayer.cs
This file is missing from the project. Without this file, there will be no computer player that is set with easy difficulty.
### Resources folder
The entire resources folder is missing from GitHub.
### DeploymentController.cs
There is an issue where the UpDownButton cannot be selected or pressed.
### DiscoveryControllers.cs
There is an issue where the attack result message cannot be printed out on screen after the attack sequence.
### GameController.cs
The aisetting do not have AIEasyPlayer in it causing the game to not have easy ai computer player available.

# Are some files (code or resources) not being used or not needed?
### Using System.Data
This reference is not needed for the Project Battleship.

# Missing features/improvements
### Color Change
Most of the output messages color are changed from plain white to Blue. This is to improve the visual design of the game.
### Description for Score and Deployment Screen
Added a description in Score screen and Ship deployment screen to assist player on the additional function the game has to improve their gaming experience.
### Change Main Menu music
Changed music to a more excited one 
### Change the ending result font colour
Changed the colour of the "YOU WIN!" and "YOU LOSE!" result messages to blue. This is to make the game more consistent in terms of the visual design.
### Save new highscore
Able to save a new highscore set by players
### Exit game by pressing spacebar
Exit game when spacebar is pressed
### Add pause feature
Able to pause game by pressing "p" 

# Fixed Bugs
### GameResources.cs
Fixed bug where "winner" or "loser" message does not display after game.

# New features
### Time Constraint
Time Constraint feature where players have to destroy the ai's ships at the given amount of time or else the player will lose.
### Power up attacks
Power up attack feature where after each ships destroyed, the player will get a power up attack that can reveal up to three box to detect enemy ships.
### Extra hard AI
Extra hard ai player feature where the ai player is much harder than the original hard ai.
### Increase font size
Increase the font size of the in-game score board to improve the visibility of the score.
### Pause game feature
Pause feature where the player is able to pause the game by clicking one button and resume the game by clicking the button again.
### 'Space' to exit
Player can press spacebar to exit the game.
### Pause music feature
Pause feature where the player can pause the music in-game and resume it by pressing another key.
