<img width=400 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/UIDocumentation/logo_black.png?raw=true">

# ECSE 223 Fall 2019 Team 5  🎲 
<p style="center">
  <img src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/UIDocumentation/Picture2.png?raw=true">
</p>

## Team Members

- Edwin Pan 
- Alex Masciotra
- Thomas Philippon
- Matthias Arabian
- David Deng 
- Daniel Wu

## Features

- Starting and loading games accessible by either clicking on the buttons in the top bar or by clicking on the buttons on the home page. These functions are disable when playing a game to prevent any accidental quitting of a game. The users must first resign to make sure the users want to go back to the main menu.
- Currently the only available game mode is the 1 versus 1 on the same computer.
- User can choose from a given list when starting a new game or add new non-existing usernames.
- User can set thinking time separately for each players.
- A user can move the player (pawn) when it is their turn. This means their wall box is highlighted, their time is ticking down and their pawn is highlighted.
- The possible moves available for the player are displayed by a different colored square.
- A player can step move (1 tile) or jump move (2 tiles).
- Walls can be placed by either clicking on the wall box or by pressing "Q" on the keyboard. The wall can also be deselected by doing the same actions.
- A selected wall can be moved to anywhere on the board using "W" to move up, "A" to move left, "S" to move down and "D" to move right.
- A selected wall can be rotated by pressing "R" on the keyboard.
- A valid wall placement is shown by highlighting the selected wall in green.
- An invalid wall placement is shown by highlighting the selected wall in red.
- A wall placement is invalid when there is an overlap and when the placement would block either of the players from reaching the end.
- The selected wall can be placed by either clicking the drop wall button or by pressing "Enter" on the keyboard.
- At any time during a game a user may save the game by using the save game button in the top bar with either the default naming scheme or .
- At any time a rules/control page is available by hovering the option in the top bar.
- A game is won when either of the players reaches their destination and there will be a display showing who won. From this page, the user can either go back to the main menu or enter replay mode.
- Replay mode allows the user to step through every single move done throughout the game. The available options are jump to start, step back, step forward, jump to final, go to main menu or continue game.
- A previous game can be loaded through the load game option which enters the replay mode.
- When loading a previous game that has a final result, we disabled the continue game button.
- When loading a previous game that does not have a final result, the user may continue game from any state of that game.
- Extra time spent trying to make the GUI look visually appealing and consistent.
- Aesthetic choice of removing the original windows bar and creating our own.
- The user can go back to the home page when clicking on the top left logo when not in a game session.
- Changed the cursor to a hand instead of a pointer when hovering an interactable object on the GUI.
- Added the functionality of entering fullscreen mode to have a better look at the GUI by clicking on the square icon on the top right.
- Added the functionality of exiting the application by clicking the "X" icon on the top right.
- Added .gif files used in our application for whenever games are finished. The gif art wasn't made by members of the team, however; so they won't be featured here in the wiki. The result page randomly chooses from a selection.