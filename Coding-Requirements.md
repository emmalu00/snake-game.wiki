## The GameNode Class
This class is a simple object that serves as a node in the graph that represents the game board. It does not contain any functionality beyond its properties and constructor.

## The GameBoard Class
This class contains the majority of the game’s logic. It keeps information about the game boardand is responsible for making the snake grow or move into a new place on the board. The game board is setup as an array of `GameNodes` forming an undirected graph. This is what is used to know the location of game objects like the snake and the food. In addition to this, nodes that contain the snake will also have additional graph information to track the direction of the snake. This is an added efficiency to make constructing the snake faster than scanning the entire grid every time for each snake section. _The UI does not really interact with the `GameBoard` class directly. The Game class, discussed next, will be the middle ground communication._

## The Game Class
This class is the communication between the UI and the game logic. It will maintain the
status of the game and manage moving the snake based off the key presses given by the UI. This class implements the `INotifyPropertyChanged` interface. 

## The UserInterface Class
The user interface class is responsible for handling the event where a key is down as well as dynamically drawing the snake and other game data on the screen.


