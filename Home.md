ECSE 223 Fall 2019, team 05
Edwin Pan, Alex Masciotra, Thomas Phillipon, Matthias Arabian, David Deng, Daniel ?
Welcome to the ecse223-project--group-05 wiki!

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
   * The Model is split between User and Game.
   * The User 
   * Tile ensures uniqueness between tile and a pawn, so that there is no overlapping of the pawns, would've like to have it also prevent overlapping of walls
   * 

