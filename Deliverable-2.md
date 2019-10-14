# Requirements for Deliverable 2 
1. UI Mock-Ups
2. Specification of Controller Interface and Default Implementation
3. Mapping of Gherkin Scenarios
# Individual Tasks
A total of 12 features were included in this deliverable. We had to assign 2 features to each team member in order to separate the work equally. We decided to assign the features using a random number generator. Here is a detailed list of the assigned features for each team member.

| Name               | Assigned Features                      |
| -------------------|:--------------------------------------:|
| Alex Masciotra     | Drop Wall, Provide or Select User Name |
| Edwin Pan          | Switch Player, Save Position           |
| Matthias Arabian   | Load Position, Rotate Wall             |
| Daniel Wu          | start a New Game, Validate Position    |
| Zhiyun (David) Deng        | Move wall, Set Total Thinking Time     |
| Thomas Philippon   | Initialize board, Grab Wall            |

# UI Mock-up
We used paint.net to design the UI mock-up. Keep in mind that it is a preliminary design, therefore, some changes are likely to be made as we will be implementing the UI. We will walk you through all 12 features in the next sections. 
## 1. Home page 
![HomePage](https://user-images.githubusercontent.com/25388214/66538371-0c3fbe00-eaf2-11e9-9494-a5d73f9d1c7b.PNG)
The home page of the Quoridor game offers a fairly simple design. It gives a user the option of either starting a new game or loading a saved game. The button *Start a new game* corresponds to the feature **Start a new game** and the button *load game* brings the user to the **LoadGamePage** GUI page. 
## 2.1 Create a New Game
![NewGamePage](https://user-images.githubusercontent.com/25388214/66538379-1d88ca80-eaf2-11e9-9831-3d79c6258a04.PNG)
This page is displayed if a user selects the option *New game* on the home page. Each player can either select from a list of existing usernames (drop down list) or create a new username. It corresponds to the feature **Provide or select username**. The thinking time can be set in the *Thinking time* field. We know that both players are supposed to have the same thinking time. However, we might want to implement an extra feature that would allow players to have different thinking times. The reasoning behind this extra feature is to increase the difficulty for a more experienced player without affecting the other opponent. In the case where we cannot implement the latter bonus, we would have a single field for *set thinking time*. This feature is **Set total thinking time**. When players have completed all required fields and they are ready to play, they press on the *Start Game* button. Pressing this button corresponds to the **Initialize board** feature. 
## 2.2 Load Game Page
![LoadGamePage](https://user-images.githubusercontent.com/25388214/66538408-3beec600-eaf2-11e9-9482-8e4169af5a62.PNG)
This page shows up when a user press on the *Load game* button of the home page. A list of saved games is displayed. A user can choose to either replay or continue games by selecting a file name and clicking on the corresponding button. It corresponds to the **Load position** feature. The feature **Replay game** will be addressed later during phase 2 of the project.
## 3. Game Session Page
![GameSessionPage](https://user-images.githubusercontent.com/25388214/66719669-f7e51500-edc0-11e9-93b5-eecc29c798fb.PNG)
This is the main page of the Quoridor game. It is displayed upon clicking on the *Start Game* button on the *Create a new game* page. The player to move (Black player in this case) can right-click on one of his walls to grab it. It corresponds to the **Grab wall** feature. The player can move the wall over the board by moving the mouse while maintaining the right click. It corresponds to the **Move wall** feature. While moving the wall over the board, the user can press the "r" key to rotate it. This corresponds to the **Rotate wall** feature. While moving the wall over the board, the user will be given visual cues that specify whether the current wall position is valid or not. These cues correspond to the **Validate position** feature. If the position is valid, the user can release the right-click to drop the wall on the board. It corresponds to the **Drop wall** feature. The player's turn does not end once the wall has been dropped, however. They are able to pick up the wall and move it elsewhere until they press the **END TURN** button. At that point, the player's clock will stop and the next player's clock will run. The game session page will also be updated to show that it is the other player's turn. It corresponds to the feature **Switch player**. Finally, the *save game* button on the top right hand corner allows a user to save the state of the game so that he can continue later at the same exact stage. It corresponds to the **Save position** feature.
## 4. Example of Valid Move
![WallMove](https://user-images.githubusercontent.com/25388214/66719671-fd425f80-edc0-11e9-9d90-72d05d5753eb.PNG)
In this example, it is black player's turn and he wants to place a wall on the board. He is moving the wall over the board and wants to drop it at the position shown above. Since the position is valid, the message *Valid Move!!* is displayed on the left side of the screen. The black player can then release the right-click to drop the wall and complete its move. 
## 5. Example of Invalid Move
![InvalidWallMove](https://user-images.githubusercontent.com/25388214/66719674-ff0c2300-edc0-11e9-9202-2956ddf1332b.PNG)
In this example, it is black player's turn and he wants to place a wall on the board. However, the white player dropped a wall on the board during the previous turn. Therefore, when the black player hovers his wall over the previously placed white wall, the message *Invalid Move* is displayed on the screen. It means the black player cannot drop his wall at that location, he needs to move it elsewhere in order to complete his move. 
## 6. Extras
This section of the report highlights the extra features that we would like to implement for the Quoridor game. 
### 6.1 Rules
![RulesPage](https://user-images.githubusercontent.com/25388214/66538445-52951d00-eaf2-11e9-9889-67b51ebac1b6.PNG)
This feature would allow a user that might not know how to play the game to have access to the game rules. The game rules would be displayed when clicking on the *rules* button of the top bar menu. 
### 6.2 Opponent Type 
![GameType](https://user-images.githubusercontent.com/25388214/66538950-6d689100-eaf4-11e9-9976-ebe8a038fab2.PNG)
This feature would allow a user to choose to **play against a Computer**, **join a LAN game**, or **host a LAN game**. If implemented, this menu could potentially replace the *create game menu* shown in 2.1, though it requires quite a bit of additional work than what is described in the requirements. The implementation of this select-your-type-of-game menu would require that (1) LAN gameplay is possible and that pvp (player versus player) gameplay would be compelted exclusively through LAN; and (2) it assumes that we have implemented an AI that the player can play against in an offline playe-versus-ai. These two assumptions are necessary to the use of this particular configuration of menu as the menu provides the three optiosn to play against the computer, meaning an algorithm must exist; to host a LAN game to play against another play, meaning networking must be implemented; and to find a LAN game to play in, meaning networking must be implemented.
### 6.3 Select Host Session
![VsHost](https://user-images.githubusercontent.com/25388214/66538959-70fc1800-eaf4-11e9-933d-bfdd8fc6af6c.PNG)
This page depicts what the player would see if they chose to **join a LAN game**. Here, they can see all of the hosted games on the network that are searching for players. Players can join LAN games by selecting the name of the host they'd like to play against and clicking on the **JOIN SESSION** button.