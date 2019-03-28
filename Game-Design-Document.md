# Overview 
Final Fantasy Mystery World is a roguelike game where the narrative takes the player into a medieval world full of fantasies. 3 types of heroes the player will be able to choose and upgrade it during 3 different quests, each one even more difficult than the previous one because at the end, a final boss will be waiting for the hero.

![Overview](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Overview.jpg)


Every quest will have enemies; these enemies will help the player to get more experience to level up the hero and money to level up the damage and buy new abilities at the shop. It is important to give that feedback to the player with the enemies and at the end of every quest completing those objectives so he/she will want more any time.

These abilities will help the player to experience a better gameplay, using them as a synergy with the attack system to have more fun and experience that feeling of flow that, as designers, we search.

The movement system is one of the main mechanics, the fact that it is a turn-based gameplay makes it very strategic and the winning a strategy game makes the player experience a better way to enjoyment.

The game is expected to last 20 min, most of the time in quests and less time in the lobby and participating in the narrative as a spectator of events.

# Game Design Document Index

+ [Game Design Document](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document)
   + [Overview](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#overview)
  + [Game Pillars](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#game-pillars)
    + [Selling Points](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#selling-points)
  + [Narrative Structure](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#narrative-structure)
  + [Game Loop](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#game-loop)
  + [Lobby Shuttle - Safe Zone](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#lobby-shuttle)
    + [Home](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#home)
    + [Shop](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#shop)
    + [Quest Zone](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#quest-zone)
    + [Return from Quest Zone](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#return-quest-zone)
  + [Quests Flow](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#quests-flow)
  + [Gameplay Features](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#gameplay-features)
    + [Win/Lose Condition](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#winlose-condition)
    + [Movement System](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#movement-system)
    + [Combat System](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#combat-system)
    + [Stats](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#stats)
    + [Enemies](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#enemies)
    + [Money](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#money)
    + [Experience](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#experience)
    + [Items](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#items)
    + [Save Properties](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#save-properties)
  + [Maps](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#maps)
  + [Character selection](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#character-selection)
  + [Controls](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#controls)

# Game Pillars
These are the main ideas about our game:

* **Narrative Quests:** The Quest system is involved with the primary story, every Quest completed count up to finish the End Game. The entire narrative will follow the hero's journey. 

* **Dynamic Turn System:** When player is not at Lobby, he doesn't have free movement, so every movement/attack/item used will count turn, this be the same on enemies.

* **Lobby Shuttle:** This is the central zone, where the player can travel to all other places: Shop, Home, Quests.
 
## Selling Points

> 1. Great immersion in an unknown Mystery World
> 1. Use Powerfull Abilities 
> 1. Choose Different types of Characters
> 1. Upgrade your character

# Narrative Structure
In Final Fantasy Mystery World all starts when an evil creature escapes from the Final Fantasy kingdom.
The player and his best friend will be involved in this conflict from the moment they are transported to that kingdom. When the player awakes there he meets a friendly creature, which informs him of the situation. His best friend is undercontrol of the most evil creature in the kingdom and the player will must rescue him and then return to the real world.

It will be a dangerous and greatful adventure where the player way to think will change because of this new experience.

# Game Loop
This is the Engage System, designed to approach user to an unstoppable player progression.

![Game loop](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Engage_System.png)

# Lobby Shuttle

The Lobby is a Safe Zone, that means that player can not die o lose Health Points there. Also, unlike inside Quests the movement is absolutely free, there is no grid. The biggest part of the story elapses here.

![Map lobby](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Map%20Lobby.png)

This Safe Zone has four  functionalities:

![Lobby](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Lobby%20Diagram.png)

## Home
This is the safest zone in the game, the music and the art must transmit calm to player. Here, player will respawn every time he abort mission or die. Also, he can save their progress if he want.
 
![Home](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Home.png)
On this picture the green zone represents the walkeable tiles. Inside this there is an ENTER/EXIt square and the blue circle P1, that represents where the player respawn when abort or die. Finnaly the yellow slot that saves the game when the playe interacts.

To see save method go [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#save-properties)
## Shop
This zone is where the player will transform the rewards (coins), into character improves with buyable items.

![Shop](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Shop.png)

The green tiles shows the walkeable zone, and the yellow one open the shop UI, where player can buy items.

See the available items and his definition [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#items)

Map position: Up to the left. The shop is the most important zone of the lobby, so we must give to player the maximum visibility on isometric. Is also situated here because according to the "heroes journey" when structure is situated up to left it means that hero looks at the difficulty past, and here is when decide buy items to superate it.

## Quest Zone
Here player has to select what quest will choose to go. If the quest is undone, a mark will be put on the UI to represent it. All quests can be repeated infinite times to pick up drops and upgrade character if is necessary.

This zone is not a separete room as the last one, so there will be a sign that shuttle you up.

Map positionn: Up to right. That position represents as the hero's joureny a dangerous future. Thus player will keep atenttion and see the Quest Zone as a respectful place.

## Return from Quest Zone
This is only used to represent the hero came back. When player finish victoriously some quest will enter by this zone.

Map position: Down to left. This is because as heroes journey say, a structure situated down left means that he looks for an overcame past. It is also aligned to the Quest Zone, this is important because player has to feel the maximum ease to progress on.

# Quests Flow
This will be the player navigation during the Gameplay.

![QuestFlow](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Quest%20Flow%20Diagram.png)

Starting from "Introduction Quest", where player will know the basic knowledge to be prepared to start the real game. There's one special attack that the game will give to player to introduce him to the ability system. There is also the first fight and the first drop, this drop rate will be 100% to be sure that player recieves the gold. At the middle of the quest, player will find an extrange fountain, this will give him the opportunity to obtain a full heal or a full regeneration of mana. Finally, when player beats the end of the quest, he's gonna obtain the final reward.

After improving himself in the lobby, the First Quest will start. Here the player will go to find a special attack to be more powerfull, this ability will be found on the temple of the godness.

After improving himself in the lobby, the final Quest will start. Here will reach the END GAME and fight versus the creature that steal his friend.

All map quests can be repeated to give player the oportunity to train his character. Obiously the reward quests will not be given another time.
# Gameplay Features
Here there are all Game Features that have to be considered to develop our game:

## Win/Lose Condition
The winning system is attached to the feeling of Flow; it is determined to have little victories in every quest, having a clear reward that will help the player to get stronger for the next quest. The big victory is clear, beating the final boss will end the game, giving the player a cinematic that will be the cream of the top.

The lose condition is clear and simple, if the player dies in the middle of a quest, he/she will be returned to the lobby with the same stats and money with which he/she started the quest.

## Movement System
As we can see on the following gif, player can move 4 Directions on the isometric style using the Left-Joystick: N,O,S,E. But, if player press "RT" button, when uses the Left-Joystick he are going to move diagonals: N-O, S-O, N-E, N-E. He can only move one box per turn, if the movement has done the turn is out and other moving entities can do the same patrons. 

![Movement System](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Movement_System.gif)

Do not confuse the basic movement with movement abilities. These can move player multiple slots if are used.

On another hand, we have the opportunity to move the direction the player faces. To do this we must use the D-Pad of the controller. This will be usefull to know the direction that player are going to atack or throw an ability, that will not burn our turn as well.

To check a scheme of the controllers click [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#controlls)

## Combat System
The combat will be useful only when player enters in a quest. As the movement, the player can attack in 8 directions. The basic attack range is one square in the direction that characters faces, as the gif shows, the player attacks with the basic ability moving his position forward and backward quicky, here is when the enemy recive the damage. This variable is the character stat named "Damage", and the scale is per one, that means that the basic attack always be the same as the Damage stat.

![Combat System](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Combat_System.gif)

The basic attack is not the unique way to deal damage to other entities, there's one more, the special attacks named abilities as well. The way to throw one of these is opening the menu with LT and choosing one, this automatically will throw up. The range will vary according to the type of ability. You can see all abilities in the special attack table, showed [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#items)


## Stats

* **HP:** The Health Points are basically the player life, if the number of HP becomes 0 or less, the player will die. These can be restaured in specific places on the map, or drinking HP potions. Finally, when player level up, his life will be recovered

* **Mana:** The Mana Points is like the energy that player has to throw abilities. It can be restaured in specific places on the map, or drinking Mana potions. Every single ability has different costs. Finally, when player level up, his mana will be recovered

* **Damage:** The number of Damage is the Health Points that losses the one who receives the basic hit, the abilities damage will scale differently depending on what ability is used.

* **Evasion:** Is the probably to miss one hit, the global game evasion is 10% in all cases. This stat is going to be applicated to all entity that can attack.  

All these stats will increase as the player level up, but evasion will keep in 10% always. 

* **How stats grow:** Depending on the character chosen, the stats will grow differently: 

**Warrior** Level 1-5: +40Hp, +20Mana, +10 Damage.
Level 6-10: +50Hp, +20Mana, +15Damage.
Level 11-20: +70Hp, +20Mana, +25Damage.

**Archer** Level 1-5: +30Hp, +20Mana, +15 Damage.
Level 6-10: +40Hp, +30Mana, +25Damage.
Level 11-20: +60Hp, +40Mana, +25Damage.

**Mage** Level 1-5: +20Hp, +30Mana, +5Damage.
Level 6-10: +30Hp, +50Mana, +15Damage.
Level 11-20: +50Hp, +70Mana, +15Damage.

## Enemies
This kind of entities will be founded on Quests. These are distributed by the map level, put strategically. If 50% of all the enemies are killed, the level are going to spawn randomly so many, in such way to keep player always alert.

All enemies are not going to be the same:

|  IMAGE  |  NAME  |  DESCRIPTION  |  HP |  DAMAGE | GOLD DROP  | XP |  QUEST WHERE IT IS FOUND | 
| :----------: | :--------: | :--------------------: | :----: | :----: | :----: | :------: |:--------------: |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_01.png) |  Carnivorous plant 1  | Static enemy | 100 | 10 | 25 | 100 | Tutorial |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_02.png) |  Carnivorous plant 2  |  Static enemy | 200 | 20 | 50 | 100 | Quest 1 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_03.png) |  Frog 1  | Same Player way to movement, same way to attack| 50 | 15 | 50 | 200 | Tutorial |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_04.png) |  Frog 2  | Same Player way to movement and same way to attack | 200  | 30 | 100 | 200 | Quest 2|
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_05.png) |  Totem 1  | Same player way to movement and attack throwing spells 1x2 tiles | 50 | 10 | 150 | 250 | Quest1 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_06.png) |  Totem 2  |  Same way to movement and attack throwing spells in area 3x3 tiles centering on his tile position | 75 | 20 | 150 | 250 | Quest 2| 
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_07.png) |  Buster 1  | It follows the player slowly and does 1 attack every 2 of the player | 300 | 20 | 150 | 250 | Tutorial| 
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_08.png) |  Buster 2  | It follows the player slowly and does 1 attack every 2 of the player | 300 | 20 | 150 | 250 | Quest1 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_09.png) |  Dragon 1  | It throw flames in a 4x4 range to the player | 250 | 70 | 200 | 300 | Quest1 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_10.png) |  Dragon 2  |  It throw flames in a 4x4 range to the player | 250 | 70 | 200 | 300 | Quest2 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_11.png) |  Demon  |  Moves at the player speed and it does 2 attacks when the player fails his attack | 300 | 100 | 250 | 400 | Quest 2|
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_12.png) |  Dark mage  | It throw spells in a 4x4 range to the player | 150 | 120 | 250 | 400 | Quest 2|
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/Art_Bible/Enemy_13.png) |  Magical creature ice  | If its close enough to the player it will attack him with meele attacks and if its in a 3x3 area it will throw magical spells | 150 | 100 | 200 | 350 | Quest 2|

Every single normal enemy will give player an amount to 100XP, Medium Bosse 1500XP, and finally Final Bosses 5000XP.

### PathFinding
The non-static enemies will have a PathFinding System to find and follow player, the range to start following is the same as the camera vision, if the enemy is not static and is inside the camera range, he will follow player, thus, player will think enemies are coming for he all time. 

### Drops
The natural drop is the Gold. The probability of the drop when enemy die is 40%. There will be enemies like medium and final bossses that the probability will be 100% drop. 

When the drop stay on the floor, player can pick up it moving just foreward as the gif shows.
![Drop System](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Drop_System.gif) 
## Money
The currency of the game are the Gold that drops the enemies when die, also, can be founded at the end of the level. Finnaly we want the player finish the level with enough money to buy an upgrade, so, the gold founded at the end will be automatically increased if the drops were very very poor. This is a hidden mechanic and player won't know about it.

## Experience
This is a resource that premets player scale in order to progress as new level enemies. Thus, the player has an advanntage if repeat map quests, obtaining more experience will increase character number of EXP, if this number arrives to the maximum EXP number of the actual level, player will level up, and his stats will increment as well. The next maximum EXP number will increase logaritmically. So level 100 has bigger maximum EXP number than level 1.
## Items
* **Backpack:** This will be a free gift from the owner's shop. This will give us the opportunity to keep items, the limitated space will be 5 slots only for potions, others items will be absorved by character.

* **Health potion:** This recipient will be sold for 250 Gold in the shop and will contain an elixir that restore the entire life.
![PotiHP](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/PotiHP.png)

*  **Mana potion:** This recipient is likely the last one, will be sold for 250 Gold in the shop and will contain an elixir that restore the entire mana.
![PotiMana](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Mana%20Poti.png)

* **Abilities:** The abilities become a must have if you want to enter to next quests. This slot can only be bought once time  

|  IMAGE  |  NAME  |  DESCRIPTION |  SCALE DAMAGE | MANA COST 
| :----------: | :--------: | :--------------------: | :----: | :----: |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/FirstAbility.png) | Beginner necklace gem | This is the first Ability player obtains in the tutorial, every single character will have a different one, explained [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Game-Design-Document#character-selection) | 1.5 | 10 |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/IcePowerQueen.png) | Ice Queen Soul | This Ability gives you the power of the "Ice Queen", player can flash 3 tiles| - | 20 |



* **Upgrade weapon:** This item automatically will give us more damage as stat. It will cost 1500 Gold and give us +100 of Damage. This only can be bought once time.

|  IMAGE  |  NAME  |  DESCRIPTION |  SHOP COST | 
| :----------: | :--------: | :--------------------: | :----: |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/sword.png) | Legendary Sword | This is the Upgrade of the "Warriorr's" pricipal weapon, increase the total damage of the player| 500|
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/bow.png) | Legendary Bow | This is the Upgrade of the "Archer's" pricipal weapon, increase the total damage of the player| 500| 
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/MageSword.png) |Legendary MageSword |This is the Upgrade of the "Mage's" pricipal weapon, increase the total damage of the player| 500|


## Save Properties
The save method is going keep all variables like gold, hp, mana, damage, experiennce, level of the character. Also will keep the items that player has, and the point of the story/quests flow that player has arrived.

# Maps
## Tutorial level

The objective of this tutorial level is for the player to become familiar with the main mechanics of the game, it's important that player doesn't feel that is being teached. 

* **1rst room**: empty room, with a strange paper on the middle, it says there is a village near (2km). When player reads the paper, the door opens.

* **2nd room**: some rocks, player only can move N-S-E-O, but if press LT player will move diagonal. He need move diagonal to cross rocks and go throw the door. In the wall there will be a "LT + joystick symbol". In this room an enemy will appear on the top of the map that can't acces, and will anticipate player his presence and the back door system. Also he will move diagonal. 
 

* **3th room**: player faces his first enemy of the game. A text will appear in the wall saying the botton to attack. After defeating him the player will move on to the next room.
* **4th room**: concept of "drop". When the player kill an enemie, this will drop money, and player will situate the character up there. Just in that moment a text in the wall will appear teaching how to open stat menu.

* **5th room**: The next room will be different depending the character chosen: 
**Archer**: when obtain the ability appear 2 enemies located in front and diagonal of the player. 
**Mage**: when obtaining the ability, 3 enemies appear in front in triangle formation.
**Warrior**: when get the ability appear 4 enemies around you by magic.
All the enemies of the tutorial will die in 1-2 hits. You can not access enemies with basic attacks, except the Warrior.


* **6th room**:Finally the last concept that player must know is the fountain safe room. Here will be a fountain monument in the middle of the room, this will show player a dialogue UI in which the fountian asks player what he would do, restore HP or Mana.

* **7th room**: Strong enemy at the middle with 2 easy to kill enemies around he, also there will be an npc (seller daughter). When player kill all enemies, (victory song) dialog with the women appears. And Finnaly player goes to the LOBBY.

All the rooms that have enemies or fountain will have the exit closed until the player defeat the enitities.

## Quest 2 level

In this second map the player will have more freedom to explore the map. Now the player will have to choose  if he wants to risk dying to find the fountain and recover his health, or kill more enemies to have more money to spend in the store.

## Quest 3 level

In the final level the player should have bought the second ability and he should have enough potions to withstand the enemies. The player can not fight with the last boss without first having faced the previous boss. The path will be blocked and you can only overcome it when you get your last ability by defeating the first boss of the level. With this ability he will overcome the block and he will face the last enemies before the final boss.


# Character selection
This is an important polish content, the gameplay will be conditioned on which character is chosen.

|  IMAGE  |  CLASS|  DESCRIPTION  |  HP | MANA | DAMAGE | ABILITY |  
| :---------: | :---: | :--------------------: | :----: | :----: | :----: | :--------------------: |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Warrior%20-%20_Marche%20Radiuju_.png) |  Warrior| Has less mana but more life | 200 | 150 | 10| Has less life but more attack | 100 | 150 | 20 | turns on its own axis damaging all the enemies that are around one tile, including diagonals |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Mage%20-%20Ritz%20Malheur.png) | Mage| Has less life but more mana|100 | 300 | 10 | throws a ball of energy that, upon impact, damages adjacent enemies arround one tile. The maximum range is 3 tiles, if there's an enemy before kick on it |
| ![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/GDD/Archer.png) |  Archer| Has less hp but more attack | 100| 150 | 20 | Throw an arrow with great damage to the enemy. The maximum range is 3 tiles, if there's an enemy before kick on it |

# Controls

![Controls](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/Controls3.png)
* **Left Joystick: Move** -Player Movement between grid squares.
* **D-Pad: Change Direction** -Rotate player Direction without losing turn.
* **Start: Pause** -Opens the menu to Exit, abort mission, return to game, and the global game options. 
* **Y: Inventory** -Opens the menu to see the player info, and items
* **A: Interact/Attack** -Will be activated when an interaction with objects or npc were required. If there is no interaction it is possible to attack with a basic
* **LT: Open Menu Abilities** -If the player keeps "LT", a menu will open showing your Special Attacks
* **LT+Y/B/X/A: Abilities** -Choose a different Special Attack with Y/B/X/A.
* **RT:** When clicked, only diagonal movement is permited. When it is up, only straight movement. 


***
