ECSE 223 Fall 2019, team 05  

Edwin Pan, Alex Masciotra, Thomas Phillipon, Matthias Arabian, David Deng, Daniel ?


# Requirements for Deliverable 1 Wiki:
"The domain model must show all the concepts their attributes, and their relationships in a **UML Class Diagram** documented in the wiki of your github repository using the Markdown language"

# Deliverable 1: Domain Model

![final_domainModel](https://user-images.githubusercontent.com/25388214/65839837-11755f80-e2df-11e9-81dd-354c7596bbf0.png)

2. Describe the model  
This is the model representing the principal elements of the Quoridor game. It is composed of eight classes, one of which is abstract. 
   * Structure of model
      * A good domain model is a powerful tool that sets limitations/structure to a project's code
      * We used a hierarchical structure to take advantage of that
      * Split into user and game


   * Actually going through the model
      * Start from the container class, go down from there
      * Describe why things are connected the way they are/ how that makes our model elegant and desirable
       *QuoridorSystem is the top of the composition hierarchy. It acts as a container of the different games played and the different user credential stored. 
	*The User class represent a single user with its username and password.
      * The Model is split between User and Game which both have a composition to main class QuoridorSystem
   * User is used to know who is playing the game and has an association with Pawn
      * User can have multiple pawns, meaning they can be a part of distinct games
      * This allows for the User to be able to be on the right side of the game when loading.
   * Pawn is only associated to 1 Tile and a Tile has a 0..1 association with Pawn
      * This ensures that there can only be a single Pawn per Tile and the 0 makes it so that we can also just have an empty Tile
      * would've like to have it also prevent overlapping of walls
   * Pawn has 2 directed associations to Wall
      * First one tells us how many walls are used
      * Second one tells us how many walls are available
      * The association with Pawn makes it Pawn specific and prevent over use of the walls
      * Wall doesn't have to know who it belongs so directed right? or next line??
   * Wall has a directed association to Pawn for ownership
   * Pawn and Wall are inheriting from GameItem
      * Which is used for Step to know which move does the player make either they placed a wall or jumped to a different tile
   * Wall has an association with Tile to know where the wall is
   * Step has a self association 0..1 next and prev
      * This allows us to keep track of the previous and the next move while being able to not have a prev or next to prevent infinite loops
   * Step has 2 directed associations with Tile?
   * Pawn, Tile, Wall and Step all have a composition with Game
      * These classes cannot exist without Game
   * Enumeration for the color of the Pawn used to distinct between the 2 players
   * Enumeration for the state of the Game to know if the game is completed
   * Enumeration for orientation of Wall
   * Enumeration for type of Step to know which step was made, wall or move

