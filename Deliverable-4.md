## Requirements for Deliverable 4
1. State Machine Specifications
2. Implementation of Controller and View
3. Mapping of Gherkin Scenarios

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

## State Machine Model
![Untitled Diagram (1)](https://user-images.githubusercontent.com/25388214/69014515-25d9ee00-0959-11ea-881d-5ba54d1e61f4.jpg)
We designed a parallel state machine to combine the concurrent perspective of a move along a row and a move along a column. The two orthogonal regions are RowState and ColumnState. Each pawn has its own state machine. Due to the large number of guards per transition, we decided to label every transition with a letter or number. The transitions in the RowState region are labeled with letters and the transitions in the ColumnState region with numbers. The legend for the guards is shown below. 
### Description of the State Machine 
The state machine for the pawnState is split between 2 parallel state machines. When a player decides to move on the board, the state of the parallel state machines only update according to the direction of the movement. The rowState state machine only updates on vertical (North to South) movement and the columnState state machine only updates on horizontal (West to East) movement. Both state machines have similar functionality. There are states for when the player is near a border, states for when the player is at the border and states for when the player is not near a border (more than 1 tiles away). 
1. When a player is in the in-between states and makes a stepmove (1 tile), they can either remain in the in-between state or enter a near-border state; while a jumpmove (2 tiles) can also remain in the in-between state, it can also enter a near-border state and a on-border state. 
2. When a player is in the near-border state and makes a stepmove they can either enter the on-border state or to the in-between; however a jumpmove in one of the directions is illegal as they would end up outside the board, therefore they can only jumpmove to the in-between state. 
3. When a player is in the on-border state, the stepmove and jumpmove in one of the directions are illegal and the player can only stepmove to a near-border state or jumpmove to the in-between state.

The initial state of the vertical movement depends on whether or not the player is black of white. The white player starts on the south-most row, therefore they start in the OnSouthBorder state, while the black player starts in the north-most row, therefore they start in the OnNorthBorder state. 

### Legend 
#### RowState
A: InitialVerticalState -> OnNorthBorder
```
entry [ playerIsBlack() ]
```  
B: InitialVerticalState -> OnSouthBorder
```
entry [ playerIsWhite() ]
```
C: OnNorthBorder -> BetweenNorthSouthBorder
```
jump(MoveDirection dir) [dir == MoveDirection.South && isLegalJump(dir)] 
```
D: NearNorthBorder -> BetweenNorthSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.South && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.South && isLegalJump(dir)]
``` 
E: BetweenNorthSouthBorder -> OnSouthBorder
```
jump(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() == 7 && isLegalJump(dir)]
```
F: BetweenNorthSouthBorder -> OnNorthBorder
```
jump(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() == 3 && isLegalJump(dir)]
```
G: OnSouthBorder -> BetweenNorthSouthBorder
```
jump(MoveDirection dir) [dir == MoveDirection.North && isLegalJump(dir)] 
```
H: NearSouthBorder -> BetweenNorthSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.North && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.North && isLegalJump(dir)]
```
I: OnNorthBorder -> NearNorthBorder
```
move(MoveDirection dir) [dir == MoveDirection.South && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
```
J: NearNorthBorder -> OnNorthBorder 
```
move(MoveDirection dir) [dir == MoveDirection.North && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && isLegalJump(dir)]
```
K: NearNorthBorder -> BetweenNorthSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.South && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.South && isLegalJump(dir)]
```
L: BetweenNorthSouthBorder -> NearNorthBorder 
```
move(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() == 3 && isLegalStep(dir)] 
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && getCurrentPawnRow() == 3 && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() == 4 && isLegalJump(dir)]
```
M: BetweenNorthSouthBorder -> NearSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() == 7 && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && getCurrentPawnRow() == 7 && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() == 6 && isLegalJump(dir)]
```
N: NearSouthBorder -> BetweenNorthSouthBorder 
```
move(MoveDirection dir) [dir == MoveDirection.North && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.North && isLegalJump(dir)]
```
O: OnSouthBorder -> NearSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.North && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && isLegalJump(dir)]
```
P: NearSouthBorder -> OnSouthBorder 
```
move(MoveDirection dir) [dir == MoveDirection.South && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
```
Q: BetweenNorthSouthBorder -> BetweenNorthSouthBorder 
```
move(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() >= 4 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() >= 5 && isLegalJump(dir)]
move(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() <= 6 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() <= 5 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && getCurrentPawnRow() >= 4 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && getCurrentPawnRow() <= 6 && isLegalJump(dir)]
```
R: BetweenNorthSouthBorder -> NearNorthBorder
```
move(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() == 3 && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.NorthWest) && getCurrentPawnRow() == 3 && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.North && getCurrentPawnRow() == 4 && isLegalJump(dir)]
```
S: BetweenNorthSouthBorder -> NearSouthBorder
```
move(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() == 7 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.South && getCurrentPawnRow() == 6 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.SouthEast || dir == MoveDirection.SouthWest) && getCurrentPawnRow() == 7 && isLegalJump(dir)]
```
#### ColumnState
1: 
There is no guard on this transition because for both pawns the initial state is always _BetweenWestEastBorders_  
  
2: OnWestBorder -> BetweenWestEastBorders
```
jump(MoveDirection dir) [dir == MoveDirection.East && isLegalJump(dir)]
```
3: NearWestBorder -> BetweenWestEastBorders
```
move(MoveDirection dir) [dir == MoveDirection.East && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.East && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && isLegalJump(dir)]
```
4: BetweenWestEastBorders -> NearEastBorder
```
move(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() == 7 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() == 6 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && getCurrentPawnColumn() == 7 && isLegalJump(dir)]
```
5: BetweenWestEastBorders -> OnEastBorder
```
jump(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() == 7 && isLegalJump(dir)]
```
6: BetweenWestEastBorders -> OnWestBorder
```
jump(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() == 3 && isLegalJump(dir)]
```
7: BetweenWestEastBorders -> NearWestBorder
```
move(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() == 3 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() == 4 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && getCurrentPawnColumn() == 3 && isLegalJump(dir)]
``` 
8: NearEastBorder -> BetweenWestEastBorders 
```
move(MoveDirection dir) [dir == MoveDirection.West && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.West && isLegalJump(dir)]
```
9: OnEastBorder -> BetweenWestEastBorders 
```
jump(MoveDirection dir) [dir == MoveDirection.West && isLegalJump(dir)] 
```
10: OnWestBorder -> NearWestBorder
```
move(MoveDirection dir) [dir == MoveDirection.East && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && isLegalJump(dir)]
```
11: NearWestBorder -> OnWestBorder 
```
move(MoveDirection dir) [dir == MoveDirection.West && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
```
12: NearWestBorder -> BetweenWestEastBorders 
```
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.East && isLegalJump(dir)] 
move(MoveDirection dir) [dir == MoveDirection.East && isLegalStep(dir)]
```
13:  BetweenWestEastBorders -> NearWestBorder 
```
move(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() == 3 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() == 4 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && getCurrentPawnColumn() == 3 && isLegalJump(dir)]
```
14: BetweenWestEastBorders -> NearEastBorder
```
move(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() == 7 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() == 6 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && getCurrentPawnColumn() == 7 && isLegalJump(dir)]
```
15: NearEastBorder -> BetweenWestEastBorders 
```
move(MoveDirection dir) [dir == MoveDirection.West && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
jump(MoveDirection dir) [dir == MoveDirection.West && isLegalJump(dir)]
```
16: NearEastBorder -> OnEastBorder
```
move(MoveDirection dir) [dir == MoveDirection.East && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && isLegalJump(dir)]
```
17: OnEastBorder -> NearEastBorder 
```
move(MoveDirection dir) [dir == MoveDirection.West && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && isLegalJump(dir)]
```
18: BetweenWestEastBorders -> BetweenWestEastBorders 
```
jump(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() <= 5 && isLegalJump(dir)]
move(MoveDirection dir) [dir == MoveDirection.East && getCurrentPawnColumn() <= 6 && isLegalStep(dir)]
jump(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() >= 5 && isLegalJump(dir)]
move(MoveDirection dir) [dir == MoveDirection.West && getCurrentPawnColumn() >= 4 && isLegalStep(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthWest || dir == MoveDirection.SouthWest) && getCurrentPawnColumn() >= 4 && isLegalJump(dir)]
jump(MoveDirection dir) [(dir == MoveDirection.NorthEast || dir == MoveDirection.SouthEast) && getCurrentPawnColumn() <= 6 && isLegalJump(dir)]
```
