# PlanetHopper Game Design Document

## Story
In a certain sunny day, Joe Weak went to for a walk with his trustworthy companion dog Salazar when, in an unexpected turn of events, a full fledged UFO abducts Salazar. Joe manages to use his grappling hook to grab onto the spaceship and follow the aliens into hyperspace. Will he be able to recover his beloved dog?

## Game Interface

In this section we will describe the different UI elements that appear in the game and how they are used.

### Main menu

The main menu consists of a 3d environment with buttons that can be shot at to select and start the desired level.
Levels are unlocked as the player progresses through the game.

![Menu](images/menu.png)

The player must use the following commands to be able to use the menu appropriately:
- **Left-Mouse Click**: Shoot the gun
- **Move Mouse**: Move the camera to aim at the buttons and see the menu buttons and prompts.

The menu can be divided into two main components:
- **Menu Selector**: On the left, there is the menu selector where the user can shoot at the buttons and select the level they want to play. The level can appear with a grey coloring when the level is locked to play.
- **Level Information**: This component in the left says the current statistics of the player like most enemies killed at a session, most medals collected and best time scored. There is also a button to shoot and play the selected level.


### In Game

The game is played from the first person perspective and, as such, the predominant UI element is the crosshair used to aim both the weapon and the grappling hook. The player's health is displayed on the top left and stats of collected coins and elapsed time on the top right.

![In Game](images/InGame.png)

Let's now describe the different UI elements in more detail:
- **Hearts**: The player's health is represented by hearts. The player starts with 3 hearts and can lose them by taking damage from enemies. The player can recover health by collecting hearts that are scattered throughout the levels.
- **Coins**: The player can collect coins that are scattered throughout the levels. These, for now, can only be used as a metric of how well the player is doing at a level in terms of collectibles.
- **Time**: The player can see the elapsed time since the start of the level. This is used to compare the player's performance with previous attempts at the same level.
- **Compass**: The compass is used to indicate the direction of the UFO. This is useful to help the player navigate the level and find the UFO. This helps to give the player a sense of direction and a goal to follow.
- **Crosshair**: The crosshair is used to aim both the weapon and the grappling hook. It is also used to indicate the distance to the object that is being aimed at. The crosshair is also used to indicate the state of the grappling hook.
- **Grappling Hook**: The grappling hook is used to swing from platform to platform. It is the pistol in the right.
- **Gun**: The gun is used to shoot at enemies. It is the pistol in the left.
- **Dialog Box**: The dialog box appears at certain moments in the game to give the player some information about the game. It is used to give the player some context about the story and to give some tips about the game mechanics. To pass to the next dialog box, the player must press *E*.

### Pause Menu
When the player is in the middle of a level, they can press *Esc* or *P* to pause the game. This will bring up the pause menu.

![Pause Menu](images/pause_menu.png)

They can cruise through the menu with the mouse and select the desired option by clicking on it. The options are:
- **Resume**: This option will resume the game.
- **Main Menu**: This option will take the player back to the main menu.
- **Quit**: This option will quit the game.

They can also use the volume slider to change the master volume of the game. This will be maintained between sessions.

### Win Screen
When the player finishes a level, they will be presented with a win screen. This screen will show the player's performance in the level and will give them the option to play the next level or to go back to the main menu.


![Win Screen](images/win_screen.png)

Here is a description of the different UI elements in the win screen:
- **Time**: The time it took the player to finish the level.
- **Coins**: The number of coins the player collected in the level.
- **Enemies Killed**: The number of enemies the player killed in the level.
- **Main Menu**: This button will take the player back to the main menu.
- **Quit**: This button will quit the game.
- **Next Level**: This button will take the player to the next level. It will not appear if there is any level after the current one.


## Character Abilities and Items
The character is able to quickly run, jump and double jump, crouch, and dash, moving between platforms in a fast paced gameplay loop. His main items are the gun and the grappling hook. The gun can be fired to damage enemies in long range combat. The grappling hook can be a powerful means of transport to complement the platforming and also resets the double jump. Depending on where the hook lands the player might slide to that place or pull the cord to be launched to their objective.

## Game World
The game mainly takes place in space, among planets and other celestial bodies. Each has their own gravity. Hoping from planet to planet, using every platform they can find along the way, the player has to find the aliens' spaceship and hook into it to hyperjump to the next level, all the while defeating the many enemies scattered around the level.

## Game Level Design
In general, the level design and the placement of planets and enemies should encourage fast movement and good reaction times from the player. In some areas, simple challenges might appear to shake things up and prevent the player from powering through the level. The game while having a linear structure rewards some level exploration. Having multiple paths and a focus on improving the time to beat each level, will provide replay value to the game.

### Tutorial
After Joe's dog is taken, and Joe hooks onto the mothership to follow them, his grappling hook disconnects from the alien mothership, leaving him on a planet by himself. Here, an unfamiliar voice walks the player through the basic fundamentals of movement, gravity, shooting, and grappling. To progress the level the player will become familiar with these concepts, as to reach the nearest planet a combination of the grappling hook as well as momentum generated from moving is necessary. There are enemies in this next planet, where the player will need to shoot their gun to eliminate them. Here they will also learn about different collectibles and checkpoints. In order to finish the level by reaching the alien ship, the player must make use of all this knowledge, which guarantees they will be prepared to tackle the rest of the game. 

### Second Level
In this intermediate level, the player will have to traverse an asteroid field without running out of oxygen. To ensure this is possible, there are oxygen tanks placed throughout the asteroid field. This asteroids also encourage moving with only the grapple hook and momentum, in a no-gravity zone. After reaching the next planet and dealing with a couple of enemies the player should encounter a checkpoint. To finally reach the mothership and complete the level, the player will climb a dangerous tunnel filled with enemies, where gravity is working against them.

### Final Boss
Joe Weak finally reached his nemesis, the alien who kidnapped his dog and wants his dog back at any cost. He reaches a circle of 6 planets and behold that in the middle of them, there is a giant alien with a pair of guns. However, the player will notice he has some kind of yellow transparent sphere around him. He must determine what it his, how to disable it and defeat his enemy and its minions while moving around the six planets using the asteroids between them and avoiding all the threats that are thrown at him. 

This was a mere description of the level and the boss fight in order to not contain spoilers for our readers. Now, we will discuss it more in depth and beware of **spoilers**.

<details>
<summary> <b>Click here for details about the boss battle </b> </summary>

The boss battle is divided into two main phases, the shield phase and the combat phase.

### Shield Phase
This is the start phase of the boss. The player starts behind one of the planets without vision of the boss and the compass guides the player towards him. When the player sees the boss, he will see a giant alien in the middle of th 6 planets with a yellow sphere and 4 yellow rays thats connect the boss to 4 of the planets. In case the player cannot assume that the yellow sphere is the shield and the rays are generating its power, there is a dialog box that appears and says that the player must destroy the rays to disable the shield. The player must then shoot at the generators in each planet to disable the shield.

This forces the player to go from planet to planet and seek these generators and shoot at them, while avoiding boss attacks and minions. The player must also be careful to not fall into the void between the planets. The player can also use the asteroids between the planets to move around and avoid the boss attacks. The player can also use the grappling hook to move around the planets and asteroids.

### Combat Phase
When the player destroys all 4 shield generators, the boss' shield will be disabled. At this moment the boss is susceptible to damage and the player must shoot at him. When he reaches a life threshold, he will enable its shield again and will prepare his *Death Ray*. This attack generates energy for the boss, aims at the planet the player is at the moment and will destroy it after 8 seconds taking its atmosphere with it. This makes the player move around the planets and not stick in one and shoot at the boss. Even if the player cannot assume this, a dialog box will appear and say that the player must move around the planets to avoid the *Death Ray*.

He will repeat this process until a planet is left and, after some testing, is possible to move between two non adjacent planets. When the player destroys the boss, the level ends and a win screen appears.

![Boss Fight](images/boss1.png)
![Boss Fight](images/boss2.png)

</details>

## Game Engine
The game is made with [Unity](https://unity.com/pt).

![Unity](images/Unity.png)

Unity is one of the most famous Game Engines available to the public. It is a very powerful tool that allows us to create a game with a lot of features in a short amount of time. It also has a lot of documentation and tutorials online, which makes it easier to learn and use.

As a team, we already have some experience with Unity since the development of the our last 2D game.

With this in mind and the fact we did not have much time to develop the game, the choice of Unity was the most logical one.

## Art Assets
In [this page](https://github.com/frenato00/PlanetHopper/wiki/Art-Assets), we disclose the needed art assets for our game.

## Concept Art
Some samples of models and art to be used in the game:
### Salazar
![](https://cdn.discordapp.com/attachments/1073204183454453820/1097875328640225471/image.png)

![](https://cdn.discordapp.com/attachments/1073204183454453820/1097875329089011752/image.png)

![](https://cdn.discordapp.com/attachments/1073204183454453820/1097875329428770837/image.png)

### Alien Enemy

![](images/alienEnemyCloseUp.png)

### Alien Boss

![](images/bossCloseUp.png)

## Resource Plan

### Budget
None :). But we have an extensive team of developers, 3D modelers and sound designers. And we can use some great free software.

### Schedule
Development [plan and deadlines](https://docs.google.com/spreadsheets/d/e/2PACX-1vSMJAsmIAwxvlELT8NUoWbcY-_atmDDLwGqDyjq3jhY8CtM6ONdmkhuN--M42K79txSe5JRd8a-aKQZ/pubhtml?gid=210863134&single=true)
