---
layout: page
title: Starship Crusaders (In Development)
permalink: /masters_programming/starship_crusaders/
description: ​A 3D Starfox inspired "on rails shooter" in development in Unity. Piloting a spaceship performing a variety of features such as shooting, dodging, and barrel rolling!
img: assets/img/starship_crusaders.png
category: unity
---

Title: Starship Crusader


<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/starship_crusaders.png" title="image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

---

Title: Starship Crusaders (beta)

*Game is playable below, as it is actively in beta will continue receiving additional updates, debugging, and polish in the future*

### Programming Systems:

- Level Scrolling: Per the nature of an on rails shooter the player is limited to the movement within a "box" of the cameras view. The level is moving towards the player simulating the idea that the player is moving forward but preserving the classic StarFox feel.

- Health: The player is expected to dodge a variety of objects while making it through a level if not they take damage that will eventually destroy their ship.
- Health HUDS: Additionally, the player and other enemies such as the boss will have their health accurately updated and displayed during the various game states.

- Player Movement: The player is empowered with a multitude of abiliites for movement not just the expected X and Y + diagonal movement. Additionally, including the tilting of their ship to dodge and squeeze through terrain and additional for quick movement they can perform a fast barrel roll to quickly evade. 

- Projectiles: Projectiles fired by the ship come out of a pre determined weapon points that fire shots that can destroy some game objects and eventually will disappear after a pre determined amount of time. They will travel wherever the reticle was aimed at when firing was commenced.

- Targeting Reticle: The reticle moves independently from the player ships movement. The reticle determines where projectiles will travel towards once fired.

- Game State Manager: A script that handles the different gameplay states including victory, defeat, the scrolling level, boss fight, etc.

- Boss encounter/transition: When a player completes the scrolling portion of the level a boss fight will be loaded in and have accurate mid fight transitions that change the dynamic of the fight.

- Score: Using a various amount of scripts including scoremanager, scorehud, scorelistener, the player is able to accurately keep track of in real time their actions in the game which coincide with different scores.

- Turret logic: The turret is able to accurately aim at the player while keeping account of the scrolling level it is anchored to.

- Enemy formations/paths: Enemies are able to travel in set paths in predetermied formations using built out tools. 

### Enemy Systems
The enemy systems inherent from the base Enemy.cs script core behaviors while each enemy type listed below expands upon the base behaviors with their unique parameters, behaviors. Enemies have the ability to deal damage, receive damage, move (except for turret) and have their own unqiue behaviors.

Enemies are able to spawn in formations with multiple patrol like formations featuring a different number and types of enemies.

### Gameplay loop
The user loads into a level and proceeds down an "on rails" experience surviving different terrarin and enemies that they will have to navigate and defeat. Once the on rails portion of the level is complete the player will have to face a boss fight. The player will have to utilize the skills they've honed up to that point to fight the boss and once the fight is complete the player has finished the level.

### Enemy Types

Within the game there are currently 3 seperate enemies: 

- scouts (fast moving side to side enemies), 

- heavies (slow, beefier enemies that follow the players position)

- turrets are stationary enemies that periodically shoot at the player within their given range.

- Boss enemy (Dreadnought): Has different glowing weak points that allow you to deal damage to the boss, which is visualized by the health bar at the top of the screen including its health bar. Once the boss drops to 50% health, phase 2 begins where different weakpoints (eyes) open up. Once boss is defeated animations play and the level is complete.

### Inheritance

Each seperate enemy script inherits from the base enemy.cs script base behaviors. The unique enemy scripts can then override these methods with their unique behaviors and structured enemy data.

---

### Player Feedback

Players had overall positive feedback regarding broadly game feel, noting how it was intuitive and easy to understand. Some notable feedback was around the placement, difficulty and readability around the turret enemy and struggling to know when it is looking at the player and firing a projectile.  

Players seemed optimistic about the possibilities behind tilting the ship and barrel rolling.

Although players noted being familiar with the genre there were still aspects of the game that were both new and unique to them personally.

Question: Some features they wished were in the game:
- Answer: Brighter or more distinction for turret bullet design
- Answer: Maybe different turret types: gatling turrets, missile turrets, etc.
- Answer: A leaderboard for fastest clear times or high scores could be neat

Additional, notable feedback from the question: "Is there anything else you would like to share about your experience playing Starship Crusaders that wasn't covered by the questions above?"

- Answer: I don't usually play games but this game was easy to figure out and self explanatory in its end objective.

---

### My perspective on the feedback:

Initial playtesting was conducted with two participants to evaluate the core gameplay mechanics, controls, level, and overall player experience in Starship Crusaders. Feedback was generally positive, with both testers highlighting the responsive spaceship movement, intuitive gameplay objectives, and smooth transition into the boss encounter.

Several opportunities for improvement were also identified. The most notable feedback involved turret and projectile visibility, as some enemy attacks were difficult to recognize and avoid. Testers also suggested introducing additional enemy and turret types to create more varied combat encounters. Other recommendations included refining the difficulty curve, adjusting boss encounter positioning, and potentially adding features such as a boost mechanic and leaderboard.

Based on these findings, my future development will focus on improving combat readability, adding more enemy variety, and balancing enemy difficulty. These adjustments from feedback will aim to adjust the difficulty, readability, and intuitiveness of the new player experience. While adding more content overall.

---

### Addressing feedback

For my final polish submission I had previously identified various core pillars of feedback in order to address. 

- Turret readability difficulty
    Turrets have been addressed to be far more visble with their overall design and projectile being changed to be more reflective of when they are firing and where the projectile is and reducing it's ability to precisely track the players location.

- Map/enemy redesign
    Added far more variance to the overall level and enemy design, including additional lighting to the enemies to identify them from farther away and adding visual flare to the level.

    Enemies such as "Scout" and "Heavy" have had their designs completely overhauled with Heavy additionally becoming completely grounded and much larger to seperate their behavior.

- Added a new projectile.
    By using right click on mouse or left click on controller the player fires a stronger but slower moving projectile to help with higher hp enemies.

- By increasing the readability of turrets and changing the level layout, I have added incentives to using the dodge/roll mechanic.

- Added some basic keybind ui in the bottom right hand corner to aid players in identifying the tools available to them during gameplay.

- Added music and sound effects to aid in readability of when the player is performing an action, when the game is playing, and when enemies have shot a projectile.

---

### Technical Reflection

1. My game is called "Starship Crusaders" a Sci-FI on rail shooter inspired by StarFox. 

2. The player moves on the X and Y axis while the world/level is pulled towards the player on the z axis (using the LevelScroller) creating the signature on rails shooter feel. 

3. The players movement is seperate from aiming the reticle as they are controlled seperately. 

4. The player has a box collider covering their game object with the player tag and layer. The game will be notified if the player encounters an object (obstacle,enemy projectile,enemy) with a damage volume. When this happens the players health index script will go down by 1 until no health remains defeating the player. The project uses C# classes to seperate functions by scripts. Encapsulation is used to protect variables and provide others to other scripts when needed. 

5. Inheritance can be shown through the Enemy class since all the other enemies can inherent shared behavior from that class while building out unqiue behavior from their own scripts. Polymorphism allows the different enemy types to be treated as instances of the same base class. 

6. One example of an interface is IDamageable since instead of requiring a projectile to know the specific class of every object it hits, it can check whether the object handles IDamageable.

7. Delegates and events are used in the gameplay events and user interface. When an enemy is destroyed the game will reaise a score related event. The HUD can read from that event and update the UI for the score.

8. The way arrays, lists are used is through EnemyPathFollower and the formation logic as we are adding enemies to a modular tool for their formations and routes.

9. The boss and its weakpoints are managed through the BossController, the controller contains the boss health, max health, and weak points. Weak points allow the player to hurt the boss up to 50% HP and then the boss converts to fight 2 where the weakpoints change location. The GameStateManager also helps the game transition to the boss fight once the player goes through the boss gate at the end of the scrolling portion of the level.

10. The GameStateManager uses an enumerated GameState to represent different stages of gameplay. The state handles the scrolling portion of the level, boss, victory, defeat, and results. The manager takes into account the gameplay root, scrolling level, boss, and results to do this. These references allow the manager to control which groups of objects are active during different stages of gameplay. The OnGameStateChanged event allows other systems to respond to transitions without requiring the manager to directly control every component.

11. One expansion/student authored change made was the implementation of a secondary fire. This allows the player more agency in combat with choosing to use their faster primary fire vs their second more powerful but slower fire. This also aids in dealing with enemies that are multi-hit or larger health enemies.

12. The reason I chose this change was to give players more tools to engage with the game and to set up in the future more interesting ways that ability can function. (I.e. maybe the larger projectile could be a rocket that can break certain terrarin or defeat a certain kind of enemy/armour)

13. I controlled the scope of the change by balancing the new ability by giving the player a reason to use the other fire. The primary fire is still more damage per a second (dps) but the second fire is still more damage in a singular shot. The fact it shoots slower greatly limits the ability compared to its counter part but still leaves room for it to have a function within the game.

14. I implemented the change by following the same framework we created the first projectile. Including the secondary shot within the projectile script, giving it a unqiue look and prefab, giving it the playerprojectile tag and ensuring it behaved consistently and within expectations with all game objects.

15. The 2 playtesters feedback I received did impact what I chose to change with my polished version of the game. As a developer I knew I had a few items of priority when adding new changes to the game. Watching the playtesters play this was one item of importance that occured in my mind as something that would be an exciting and necessary addition to gameplay.

16. One technical problem that arose was the implementation of the turret enemy. During my initial implementation and playtesting this enemy caused a few issues. When first developing I had written the aiming portion of the turret script to track the players location and forgetting that the player was not moving on the z axis. I eventually realized this and remediated but it made for a reminder of what I need to consider when developing features is the foundational structure to the game. One of my playtesters also struggled greatly with this enemy that I personally thought was underwhelming which made be put myself in their position and did many renditions of what I could change to it to make it more player friendly. That's when I ultimately added the new design, projectile, and sfx to help.

17. What I learned from this project was great foundational knowledge for game programming. Before joining this program I had made my own games and had not been as mindful with the building out of tools and managers in the same way as this project has shown me. I'm hoping to build on this knowledge going into next semester.

18. One thing I would improve or redesign going forward is I would add a new system for items where the player could pick up upgrades or temporary buffs to help them through a stage. (i.e. shield, health, special ammo, invincibility)
Additionally, I would improve my current levels and make more dynamic by having a various environments including snaking corridors and open spaces.



---

### Controls

- MnK
- Movement: W,A,S,D
- Aim: Mouse
- Roll:Q,E
- Barrel Roll: Double Tap Roll Buttons
- Primary Shot: Mouse1
- Secondary Shot: Mouse2

- Controller
- Movement: Left stick
- Aim: Right Stick
- Roll: L/R Bumpers
- Barrel Roll: Double Tap Roll Buttons
- Primary Shot: RT
- Secondary Shot: LT


---


### Playable below
<iframe frameborder="0" src="https://itch.io/embed-upload/21564266?color=333333" allowfullscreen="" width="1080" height="820"><a href="https://keiserdev.itch.io/starshipcruiser">Play Starship Crusader on itch.io</a></iframe>


---


### Github Repo
[Github Link](https://github.com/ckeiser2/StarshipCrusader)
