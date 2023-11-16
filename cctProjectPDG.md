# Game Design Document
## Game Concept and Story
### Game Concept
**"The Binding of Issac in Sci-Fi"**
* Taking the contents from The Binding of Issac and giving it a Science Fiction setting.
* Dissertation will compare two different types of Procedural Dungeon Generation.
* Focuses on the main pricipals of the game to prevent going too out of scope of the project.
 
![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/13a08710-0a41-4ccd-9186-eea14e96dc37)

_The gameplay of The Binding of Issac featuring the room, enemies, player and the UI._
### Story
Astronaut shooting aliens and trying to escape the Alien Nest. Sort of like the Xenomorph nest from the film Aliens.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/1b993786-0107-4bd5-9787-9b19934a8ffc)

_Xenomorph Nest._

***

## Gameplay Mechanics and Rules
### Mechanics
**Shooting**

* The player can shoot in all directions to allow more control.
* Will have a range when shooting the projectiles, so when it exceeds the limit it will be destroyed.
* To be used to kill enemeies.
* Ammo will be unlimited.

**Health**

* Used to replenish any lost health.
* Health keeps the player alive.
* Can be found in chests, secret rooms and when beating a room full of enemies at random.

**Bombs**

* Used to open blocked paths to secret rooms, chests, and items.
* Can be used to kill enemies.
* Has explosion proximity range.
* The player can take damage from bombs.
* Found in chests, secret rooms and when beating a room full of enemies.

***

## Level and World Design
* The levels of dungeons are grid-based.
* The includes multiple adjacent rooms that the player an explore.
* Each new room entered the door become locked and the player must defeat all the enemies to progress.
* Each dungeon level is randomly generated.
* To get to the next level the player must defeat the boss in the boss room.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/28151c1f-a37f-4ded-bae0-3b95e92a3842)

_The grid layout in The Binding of Issac._


***

## Character and Enemy Descriptions
### Player
* An astronaut with a damaged spacesuit.
### Enemies
* Alien that chases the player to inflict damage.
* A Boss Alien similar to the normal Alien with more health.

***

## Art and Audio Style and Assets
### Art
* Pixel Art
### Audio
* 8bit style
### Assets/Placeholders
* Unity Asset Store
* Itch.io
* Kenney
* Humble

***

## User Interface Design
* Health Bar
* Items and the amount of items
* Mini map
***

## Audience
* Made for people who like rogue-like top-down shooters with the theming of Sci-Fi.
***

# Technical Design Document
## Engine and Technology Choices
### Unity Engine ver.2022.3.6f1
The Unity Engine will be used to help with building the dissertation game project.
This Engine was chosen because it allows to create 2-D environments which are needed to make a game similar to The Binding of Issac.
 

## Database Structure and Data Management
## Tools and Software used for Development
## Game Architecture, Including Components and Systems
## Algorithms and Technical Solutions
### The Issac Algorithm
The Issac algorithm (which was named that due to the algorithm not having an official name because it is not documented anywhere) is the algorithm that is used to create the grid-based dungeon map seen in The Binding of Issac. Issac also takes inspiration from the dungeons from the Zelda series. To get an understanding on how this would work in Unity 2022 the algorithm would need to be broke down into small chunks to manage with implementation.

**The Normal Room Template**

To start with a normal room game object is needed to create the rooms that will procedurally generate on the grid-map. This is done by creating an empty game object that contain child game objects of walls and doors that are created with square sprites. The nomral room game object would also need to be prefabbed in order to be instantiated (spawned) in script when procedurally generated.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/3d0056c6-66cb-4301-9f83-a2f3ce5943da)

_A normal room prefab with the doors and walls._

**The "Room" Script**

The room script is used to store the data of the room such as, the doors and the index that is used place the room in a random location on the grid-map to produce the procedural effect. The script is applied to the prefab normal room as a component.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/3638281f-ff3c-4b68-9635-00bdf8831821)

_The Room script component showing the access to doors for the room._

The room index allows rooms to be placed on the grid-map at random and also getting the data needed to open the doors in directions of the adjacent rooms next to that room. The open door function contains conditions of what door should be opened based on its location on the grid-map.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/fbf97a7f-828f-494c-9f1a-e222f29983ec)

_The data needed for the room to procedurally generate._

**The "Room Manager" Script**

The room manager script contains the Issac algoorithm to procedurally generate the grid-map full of rooms.
The script is applied to an empty game object called room manager as a component.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/903b961a-569a-43c7-b147-eea21a36e456)

_The room manager script and its values added to room manager game object._

**Start**

The StartRoomGenerationFromRoom function is used to generate the starting room of the dungeon in the middle of the map. This done by adding the starting normal room index to the first of a queue and placing that room index in the middle of the room grid array which would be (5,5) for the instance of this project/artefact. Then the starting normal room prefab can be instantiated (spawned) on the grid-map and add the room index to the list of room prefab game objects. This function is placed in the monobehaviour start function in Unity.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/60914ac5-e372-4254-b8d4-096f83f6e7f1)

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/5e0c6e09-1fd9-4ead-be2a-b408f3517aca)

_The start room generation function to help spawn the starting room on grid-map._

The GetPositionFromGridIndex function within the StartRoomGenerationFromRoom function is used to calculate the position of the roomIndex on to the grid-map to allow randomization maps.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/062409c2-a0f0-42ad-9805-9fc1dd7f07ac)

_The GetPositionFromGridIndex function._

**Update**

In the Unity update function, this is where the algorithm happens each frame to make the dungeon grid-map to take shame in run-time. It shows the conditions of the procedural dungeon generation, such as when it generates rooms, when the generation is complete, and when it needs to be regenerated again due to issues with the algorithm.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/9e029acd-8502-4c35-b349-ad5ab6ef5fb7)

_The Update function performing the procedural dungeon generation._

The TryGenerateRoom function is similar to the starting room function as it continue to generate rooms after the starting room but has conditions that make it stop generating a room in a specific direction.

![image](https://github.com/ReeceB98/cctProjectPDG/assets/92160446/f7c272d1-98cd-4679-935f-42fc7d44caae)

_The TryGenerateRoom function._

## Hardware Requirements and Optimization Strategies