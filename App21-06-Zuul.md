# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)
In this game, the player must escape the area before they die. There are various items needed to be picked up, and used to progress through each section. The player has health that can be affected by events in the game. The players score is based on the locations reached, health remaining and if they escaped.

## User Requirements (10 Marks)

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 3 attributes such as inventory, health, and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. To win the game the player must escape, and therefore survive.
6. To lose the game, the player must die.
7. Specific rooms/ areas have restricted access unless the requirements are met.
8. Some items can be picked up, but not all.
9. Hidden commands that do not appear on the help menu, to enter cheats.
10. Events can cause the player to take damage.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
![Zuul Starting Locations](https://github.com/BNU-CO452/bluej-apps21-BNU-CO453-Liam/blob/master/app216-zuul/map.png)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game.  
This can be reversed engineered or created from scratch before coding is completed.* 

![Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App06%20Use%20Cases.jpg)  

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App21-06%20Classes.jpg)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from Hospital Ward  | "go north" from Hospital Ward | Enter Hallway | As expected | |    
| 02 | North from Hallway | "go north" from Hallway | Enter Stairs | As expected | |    
| 03 | East from Hallway | "Go Home" from valley | No exit message | As expected | |    
| 04 | Go | "go" from anywhere | Go where? message | As expected | |    
| 05 | East from Stairs | "go east" from stairs | blocked by fire message | As expected | |    
| 06 | Take item not in room | "take xxx" from anywhere | item not here message | As expected | |    
| 07 | Take valid item | "take torch" from Store Room | Item taken message | As expected | |    
| 08 | Use item player does not have | "use xxx" from anywhere | don't have item message | As expected | |    
| 09 | Equip item already equipped | "equip gasmask" from Laboratory | Already equipped message | As expected | |    
| 10 | Try to take ladder | "take ladder" from Roof | item cannot be taken message | As expected | |    
| 11 | Use item not in room | "use ladder" from Stairs | do not have this item message | As expected | |    
| 12 | Remove gasmask | "remove gasmask" from Laboratory | item removed message | As expected | |    
| 13 | Remove gasmask already removed | "remove gasmask" from Laboratory | not equipped message | As expected | |    
| 14 | Remove item not equipped | "remove xxx" from anywhere | not equipped message | As expected | |    
| 15 | Use medkit | "use medkit" from Operating Theatre | health restored message | As expected | |    
| 16 | Show Player Status | "status" from anywhere | status displayed | As expected | |    
| 17 | Use fire extinguisher | "use fire extinguisher" from Stairs | Roof safe message | As expected | |    
| 18 | Use torch | "use torch" from alley | Items in area now visible | As expected | |    
| 19 | use key | "use key" from Waiting Room | reception open message | As expected | |    
| 20 | Incorrect keypad code | "use keypad, xxx" from Waiting Room | Incorrect message | As expected | |    
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)

## Programming Issues (20 marks for 10 issues)
1. Trying to repeat method every 10 seconds causes problems
2. can't end game when player dies from gas?
3. message repeating twice after player has died
4. line repeats depending on how many commands are entered, after gas mask is equipped
5. if item description is more than one word, then item is null
6. stats do not update if changed while taking damage
7. player can type commands after death
8. transcript does not change when item is dropped in a room
9. "You are in at the stairs"
10. gas health alert

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

1. Extension: could have a leaderboard that displays player name and score.
2. Improvement: could put items in random places each time the game is played.
3. Improvement: could add ability to save progress.
4. Extension: could add a choice to select difficulty.
5. Extension: could add additional levels.
