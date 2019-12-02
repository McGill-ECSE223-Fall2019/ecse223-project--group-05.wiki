<p align="center"><img src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/dev/src/main/resources/UIDocumentation/logo_black.png?raw=true"></p>  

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
<img src="https://github.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/blob/dev/src/main/resources/UIDocumentation/Picture3.png?raw=true">  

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
<p align="center"><img src="https://raw.githubusercontent.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/dev/src/main/resources/UIDocumentation/Picture4.png?token=AKVPXUGJE6H7LGMJIQ64B6S55XKLG"> </p>  
<p align="center"><img src="https://raw.githubusercontent.com/McGill-ECSE223-Fall2019/ecse223-project--group-05/dev/src/main/resources/UIDocumentation/Picture5.png?token=AKVPXUEXLTZID46FZQZAQ3S55XKLO"> </p>  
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
Note that while we do have wall textures, we did not actually implement their use into the application. This could be a potential bonus feature we add in the future, but as our simpler javaFX-made walls are sufficiently functional, we did not deem it necessary to fit it into the work of our five sprints.<br>
Oh, and yeah there are also .gif files used in our application for whenever games are finished. The gif art wasn't made by members of the team, however; so they won't be featured here in the wiki.
