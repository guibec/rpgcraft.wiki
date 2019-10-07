# What?
This documents is a general vision of the game. It highlights the main goals without going into too many details (sometimes).

## Game loop - What does the player do ?
  * Grab items, fight monsters, dig walls.
  * Build a house with the items. Protect yourself, heal.
  * Better items enable you to build better weapons and armors.
  * Some basic quest systems
  
## Enemies
  * Should have simple recognizable behavioral patterns.
  * Should serve a purpose.
  * Slime:
      * Move around erratically. Stop. Move again.
      * Is slightly attracted to you.
  * Zombie:
      * Appear at night.
      * Is attracted to you.
  * Shooter:
  * Enemy that hide in the ground
      
# Camera, Control, Character (3Cs)

## Camera:
  * Top-down makes this mostly easy. We can either go with a perfect 2D tile approach. Or we can try an isometric approach.
  * Camera should be centered on Player but within a certain tolerance in the middle (maybe?)
  * Camera can zoom out/in depending on the speed of the player.
  * Split screen should be possible.

## Control:
  * RIP test it with people. Mouse, keyboards
  * Possible to rebind keyboard on PC
  * Should have ZERO false-positive for movements. This will require lots of iterations to perfect.
  * Items can make you walk faster.
  * Water and ocean slows you down.
    
## Character:
  * Character designer (like Terraria), clothes, hat, hair, color, etc.
  * Name.
  * NPCs to talk to.
  
## Natural Mechanics
 * Because natural phenomenon are intuitive and does not require any tutorial to explain
  * Day/night cycle 
     * Terraria: 1 real-life second = 1 minute in-game
     * Day between 4:30am and 7:30pm
        * Day lasts 15 minutes.
        * Night 9 minutes.
     * Minecraft is faster: 1 real-life second = 72 seconds in game.
        * Day is 10 minutes.
        * Eve is 1.5 minute
        * Night is 7 minutes
        * Dawn is 1.5 minute.
    Night = Darker, eerie music. Enemies stronger and more aggressive.
 * Fire, ocean, snow, storm, wind ?

## Crafting
 * Need to be fun. Not tedious. Automatic if possible while still letting players be creative.
   * Inventory management: Not fun if too much.
     * Game should automatically change to the proper tool to dig/attack/cut trees.
   * Using 'thongs' to get cooked item from a fire: not fun. Probably not fun even if automatic.
 
## Multiplayer:
  * Split screen (local, remote)
  * Online multiplayer (lan, whatever)
  
## Tech features that impacts gameplay
  * Localization
  * Online Accounts
  * Online save
    * Character
    * World
  * Deterministic world building (for a given version); possible to use seeds.
  * Major platforms (PC, PS4, XBox One, Wii U)
  * No VR, AR crap - Unless it makes sense, gameplay wise.