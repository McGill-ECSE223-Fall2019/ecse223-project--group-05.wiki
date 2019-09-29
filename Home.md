ECSE 223 Fall 2019, team 05  

Edwin Pan, Alex Masciotra, Thomas Phillipon, Matthias Arabian, David Deng, Daniel Wu


# Requirements for Deliverable 1 Wiki:
"The domain model must show all the concepts their attributes, and their relationships in a **UML Class Diagram** documented in the wiki of your github repository using the Markdown language"

# Deliverable 1: Domain Model

![DomainModel201909291853](https://user-images.githubusercontent.com/44760016/65840725-74202880-e2ea-11e9-8902-960125806272.png)
2. Describe the model  
This is the model representing the principal elements of the Quoridor game. It is composed of eight classes, one of which is abstract. 
   * Structure of model
      * A good domain model is a powerful tool that sets limitations/structure to a project's code
      * We used a hierarchical structure to take advantage of that

   * QuoridorSystem is the top of the composition hierarchy. It acts as a container of the different games played and the different user credential stored. 
   * The User class represent a single user with its username and password.
      * User is used to know who is playing the game and has an association with Pawn
      * User can have multiple pawns, meaning they can be a part of distinct games
      * This allows for the User to be able to be on the right side of the game when loading a previous game.

   * Pawn is associated to 1 Tile and a Tile has a 0 or 1 association with Pawn
      * This ensures that there can only be a single Pawn per Tile and the 0 makes it so that we can also just have an empty Tile

   * Pawn has 2 directed associations to Wall
      * First one tells us how many walls are used
      * Second one tells us how many walls are available
      * These associations are meant to use the same 10 walls from the start of the application to the end. The use of these two associations replaces the need for a boolean or enumeration in the wall to indicate whether or not the wall is in use on the board, as walls that have been placed onto the board are moved from the wallsKept set to the wallsUsed set of the same player (in this case Pawn). This also means that the sets of these two associations form a constant set space, and that they are also exclusive of each other.

   * Pawn and Wall are inheriting from GameItem
      * GameItem is an abstract class used for Step to know which move does the player make: they placed a wall or jumped to a different tile

   * Wall has an association with Tile to know where the wall is
      * The tile recorded would be the leftmost or topmost tile that the wall is connected to, with the orientation noted through the Orientation enumeration in this Wall class. 
      * _Sidenote: The direct use of a Tile association as the means to locate the wall was not the original plan, but has been chosen due to limitations of Umple. The original plan was to create self associations of the Tile class that would link 2-4 adjacent Tile instances together, and to use these self associations to produce association classes which would then be able to link to at most one wall at a time. The idea was that each wall would only be able to link to two of these association classes that were adjacent to each other, and to be able to record the location of walls not through Tile, but through the association classes between tiles, just as walls were literally meant to fit between walls in the game._

   * Step has a self association
      * This allows us to keep track of the previous and the next move while being able to not have a prev or next to prevent infinite loops

   * Step has 2 directed associations with Tile to allow difference in functionality
      * First, for moving the pawn, we need to know the current position and the destination
      * Second, for the placement of walls, the orientation will tell us which 2 tiles the wall interacts with

   * Pawn, Tile, Wall and Step all have a composition with Game
      * These classes cannot exist(have no use)? without Game

   * Composition associations are used between all parts of the system to ensure that the deletion of requisite components causes the destruction of following components. In particular, User instancess are existentially independent from the other parts of the system except for the QuoridorSystem, where the context of a QuoridorSystem is necessary for having a database of users for this system; Game instances are dependent on having the QuoridorSystem to host them and therefore are destroyed when their QuoridorSystem is; and instances of Tile, Pawn, Wall, and Step are all in-game entities whose existences only make sense with the contextual environment of a unique game and must therefore be handled as a single, insperable set of data that is instantiated together and destroyed together.

   * Enumeration for the color of the Pawn used to distinguish between the 2 players

   * Enumeration for the state of the Game to know if the game is completed

   * Enumeration for orientation of Wall

   * Enumeration for type of Step to know which step was made, wall or move

