<p align="center"><img src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/UIDocumentation/Picture1.png?raw=true"></p>  

## Requirements 
1. Implementation of the remaining features 
2. Mapping of Gherkin scenarios 
3. Documentation of bonus features 
4. Statement of work distribution 


## Development and Runtime Environment

### Development Environment 
We made use of JavaFx to design the GUI. The Java SE Development Kit 11 has to be used in order to run the app, **you will not be able to run the app using Java 1.8**. Java 11 can be downloaded [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html).

### Runtime Environment 
- Install the Java SE development kit 11
- Set the JAVA_HOME path to Java 11. (On Windows it can be done in the *Edit the system environment variables* menu)
- To run the application, execute 
```
./gradlew run 
```
from the command line.  
<img src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/UIDocumentation/Picture3.png?raw=true">  

## Bonus Features 

### JavaFx 
We chose to use JavaFX over Java Swing and Java 2D in order to have more control over the GUI layout. JavaFX's accompanying application, SceneBuilder, plays the same role as Java Swing's WindowBuilder. Using these tools, which are widely used to produce professional java applications, we were able to build an application with an appealing layout and visual scheme.

### Gradle Build
The gradle.build file was modified in order to incorporate our JavaFx GUI. A javaFx gradle plugin was used. It can be found here: https://github.com/openjfx/javafx-gradle-plugin

Due to this plugin, which only runs on java 11+, our environments needed to be updated accordingly. Once this was done, simply calling the gradle task run by:
```
./gradlew run
```
 this launched the app from the command line.

### Aesthetics 
We invested a significant amount of time to make our project aesthetically pleasing. Our Blue and Gold colour scheme, inspired by the video game League of Legends, reduces contrast while still letting visual features pop out. This makes for a User Interface that is easier to look at than a black-and-white alternative. In addition to creating textures for our application, our application has no Windows border about it, giving the application a very clean and self-contained appearance.  
<p align="center"><img src="https://raw.githubusercontent.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/master/src/main/resources/UIDocumentation/Picture4.png?token=AKVPXUGJE6H7LGMJIQ64B6S55XKLG"> </p>  
<p align="center"><img src="https://raw.githubusercontent.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/master/src/main/resources/UIDocumentation/Picture5.png?token=AKVPXUEXLTZID46FZQZAQ3S55XKLO"> </p>  
Our project has and makes use of textures for tiles, pawns, walls, and application window buttons. These are all kept in our project's subdirectories, namely /src/main/resources/. We also have additional .gif files in /src/main/resources/textures/reportFinalResult/ used to add a bit of fun into our project's end screen; and finally, the file /src/main/resources/textures/color_palette.png was used to ensure that colours used in our project was unified all the way through.  
Below this sentence, we display the actual textures used in our project:  <br>
<table style="width:100%">
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/icon_gamemode_generic_solo.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/icon_gamemode_versusguest.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/icon_gamemode_versushost.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/icon_gamemode_versuscomputer.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
  </tr>
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/icon_gamemode_versusofflineduo.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/Minimize.png?raw=true"> <br><sub>drawn by Daniel</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/Maximize.png?raw=true"> <br><sub>drawn by Daniel</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/Quit.png?raw=true"> <br><sub>drawn by Daniel</sub></td>
  </tr>
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/pawn_black.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/pawn_black_glowing.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/pawn_white.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/pawn_white_glowing.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
  </tr>
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/tile_blackTarget.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/tile_blackTarget_whiteSpawn.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/tile_whiteTarget.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/tile_whiteTarget_blackSpawn.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
  </tr>
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/tile_main.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/dev/src/main/resources/UIDocumentation/logo_black.png?raw=true"> <br><sub>drawn by Thomas.<br>The black portions<br> are white in-game,<br> but black here for<br>legibility.</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/dev/src/main/resources/UIDocumentation/logo_icon_black.png?raw=true"> <br><sub>drawn by Thomas.<br>The black portions<br> are white in-game,<br> but black here for<br>legibility.</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/color_palette.png?raw=true"> <br><sub>colorpalette used by Edwin</sub></td>
  </tr>
  <tr>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_horizontal_blackActive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_horizontal_blackInactive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_horizontal_whiteActive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_horizontal_whiteInactive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
  </tr>
  <tr>
    <td><img width=220 height=200 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_vertical_blackActive.png?raw=true"> <br><sub>drawn by Edwin. <br>Verticals are distorted here; <br>open them in a tab for viewing.</sub></td>
    <td><img width=220 height=200 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_vertical_blackInactive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 height=200 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_vertical_whiteActive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
    <td><img width=220 height=200 src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/master/src/main/resources/textures/wall_vertical_whiteInactive.png?raw=true"> <br><sub>drawn by Edwin</sub></td>
  </tr>
</table>
Note that while we do have wall textures, we did not actually implement their use into the application. This could be a potential bonus feature we add in the future, but as our simpler javaFX-made walls are sufficiently functional, we did not deem it necessary to fit it into the work of our five sprints.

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

