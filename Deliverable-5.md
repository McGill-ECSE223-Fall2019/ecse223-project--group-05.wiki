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

## Bonus Features 

### JavaFx 


### Gradle Build
The gradle.build file was modified in order to incorporate our JavaFx GUI. A javaFx gradle plugin was used. It can be found here: https://github.com/openjfx/javafx-gradle-plugin

Due to this plugin, which only runs on java 11+, our environments needed to be updated accordingly. Once this was done, simply calling the gradle task run by:
```
./gradlew run
```
 this launched the app from the command line.

### Aesthetics 

