# Page Index

* [Introduction](#introduction)
* [Technical Risks](#technical-risks)
* [Software List](#software-list)
* [Hardware List](#hardware-list)
* [External Code](#external-code)
* [Code Style](#code-style)
     * [Naming Conventions](#naming-conventions)
     * [Variables](#variables-1)
     * [Conditionals](#conditionals)
* [Code Architecture](#code-architecture)
* [Target Hardware](#target-hardware)
* [Performance Budgets](#performance-budgets)
* [Branching Policy](#branching-policy)
* [Version List](#version-list)
* [Build Method Delivery](#build-method-delivery)

# **Introduction**

This page talks about the Tech Design Document for the Final Fantasy: Mystery World. All technical content about the game will be here.

# **Technical Risks**

  * **Memory Leaks:** In order to prevend them, we are going to use programs that read the code while it is being 
      executed to know where we have memory leaks. Thanks to that, we will be able to change the code and avoid them.
  * **Low frame rate:** When detecting that the frame rate is lower than we expected, we will use profiling technics know 
      where we could improve our code.
  * **Merge Conflict:** We will use branching so we can all work and change code without having conflicts.
  * **Hardware Damaged:** If someone of the team would have problems with his computer, he would work in the university 
      computers while waiting to have another new to work at home.

# **Software List**

Despite the fact that our main software will be Visual Studio to program, we will use more to communicate, edit sounds... here there is a list of them:

* **Github**: It will contain all the project and releases.
* **Trello**: Tool that helps us to organize
* **Google Drive & Forms**: Used by our manager to know the time each member works.
* **Tiled**: Core software to create maps and animations.
* **Photoshop**: To edit sprites/create new ones.
* **Audacity**: To edit fx/songs.
* **Discord**: Main tool to organize the hole team.
* **Draw.io**: It will be used to make UML.
* **Appveyor**: It will helps us while making a release.
* **SonarLint**: It will check our code in order to optimize it.
* **Valgrind**: It will look while executing the game for memory leaks.

# **Hardware List**

List of all hardware we use in order to run our project:

* CITM PC
* Xbox Controller
* Wacom Intuos Tablet
* Headphones/Speaker
* Phone

# External Code

We use three external libraries to help us to develop the game. These are SDL, STL and Brofiler.

# Code Style

List of rules for all the team in order to not have confusions while programing.

## Naming Conventions

* All names and comments must be written in English.
* All variables name must be clear and unique.

### Variables 

All variables must be written without capital letters:

` char gun;`

If a variable needs more than one name, it must be written like that:

`char red_gun;`

### Enums

All enums must be enum class

`enum class X {...};`

All enum names must be written like this:

`enum class PlayerState`

All items that are inside an enum classe must be written in capital letters

`enum class PlayerState {
     IDLE,
     LEFT,
     ...
};`

If an enum item need more than one name, it must be written with _

`LEFT_UP`

All enmu classs must have an item called NONE, NON... 

When creating a variable that its type is an enum class, the variable name must be the enum class name but written under the variables rules.

`player_state`


### Bools

All variables that are a bool, must have before their name is_, has_, can_ depending on the variable meaning.

`bool is_open = false;`

`bool can_write = false;`

`bool has_sword = false;`

### Functions and Methods 

All functions names must be written like that:

   * **One Name:** `void Stay();`
   * **More than one name:** `void StayDown();`

### Spacing

Always leave space between variables, it will be easier to read.

* **Never:** `Quad(x,y,w,h);`
* **Always:** `Quad(x, y, w, h);`

Always leave blank lines when changing a big block of lines that are related to.

         Animation anim;
         anim.speed = 10;
         anim.loops = 5;
         anim.has_loop = false;
         BLANK LINE
         if (...) {
         ...
         }

### Comments

Use comments when declaring a variable in order to make it easier to know for others what is that variable.

`int max_hp = 0; // the max number of hp that can have`

`int hp = 0; // the number of hp that has in that moment`

## Variables

When declaring a variable, initialze it:

* Int init to 0

`int number_coins = 0;`

* Float init to 0.0f

`float speed = 0.0f;`

* Pointers init to nullptr

`SDL_Texture texture = nullptr;`

* Enum class init to NONE

`PlayerState player_state = PlayerState::NONE;`

* Bool init to false

`bool has_hit = false;`

## Conditionals

Never put the information that contain an if in the same line that the condition.

* **Avoid:** `if (player_state == PlayerState::IDLE) current_animation = &idle;`
* **Use:** 

              if (player_state == PlayerState::IDLE) {
                   current_animation = &idle;
              }

Despite the fact that sometimes {} can be avoided, never do it.

* **Avoid:** 

              if (player_state == PlayerState::IDLE) 
                  current_animation = &idle;

* **Use:** 

              if (player_state == PlayerState::IDLE) {
                   current_animation = &idle;
              }

Ifs "{" will be always in the same line that the condition.

* **Avoid:** 

              if (player_state == PlayerState::IDLE) 
              {
                  current_animation = &idle;
              }

* **Use:** 

              if (player_state == PlayerState::IDLE) {
                   current_animation = &idle;
              }

# Code Architecture 

This UML is our main core code that will be extended. While developing the game, this UML will be changed for one specific for the entity sistem and another for the UI sistem.

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/TDD/app_uml.png?raw=true)

# Target Hardware


### Minimum Requirements

**Operating System:** Windows 10 x32

**Processor:** i3 2600 CPU 3.4GHz

**Video:** Integred

**Memory:** 128 MB RAM

**Storage:** 80 MB

### Recommended Requirements

**Operating System:** Windows 10 x64

**Processor:** i7 CPU @ 2.80GHz

**Video:** Gigabyte GeForce GT 730 2GB GDDR5

**Memory:** 2 GB RAM

**Storage:** 80 MB


# Performance Budgets

Game will be running at 60 fps.

# Branching Policy
The code will be divided into 5 branches that will always be open:

* The **UI** branch will be the one where everything related to it is programmed, due to the large amount of code it will entail.

* The **Art / Design** branch will be the one where new animations, tests of design and everything related to art will be tried and done.

* The **development** branch will be the one where all the new game updates will be placed. Every time we have a new feature ready to be added it will go to that branch.

* The **release** branch will be the one where the delivery version is prepared. This will be where the majority of QA testing will occur.

* Once the game version is considered optimal, the code will be passed to the **master branch** where the final delivery build will be made.

When new features have to be programmed, the branches will be created and deleted as necessary.
If the code in the master branch had a critical bug that would crash or severely affect the game, the hotfix branch would be created to fix the bug as soon as possible.

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/TDD/Git_Flow.png)

# Version List

This is what we will put in each different verison:

* **0.1:** Main Menu (without Options), Player Movement, Loop , Tutorial Map, 1 Hero 8D art , Business Model.
* **0.2:** Player Basic Attack, Menu Abilities, Lobby Map & Shop & Home, Basic Enemy Logic (Kill & Attack), Brofiler, Pause Menu.
* **0.3:** Attack anim, Colliders, UI Focus, Options menu.
* **0.4:** Tutorial, Tileset Q2, Enemies art, Dialog system, Inventory menu, Death anim,  Debug Screen, Camera.
* **0.5:** Shop Logic, Abilities, Input txt, Home Logic, Player Selection, 2 other Heroes.
  * **0.5.1:** Narrative until turotial Completed, Audio, Attack 2 other Heroes, In game UI, VS Presentation.
* **0.6:** Compass, Potions as drops, Slime, Save and Load, 3rd ability, Minimap, Loop Quest 2, Rooms quest 2, Purple frog.
* **0.7:** Cassio enemy, Blizzard, Venom attack added, Event system, Statick objects quest 2 added, Shop scroll, More than one object in shop.
* **0.8:** Quest 3 rooms with colliders and enemies, Exp bar, Loop quest 3, Bat enemy, Bomber enemy, Poison visual effects, Boss 2, Minimap Icons, First Phase Boss 3, Fire State, Water/Lava Animations, Shop items bought, Cutscenes Quest 2, Rupees explosion.
* **0.9:** Boss 3, All cutscenes, Menu congratulations, All enemies, Musics and fxs, Bosses health bars, Portal , Shortcut abilities.
* **1.0:** Barrels and Snowmans destruction anim, Progressive text display, New HUD, Movement arrows, VideoPlayer, 3D logo, Studio video, Initial game video, Map legend.

# Build Method Delivery
We will use Appveyor to automatically make the builds. Each build will be drafted in the development branch and the delivery build will be drafted in the master branch. The builds will be made when a big feature or features are added to the game or at the end of each sprint.

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/TDD/Appveyor_icon.png)
