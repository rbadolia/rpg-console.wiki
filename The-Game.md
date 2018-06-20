rpg-console is a simple console based role play game written in Java.

## Playing Instructions 
(For launch instructions please see the [readme](https://github.com/rbadolia/rpg-console/blob/master/README.md) of this repo)- 
* Select an option from the main menu. You can do the following -
1. Start a new game (this will take you to the play arena)
1. Load a saved game (this will load a last saved game)
1. Leave the game (You can exit the game if you want)

- Start new game will take you to the realm selection menu. Select a **realm** you are interested to play in.
- You will be taken to the welcome menu where you can **enter player details** - 
1. Enter a name of the player
1. Tell why you want to play this game
1. Divide bonus skill points into three characteristics - 
     1. Bonus Health (This will add to the base health),  
     1. Bonus Damage and (This will add to the damage you cause to an enemy) 
     1. Bonus Damage Variation (This will add to the random damage calculation factor)
     1. My personal choice for above options can be 1, 2, 2
* You will be shown the player statistics and a map of the realm. Have a careful look and start exploring. To move in the map simply use **A(Left)S(Down)D(Right)W(Up)**.
* When you reach to an enemy location, you will be shown its statistics. Have a careful look and decide whether you want to fight or not.
* You can go back to the **map** and **explore** other enemies.
* If you choose to fight, then the attacks will happen between player and the enemy. Based on health stats one will win or lose. You can always flee the player from the fight but that will cause a penalty.
* If you feel that player health is gone down, you can go to a **medic** and get some health from him. The medic can be used only once.
* Player's **experience levels** will keep increasing as long as he is defeating the enemies and progressing. Every **level up in the experience** make the player more damageable.
* Once player defeats all enemies, the game will end.
* You can exit from the game anytime by pressing wrong options 5 times or choose an exit option from the menu. 
* You can also **save** the state of the game and later reload the game from here.

## Customizations - 
* This game is configurable and you can control it via settings defined in **application.properties**.
* The new realms can be made with new enemy character. This can be done in **SerializationRealmConfigurationGenerator** class and a call to main of this class will serialize the realm configuration. This configuration will be loaded at runtime in the world based on user selection.
 

