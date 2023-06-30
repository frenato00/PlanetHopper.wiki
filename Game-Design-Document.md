# PlanetHopper Game Design Document

## Story
In a certain sunny day, Joe Weak went to for a walk with his trustworthy companion dog Salazar when, in an unexpected turn of events, a full fledged UFO abducts Salazar. Joe manages to use his grappling hook to grab onto the spaceship and follow the aliens into hyperspace. Will he be able to recover his beloved dog?

## Game Interface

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

![In Game](images/in-game.png)



## Character Abilities and Items
The character is able to quickly run and jump between platforms in a fast paced gameplay loop. His main items are the gun and the grappling hook. The gun can be fired to damage enemies in long range combat. Shots might be charged to deal more damage. The grappling hook can be a powerful mean of transport to complement the platforming. Depending on where the hook lands the player might slide to that place or use the cord to swing to their objective.

## Game World
The game mainly takes place in space, among planets and other celestial bodies. Each has their own gravity. Hoping from planet to planet, using every platform they can find along the way, the player has to chase the aliens' UFO before it can do a hyperjump and hook into it while it is charging said hyperjump.

## Game Level Design
In general, the level design and the placement of planets and enemies should encourage fast movement and good reaction times from the player. In some areas, simple puzzles might appear to shake things up and prevent the player from powering through the level. The game while having a linear structure should offer some branching paths in the levels, rewarding player exploration. Having multiple paths and a focus on improving the time to beat each level will provide replay value to the game.

### Tutorial
This level starts on Earth in the amusement park's shooting gallery. Unlike future levels, the player doesn't have movement control right away, instead controlling only the pistol's aim and learning this particular aspect of gameplay. After shooting some alien like targets, one of them turns out to be real, abducts Salazar and starts flying away. Joe picks up a plunger and the player understands that they can use the same on-screen target to aim both the plunger/hook and the gun, just has to use different triggers/buttons. The plunger can only hold for so long, so the player is dropped already in a space setting. After that the player just has to go across a simple, enemy free area where he will become familiarized with the movement, platforming and grappling mechanics. In the end, they reach the UFO again and connect the goal of reaching the UFO before the hyperjump happens with the end of a level.

### Final Boss
The UFO reaches a very technologic advanced looking area where it gets incorporated in a bigger shape, almost like a bigger version of itself. The boss looks giant in relation to Joe, so the player has to essentially climb up the big UFO swinging using the grapple, and performing some jumps until it reaches the top part of the ship, where the weak spot is located. Meanwhile several enemies spawn from the ship. With each hit the ship becomes more destroyed making the platforming harder for our hero. With the ship mostly wrecked the original UFO detaches from it, but turns out the UFO itself is damage and allows now the player to swing from it. This triggers a final phase of the fight, where the player has to do some tricky swing movements to avoid bullets from the UFO while hitting it with shots of their own, until the final victory.

## Game Engine
The game is made with [Unity](https://unity.com/pt).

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

## Resource Plan

### Budget
None :). But we have an extensive team of developers, 3D modelers and sound designers. And we can use some great free software.

### Schedule
Development [plan and deadlines](https://docs.google.com/spreadsheets/d/e/2PACX-1vSMJAsmIAwxvlELT8NUoWbcY-_atmDDLwGqDyjq3jhY8CtM6ONdmkhuN--M42K79txSe5JRd8a-aKQZ/pubhtml?gid=210863134&single=true)
