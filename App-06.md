# App06: Zuul Game Console Application
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*

## Description (10 Marks)
This game you begin in a cave after falling down a well. You are surronded by darkness and need to gain courage. Once they have gained the courage they can navigate through the map finding items, and telling you what items are required for what. You need to go around the rooms and gaining items to be able to move to the end... However every turn you take you lose score and energy! Try to take the least turns to get around the room and to the treasure! 
If your energy hits 0 then you lose instantly, so be weary..

## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.

## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Example of Game Requirements
Out game will consist of 12 rooms based on the classic Calossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
### Item List
1. Tennis racquet
2. Ball can't be picked up without having a tennis racquet.


## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
![image](https://user-images.githubusercontent.com/61013618/104858325-22a01080-5916-11eb-98a9-e8af7678c987.png)

### UML Class Diagram (20 marks for 10 classes)
![image](https://user-images.githubusercontent.com/61013618/104857901-7f4dfc00-5913-11eb-8a2f-3fddb2c38d63.png)
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from caveEnterance | "go south" from caveEnterance| "You need a SWORD"| As expected |Works |    
| 02 | West from caveEnterance| "Go West" from caveEnterance| Gone west to miningSite | As expected |Works |    
| 03 | Wrong Direction | "go west" from miningSite | Go where? message | As expected  | Works|  
| 04 | East from noteRoom, no lighter| No item| You need a LIGHTER| As expected |Works|  
| 05 | Pick up SWORD| get | Picks up sword| As expected |Works|  
| 06 | Pick up TORCH| get | Picks up TORCH| As expected |Works| 
| 07 | Pick up EXPLOSIVES| get | Picks up EXPLOSIVES| As expected |Works| 
| 08 | Gets treasure| none, get to the end | Prints out you win with quit| As expected |Works| 
| 09 | Run out of stamina | none, occurs | "You lost" get quit| As expected  | Works|    
| 010 | Run out of points| none, occurs | nothing, at 0| Goes to negatives |Going to fix now|  
| 011 | Run out of points| none, occurs | nothing, at 0| As expected |Added if's to avoid going under 0.|  



## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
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
1. Functions can be too long
2. No planning beforehand
3. Validating the user input
4. Naming can be improved
5. Actively commenting instead of prolonging

## Application Evaluation (10 Marks for 5 improvements)
The five ways I'd improve this game are:
1. Add more rooms to make the game larger
2. Add more items to improve difficulty
3. More of a fantasy depth
4. Potential battles
5. Questions and player interactablility