A list of all the files included in the BattleShip game

### DeploymentContoller
	Controls the players actions during the deployment phase
	Includes handling user input, moving ships on the grid, changing the direction of ships, drawing the ships to the
screen, detecting which ship the moues is over, and ending the deployment phase, 
### DiscoverController
	Handles the battle phase
	Includes handling user input during discovery phase, attacking the location the mouse is over, and drawing the game during the attack phase
### EndingGameController
	Manages the interactions at the end of a game
	Draws the closing game screen and handles input during this phase including saving highscores
### GameController
	Controls the game, manages user input and displays the current game state
	Can return what phase the game is currently in, switch between phases, return the human and AI player objects, start a new game, redraws the grid any time there's a change, handles attacks by user and AI, reads user input, and allows the difficulty rating to be set for each game
### GameLogic
	Opens the graphics window, loads resources, iterates the game loop (runs the game)
### GameResources
	Stores all the games images, animations, fonts, and audio
### GameState
	An enumeration used to represent the state of gameplay 
	Includes: ViewingMainMenu, ViewingGameMenu, ViewingHighScores, AlteringSettings, Deploying, Discovering, EndingGame, and Quitting
### HighScoreController
	Collects and displays high score data
	Data is saved and read from an external file
### MenuController
	Handles user input for in-game menus and draws the menus
### UtilityFunctions
	Functions for interacting and drawing with the mouse
	Allows user to determine if the mouse is in a given rectangle, draw a field using the grid and only specified player ships (for the player seeing opponents 	grid) , draw the player's grid and ships, display a message on the screen, and draw the background for the current state of game, 
### AIHardPlayer
	A type of Player
	Knows the directions of ships when it's found 2 ship tiles and will try to destroy ship. If the ship isn't destroyed, it'll shoot the other way. If ship's still not destroyed, it know's it has hit multiple ships. Will try to destroy all tiles around tiles that have been hit
### AIMediumPlayer
	A type of Player
	Will try to destroy a ship when it has found a ship
### AIOption
	Enumeration of the three difficulty ratings: Easy, Medium, Hard
	Easy shoots at random, medium and hard listed above
### AIPlayer
	A type of Player
	Randomly deploys ships and has the functionality to generate coordinates and shoot tiles
### AttackResult
	Gives the result after an attack has been made
	Recives input from both players as to what tile has been attacked and if a ship is located there. Can return and display a text summary of the attack. 
### BattleShipsGame
	Main game controller
	Add the two players to the game, make sure all ships are deployed prior to the game starting, allows players to shoot and swap turns, and chceks if a player has been destroyed
### Direction
	An enumeration of the directions that a ship can be facing (LeftRight, UpDown)
### ISeaGrid
	Allows players to see and attack the opponents grid
	Can indicate that changes to the grid have occured, Provides access to tiles on the grid, marks indicated tiles as having been shot
### Player
	Stores it's own copy of the player and opponent's grids. Can check to see if all ships are deployed or destroyed, the number of shots fired and number missed.Also allows player to shoot 
### ResultOfAttack
	Enumeration of the possible results of an attack (Hit, Miss, Destroyed, ShotAlready, or GameOver)
### SeaGrid
	The grid that ships are deployed on. Through using ISeaGrid, the grid becomes read only so that the position of ships can be masked from the player
### SeaGridAdapter
	Allows for changes to the sea grid view to be made. Covers over hidden ships with a "Sea tile"
### Ship
	A ship. Includes the name, size, number of hits taken, and location. It can add tiles, add hits taken and return whether it's been deployed or destroyed
### ShipName
	Enumeration of available ship names (None, Tug, Submarine, Destroyer, Battleship, AircraftCarrier)
### Tile
	A tile on the grid. Knows its location and wether or not part of a ship is located there. Can return its location and whether or not it's been shot
### TileView
	An enumeration of the possible values that a given tile can take (Sea, Miss, Ship, Hit)
