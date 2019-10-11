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
| Zhiyun Deng        | Move wall, Set Total Thinking Time     |
| Thomas Philippon   | Initialize board, Grab Wall            |

# UI Mock-up
We used paint.net to design the UI mock-up. Keep in mind that it is a preliminary design, therefore, some changes are likely to be made as we will be implementing the UI. We will walk you through all 12 features in the next sections. 
## 1. Home page 
![HomePage](https://user-images.githubusercontent.com/25388214/66538371-0c3fbe00-eaf2-11e9-9494-a5d73f9d1c7b.PNG)
The home page of the Quoridor game offers a fairly simple design. It gives a user the option of either starting a new game or loading a saved game. The button *Start a new game* corresponds to the feature **Start a new game** and the button *load game* corresponds to the feature **Load position**. 
## 2.1 Create a New Game
![NewGamePage](https://user-images.githubusercontent.com/25388214/66538379-1d88ca80-eaf2-11e9-9831-3d79c6258a04.PNG)
This page is displayed if a user select the option *New game* on the home page (section 1). Player 1 and 2 represents the white and black players. Each player can either select from a list of existing username (drop down list) or create a new username. It corresponds to the feature **Provide or select username**. The players can set the thinking time in the thinking time boxes. We know that both players are supposed to have the same thinking time. However, we might want to implement an extra feature that would allow players to have different thinking time, which is the reason why there are two thinking time fields. This feature would allow players having different skill levels to play against each other. This feature corresponds to the **Set total thinking time** feature. When players have completed all fields and they are ready to play, they press on the *Start Game* button. Pressing this button corresponds to the **Initialize board** feature. 
## 2.2 Load Game Page
![LoadGamePage](https://user-images.githubusercontent.com/25388214/66538408-3beec600-eaf2-11e9-9482-8e4169af5a62.PNG)
This page shows up when a user press on the *Load game* button of the *home* page. As shown, a list of saved game is displayed and can be either replayed or continued. It corresponds to the **Load position** feature. 
## 3. Game Session Page
![GameSessionPage](https://user-images.githubusercontent.com/25388214/66538394-2c6f7d00-eaf2-11e9-925d-affe26842535.PNG)
This is the main page of the Quoridor game. It is displayed upon clicking on the *Start Game* button on the *Create a new game* page. The player to move (white player in this case) can hover the mouse over his wall stack and clicks on a wall to grab it. It corresponds to the **Grab wall** feature. The player can also move the wall over the board, which corresponds to the **Move wall** feature. The key __ can be pressed on the keyboard to rotate the wall, which corresponds the the **Rotate wall** feature. The user releases the mouse button to drop the wall on the board. It corresponds to the **Drop wall** feature. The button *save game* on the top right hand corner allows a user to save the state of the game so that he can continue later at the sate exact stage. It corresponds to the **Save position** feature.
- TODO Describe the validate position and switch player features
## 4. Extras
### Rules
![RulesPage](https://user-images.githubusercontent.com/25388214/66538445-52951d00-eaf2-11e9-9889-67b51ebac1b6.PNG)
### Opponent Type 
![GameType](https://user-images.githubusercontent.com/25388214/66538950-6d689100-eaf4-11e9-9976-ebe8a038fab2.PNG)
### Select Host Session
![VsHost](https://user-images.githubusercontent.com/25388214/66538959-70fc1800-eaf4-11e9-933d-bfdd8fc6af6c.PNG)