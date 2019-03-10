# Workflows used during pre-production, alpha and beta

## Bug fixing workflow
![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/workflow.jpg)

## Quality Testing workflow
![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/quality_testing_diagram.jpg)

## Weekly QA workflow
![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/weekly_process.jpg)

# Software to be used
We will use Github Issues, the integrated tool of Github. It’s the best option to choose because of the easy and intuitive use. Also fits perfectly with the team size and project that we are doing. 

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/github_issues.jpg)

To report a bug case we will use a template that will be displayed when the new issue button is clicked. Then you can assign who has to fix the bug, put different labels, and the milestone which phase the project is currently on.

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/issues.png)

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/issue_bug_report.png)

# Milestone delivery protocol
A week before the milestone delivery there will be a Quality Test made by people outside the team. Only additions strictly necessary for the correct functioning of the game will be added in the milestone in which the project is currently on. All insubstantial improvements will be discarded to avoid possible major bugs.

Two days before the delivery date, the game should be ready for delivery. In those last two days, the team will enter in the Stabilization Phase, there won't be new elements added to the game and QA tests will be carried out to polish the final build as much as possible. Each time a substantial amount of bugs are fixed a new build will be made.

When the game is in alpha or beta phases the QA sessions will be performed by 4 members instead of 2. Each bug fixed will pass one extra examination by the lead, so first the QA manager will verify that the bug has been fixed correctly and then the lead will do the same process.

Each build will have a template that includes:

**Added:** for new features

**Changed:** for changes in existing functionality

**Removed:** for now removed features

**Fixed:** for any bug fixes

Using the template will be useful to keep on track how the game evolves.

# Bug properties

**Summary of the bug:** A resume of the bug behavior.

**Type:** Which part of the project belongs to (Audio, UI, Enemies, Player,...).

**Steps to reproduce the behavior:** All the process to reproduce the bug explaining all the actions with detail.

**Expected behavior:** What really should happen in the game. 

**Actual behavior:** What actually happens.

**Build:** Current version of the game.

**Date:** Which day the bug is submitted.

**Additional comments:** Extra comments that the QA manager should know.

## Labels
![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/bug_tags.png)

**A Blocker:** This bug prevents player from progression during gameplay (crash, hang, blocked elements)

**B Critical:** Issue has big impact on gameplay even though progression is still possible (missing textures,...)

**Bloqued:** This bug interrupts the good use of some program related to the code of the game

**C Major:** Has low impact on gameplay and doesn’t prevent player from progression but still can cause confusion

**Cannot reproduce:** The bug can not be reproduced

**D Minor:** Small bug with no impact on gameplay, but still can be spotted and frustrating player

**Duplicate:** This bug already exists

**E Cosmetic:** Commonly connected to level design or graphics (texture errors, misplaced textures)

**Fixed:** The bug has been resolved

**Fixing:** The bug is being fixed

**Help wanted:** Extra attention is needed

**Priority:** This bug needs to be solved with more immediacy than the rest

**Won't fix:** The bug works how it should, or it's acceptable

## Other
![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/other_tags.png)

**Assignees:** Who in the team will fix the bug.

**Milestones:** In which external milestone is the project.

The project tag won't be used because there's just one project currently going on.

# Protocol for Quality Testing
The tests will be carried out by people outside the team. They will be chosen by agreement between the team. The objective of the tests is to find which parts of the gameplay work and are fun and which parts do not work and maybe they should be modified or removed from the game.

The test will normally be performed the week before a milestone delivery. Depending on the disponibility of the testers a specific date and time will be set to perform the test.

The session will be developed as follows:

- Presentation (1 min)

- Pre play questions (5 min)

- Playtesting (10 min)

- Post play questions (5 min)

- Give thanks (1 min)

Once the tests were over, a team meeting will be held to discuss possible changes in the game, and finally a new build will be made with the new version of the game.

## QA test
QA test will be done at the end of the weekly sprints or when it's introduced a big enhancement in the game. The day after doing a build a couple team members and the QA manager will do the QA session.  When the session is over, the bugs will be organized and assigned to different members of the team and they will resolve the errors during the next sprint.

![](https://github.com/polarpathgames/Final-Fantasy-Mystery-World/blob/master/docs/wiki/QA/QA_Schedule.jpg)

## Bug submitting
The bugs will be submitted during every week in a specific branch for the bugs from that week. When that sprint is over the QA and Code responsibles will make sure the fixed bugs are applied in the master branch.