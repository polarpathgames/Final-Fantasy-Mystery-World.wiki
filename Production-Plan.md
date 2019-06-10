# General Calendar of work
For the preproduction of the Project, we have 2 weeks until the Concept Discovery presentation.
For the production of Final Fantasy Mystery World, we have 12 weeks until the Gold Release. 7 weeks doing the Vertical Slice, 3 weeks developing the Alpha delivery and 2 weeks giving the ultimate tweaks for the Gold. 

This 4 big releases are going to be our main Milestones:

- Concept Discovery (11th March)
For the preproduction phase we are preparing all the documents needed to start the production phase. All these documents are posted in this [wiki](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki#index), you can look out anything about the Project in it. Also we will need to create a presentation for the investor/publisher that we are going to meet on March 11. The objective is clear, cautivate and persuade the publisher to believe in our Project.

- Vertical Slice (26th April)
This is the first milestone, the goal is clear, show the core mechanics and game pillars of our game to the investor. So he can see that the game works and will sell. Our vertical slide is expected to be a map where there's a character who can move around and attack with different abilities an static enemy. Also a minimum UI is required to understand that the player can level up and has some stats. Gamepad support and save/load functions are also required. In terms of art, sfx and music are needed.

- Alpha (20th May)
For this delivery the game should be fully playable. There's a character selection with 3 different characters , with different stats and abilities between them, a lobby with the players house and shop, 3 different quests that are related with a history and all the different enemies with pathfinding.

- Gold (3rd June)
The last milestone, no extra content is done. So this one is used to improve some sprites, balancing the game and fix some bugs.

Every version is explained in [here](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Tech-Design-Document#version-list).
So the calendar will be the following:

![Calendar March](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/develop/docs/wiki/Project_Plan/CALENDAR_MARCH.PNG)
![Calendar April](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/develop/docs/wiki/Project_Plan/CALENDAR_APRIL.PNG)
![Calendar May](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/develop/docs/wiki/Project_Plan/CALENDAR_MAY.PNG)

## Sprints
Sprints are going to last one week due to the intense calendar. Each Sprint is going to have clear **objectives** that will help us mantaining a clear view of the Project. All sprints are going to start on Mondays.

In order to keep track of the tasks, we will use Trello because it's simple and everyone has worked with it before. The structure will be: _To Do_, _Not Valid_, _Doing_, _Check_, _Checking_ and _Done_ lists. 

_Not Valid_ and _Checking_ lists are going to be managed by the QA. All questions related to QA, inlcuding Build planning, are going to be explained on the [QA section](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/QA-Plan).

Apart from Trello, we will use Discord in order to do some Q&A on different channels, both text and voice.

Every Sunday at 20:00 the Manager and the Lead will have a talk to prepare the next Sprint.

## Postmortems
### Sping
Face-to-Face meetings with the whole group will take place every Wednesday from 12:00 to 15:00. These meetings are going to help the group improve our working methods, in order to do that, last week's objectives will be reviewed, analysed and evaluated. Also, as Wednesday takes place in the middle of the Sprint, we are going to talk with the group if any member has any trouble understanding the tasks that he/she has to carry out.

### Release
After each big release: Vertical Slice, Alpha and Gold; the team is going to have a face-to-face meeting in order to reconsider what went well and what went wrong during the development of the release aforementioned.

# Risks & Contingency Plan
Here we are going to clarify some risks that we could have during the Project relating to management. Techical risks are going to be explained in the [TDD section](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/wiki/Tech-Design-Document).

|RISK		   |PROBABILITY|IMPACT|SOLUTION|
|---               |---        |---   |---     |
|A member doesn't work|LOW|LOW|	The team leader will have a talk with the member|
|A member drops out|LOW|HIGH|Immediate reunion with all the members and divide the tasks, if it's too much, some objectives will have to be cancelled or changed|
|A member gets sick|MEDIUM|MEDIUM|The tasks will be distributed to the rest of the team during the absence if the member is incapable of working|
|Sprint objectives not completed|LOW|MEDIUM|If something can't be archieved, it should be said as early as possible. Then if the problem is time, the same member should finish the task next week. If the problem is knowledge, the other members should help him or do it for him/her|
|Milestone objectives not completed|LOW|HIGH|Every member will stop doing their tasks and work together in order to fulfill that objective|
|The story is too long|MEDIUM|MEDIUM|Make it shorter|
|The cinematics can't be done|HIGH|MEDIUM|Make it only text|

# Gantt Chart

We have created a Gantt Chart in order to visualize better our plan in the present and especially, in the future.

![Gantt Chart](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/develop/docs/wiki/Project_Plan/GANTT_CHART.png)

Also, if we find any problem during the production of the game, [here](https://docs.google.com/spreadsheets/d/1JG-jPluktJ3aqkwyvPqYpy2YZi8Lc5hXh6TbvURnBzY/edit?usp=sharing) we have the excel ready to be changed.

# Log of Sprints

Here we will add a little resume of every Sprint, including the Postmortems. 
Postmortems are going to be explained in : What went well. What went wrong. What can be done better.

## Sprint 1: 25/2/2019

+ Duration: 1 week

+ Resume: Start the documentation for the concept discovery.

+ Postmortem: Do the base code. GDD was bad distributed. Distribute GDD.

## Sprint 2: 4/2/2019

+ Duration: 1 week

+ Resume: Finish the documentation for the concept discovery. And do the CD presentation.

+ Postmortem: Advance on the code. Work on the day of delivery. Organize better the expiration date of tasks.

## Concept Discovery 11/2/2019

+ Duration: 2 weeks

+ Resume: Documentation for the project, preproduction phase.

+ Postmortem: Team collab and interations. Bad communication pre-delivery. Give visualization of what we have done to the team, do another meeting on weekends.

## Sprint 3: Version 0.1 11/03/2019

+ Duration: 1.5 weeks

+ Resume: Main Menu (without Options), Player Movement, Loop , Tutorial Map, 1 Hero 8D art , Business Model.

+ Postmortem: Keep calm and have good vibes. Trello no updating and bad communication tracking tasks. Set reminders and stablish task priorities.

## Sprint 4: Version 0.2 20/03/2019

+ Duration: 0.5 week

+ Resume: Player Basic Attack, Menu Abilities, Lobby Map & Shop & Home, Basic Enemy Logic (Kill & Attack), Brofiler, Pause Menu.

+ Postmortem: The game advanced a lot in functionalities. Not many researches have advanced. Rethink next week's backlogs due to researches.

## Sprint 5: Version 0.3 25/03/2019

+ Duration: 1 week

+ Resume: Attack anim, Colliders, UI Focus, Options menu.

+ Postmortem: The team did what we prevented with the researches. Code is not optimized. We need to do a stabilization phase.

## Sprint 6: Version 0.4 1/04/2019

+ Duration: 1 week

+ Resume: Tutorial, Tileset Q2, Enemies art, Dialog system, Inventory menu, Death anim, Debug Screen, Camera.

+ Postmortem: Stabilization phase needed. Communication & Main objectives. Clarify Main Objectives.

## Sprint 7: Version 0.5 8/04/2019

+ Duration: 2 weeks

+ Resume: Shop Logic, Abilities, Input txt, Home Logic, Player Selection, 2 other Heroes.
Narrative until turotial Completed, Audio, Attack 2 other Heroes, In game UI, VS Presentation.

+ Postmortem: We delivered what we agreed. Too much polish & Menus unnecessary, also we are behind in art. First focuse on mechanics and art, then polish.

## Vertical Slice 26/4/2019

+ Duration: 9 weeks

+ Resume: Basic mechanics and maps for the game.

+ Postmortem: Pre-delivery the team was cohesive. Code isn't cohesive as we thought. Coding should be more reviewed from now on.

## Sprint 8: Version 0.6 22/04/2019

+ Duration: 1 week

+ Resume: Compass, Potions as drops, Slime, Save and Load, 3rd ability, Minimap, Loop Quest 2, Rooms quest 2, Purple frog.

+ Postmortem: Everyone worked equally. Not delivered on time. Should make more pressure just to deliver on time.

## Sprint 9: Version 0.7 29/04/2019

+ Duration: 2 weeks

+ Resume: Cassio enemy, Blizzard, Venom attack added, Event system, Statick objects quest 2 added, Shop scroll, More than one object in shop.

+ Postmortem: 2nd artist can do enemy art, More polish is needed, 2nd artist should do more enemies in the future.

## Sprint 10: Version 0.8 10/05/2019

+ Duration: 1 week

+ Resume: Quest 3 rooms with colliders and enemies, Exp bar, Loop quest 3, Bat enemy, Bomber enemy, Poison visual effects, Boss 2, Minimap Icons, First Phase Boss 3, Fire State, Water/Lava Animations, Shop items bought, Cutscenes Quest 2, Rupees explosion

+ Postmortem: We have advanced a lot, Last sprint has to be more defined, Reunion to define 0.9 sprint.

## Sprint 11: Version 0.9 17/05/2019

+ Duration: 0.5 week

+ Resume: Boss 3, All cutscenes, Menu congratulations, All enemies, Musics and fxs, Bosses health bars, Portal , Shortcut abilities.

+ Postmortem: We had a good planification, A lot has been done quickly in a few days, Try to think more in the future.

## Alpha 26/4/2019

+ Duration: 3 weeks

+ Resume: Game finished but needed polish.

+ Postmortem: Everything we wanted was delivered. We didn't test the game in class before the delivery. Reserve class before presentation.

## Sprint 12: Version 1.0 27/05/2019

+ Duration: 2 weeks

+ Resume: Barrels and Snowmans destruction anim, Progressive text display, New HUD, Movement arrows, VideoPlayer, 3D logo, Studio video, Initial game video, Map legend.

+ Postmortem: Minimum requirements were finished at the beginning of the sprint. Team was relaxed and didn't work too much. Lead should demand more from the team.

## Gold 26/4/2019

+ Duration: 3 weeks

+ Resume: Game totally finished.

+ Postmortem: .

# Log of average estimation deviation
In order to keep track of the estimated and real time for each task, we will answer a Google Forms after every task.

Here is the [form](https://goo.gl/forms/rVsPjDfjl9AyXbQi2) linked.
And here is the [excel](https://drive.google.com/file/d/1yZLzqMmm-7JxRLgJRdfqC6KXB68-BT_y/view?usp=sharing) completed.