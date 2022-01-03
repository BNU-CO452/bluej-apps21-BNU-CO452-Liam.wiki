# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)
In this game, the player must escape the area before they die. There are various items needed to be picked up, and used to progress through each section. The player has health that can be affected by events in the game. The players score is based on the locations reached, health remaining and if they escaped.

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 3 attributes such as inventory, health, armour and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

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
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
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
