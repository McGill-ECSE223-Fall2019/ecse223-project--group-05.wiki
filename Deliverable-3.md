## Requirements for Deliverable 3

1. Implementation of the Quoridor features 
2. Mapping of the Gherkins scenarios
3. Statement of work distribution

## Individual Tasks

Some changes were made to the assignment of features. Here is the new list:

| Name               | Assigned Features                      |
| -------------------|:--------------------------------------:|
| Alex Masciotra     | Drop Wall, Provide or Select User Name |
| Edwin Pan          | Load Position, Save Position           |
| Matthias Arabian   | Switch Player, Rotate Wall             |
| Daniel Wu          | start a New Game, Validate Position    |
| Zhiyun (David) Deng        | Move wall, Set Total Thinking Time     |
| Thomas Philippon   | Initialize board, Grab Wall            |

## User Interface Overview

We made use of JavaFx to make our GUI on Java version 11.
Java 11 must be installed in order to run the application.
To Run the application, the command GRADLE RUN will start the app

### 1. Home page

*Home page picture*

This page is shown when the application is started. From here it is possible to click the "New Game" button to go to the "New Game" page or to click the "Load Game" button to go to the "Load Game" page.
Clicking the "New Game" button initializes a game and is the first part of the feature **Start a new game**.

### 2.1 New Game page

*New game picture*

This page allows the 2 players to select an existing user name or provide a new one which is the feature **Provide or select username**. This page also allows to set a thinking time to the players which is the feature **Set total thinking time**. Pressing the "START GAME" button will create the board which is the feature **Initialize board** and start the clock which is the second part of **Start a new game** and continuing on to the "Game Session page".

### 2.2 Load Game Page

*Load game picture*

This page follows when "Load Game" is selected from the "Home" page. From here, the user can select a previously played game and load it. This corresponds to the feature **Load position**.

### 3. Game Session page

*Game session page*

This page is where the actual game is played. For now the player can't move, but can grab, move, rotate and place walls which correspond to features **Grab wall**, **Move wall**, **Rotate wall** and **Drop wall**. The turn ends when the player clicks on "END TURN" thus stopping their clock and start the next players clock which is the feature **Switch player**. Finally, the "Save Game" button allows saving of the game which is the feature **Save position**.

### 4.1 Valid Wall move

*Valid move example*

This shows what happens when a valid move happens.

### 4.2 Invalid Wall move

*Invalid move example*

This shows what happens when an invalid move happens. These correspond to the feature **Validate position**.

### 6.1 Rules

*Rule page*

This shows the rules for the Quoridor game.

### 6.2 Opponent Type

*Opponent selection page*


### 1. Home page

*Home page picture*

This page is shown when the application is started. From here it is possible to click the "New Game" button to go to the "New Game" page or to click the "Load Game" button to go to the "Load Game" page.
Clicking the "New Game" button initializes a game and is the first part of the feature **Start a new game**.

### 2.1 New Game page

*New game picture*

This page allows the 2 players to select an existing user name or provide a new one which is the feature **Provide or select username**. This page also allows to set a thinking time to the players which is the feature **Set total thinking time**. Pressing the "START GAME" button will create the board which is the feature **Initialize board** and start the clock which is the second part of **Start a new game**.