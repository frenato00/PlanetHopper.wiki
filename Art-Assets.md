In the following points, we will disclose the necessary art assets and a brief description of these, sorted by area.

# Graphical requirements
The following are the graphical needs of our game

## 3D Models
These are the needed 3D Models for our game:
- **Grappling hook**: This grappling hook will have the form of a plunger and will be equipped in the right hand of the playable character. It can be in the form of a simple plunger or have a more toyish perception. The idea is that, when the player wants to use the grappling hook, the plunger will be launched, and a rope will follow it. It either has the hand holding the plunger or just a floating plunger. We would like to have a form of this plunger glued to a surface so that we could use it to show where the grappling hook is stuck.
- **Grappling hook rope**: Something that can be used as a line to simulate the line of the grappling hook.
- **Toy Gun**: This gun will have the form of a toyish version of either a Beretta, a Colt, an M15, or a Glock. This gun can either be held by a hand or not and it will need to have an animation whether the weapon is triggering or not (the finger can press the trigger for example)
- **Enemy Alien Grounded**: An alien enemy grounded in a surface. It does not need any animation for movement, but must at least have a death animation. Some ideas for the alien: "Green glob standing in a toyish turret" or "Red alien-like in the 90's movies"
- **Enemy Alien UFO**: An alien enemy that will be riding an OVNI and will be floating in space. The alien itself must follow the other alien design when it comes to color and form but the spaceship must be like the [90's OVNI design](https://img.freepik.com/vetores-gratis/bonito-alienigena-voando-com-nave-espacial-ufo-cartoon-conceito-de-icone-de-tecnologia-de-ciencia-isolado-estilo-flat-cartoon_138676-2203.jpg?w=2000). We would like to have a weapon in the front of the OVNI.
- **Alien Boss**: Must follow the design of the previous alien OVNI, but bigger. The alien inside must be more ugly and scary than the normal alien and must have two more guns. We would like to do a two-stage boss fight so the boss must have the 1º phase where he looks normal, with 4 weapons. When the enemy reaches the second phase, it should look more furious and some of the weapons should be destroyed. We could also add some damage to the model as little flames, etc.
- **Dog/ Salazar**: There must be a dog model. It could be either a _Gold Retriever_ or a _German Shepherd_. We would like to have an animation where the dog is roaring and one when he plays on the ground, like laying with the belly up.
- **Futuristic platform**: A futuristic platform where the user can latch the grappling hook to. This will be moving around the scene.

**Note**: These should be in Low Poly style.

## Effects
There are the needed effects we need:
- **Shooting effect for the pistol**: Something like a blue line for the player to be aware of the trajectory of where he shot
- **Exploding**: An explosion to allow better detection of an enemy death
- **Motion awareness effects**: Something like wind liens to allow a better perception of the player's current speed.

## Textures
There are the needed textures we desire:
- **Planet textures**: 3/4 different colored textures to diversify the look of our planets/asteroids. Can be one of the textures used in the **Platform** 3D model
- **Latch texture**: This texture will indicate where the player can latch the grappling hook to. This needs to be different from the other textures and must be easy to detect since it is important for our players to grasp easily where they can use the grappling hook.
- **Sky box**: This will be the Sky box of the levels (background image) and it will be also used as a way for the player to navigate around the area. To this effect, the area must have elements that differentiate the northern part from the southern part.

## UI
There are the needed textures we desire:
- **Oxygen bar**: The oxygen bar allows our player to know if how long he can stay until he loses all the oxygen and dies. This could be a circular bar or a bar like an oxygen tank.


# Sound Requirements
These are the sound we believe are necessary for our game.

## Ambient
- Engaging soundtrack to represent the parkour focus of the game (could either be an electronic mix)
- Menu soundtrack that could be a soft melody in the space. The focus of the game is exploration/fast-paced parkour
- Enemy alien default sound

## Actions 
- Weapons
  - Shooting a gun (energy gun)
  - Bullet hitting an object (not enemy)
  - Bullet hitting an enemy
  - Shooting a grappling hook
  - Hook getting stuck in the surface
  - Hooking getting released
- Player controls
  - Jumping
  - Hit the ground
  - Walking
  - Running
- Enemy
  - Floating
  - Shooting energy weapon
  - Death
- Collectibles
  - Picking up Coin, Health, Oxygen
- Game Loop
  - Dying by losing oxygen (suffocating)
  - Dying by enemy action (scream)
  - Starting level
  - Ending level
  - Button clicking 