# CrustyPirate

Control Captain Clown Nose in a 2d platform environment. Fight enemies, collect treasure on 5 different levels.

It's a simple game created along a game development course on gamedev.tv. My goal was to learn how to make games using Unreal Engine 5. I already know C++, some game design, some graphics, and I made several small games before. The course comes with a pack of graphical and audio assets, as well as definitions of core gameplay loop and basic mechanics.

## Introduction

### Design pillars

 - Funkiness - visual assets and sound should play together to create a funny, colorful environment. Not realistic at all.
 - Interactivity - the player character and enemies should be able to interact with each other and with certain items on the map in a natural and predictable manner (for example cutting ropes with the sword).
 - Simple puzzles - the player should be required to solve simple puzzles like finding keys or maps to proceed to another level.
 - Advanced AI - enemies should do more than just patrol their platforms or go towards the player and attack.

### Platform

The game should work on PC with a keyboard or a gamepad.

### Art style

The visual style is predefined by the asset pack attached to the course. It's a simple, fun, colorful pixelart. All assets are 2D, and many of them are animated. Sounds attached to the course are limited and lack background music. Background music should match the visuals - be funky, simple, cheerful.

### Technology

The technology is predefined by the course - it's Unreal Engine 5. While the course walks you through implementation details, it does everything in a very simple way. My goal was to follow the course, but also try to improve the code and project's architecture, and to add more after the initial game is finished.

### Timeline

The timeline was well defined, with my goal to finish the game before Pixel Heaven 2025, giving me around 4 weeks. With this hard deadline I planned finishing the base game in two weeks to have a lot of space for unforseen issues, delays caused by other daily tasks, some polishing, and adding more features if I have time.

## Concept

### Core loop

The player controls a pirate in a closed 2D environment. The pirate can walk, jump, and attack with a sword. There are three types of interactables in the world:

 - Enemies that can move around and attack the player.
 - Items that the player can collect to increase their score or heal the pirate.
 - Doors that lead to another level.

### Primary mechanics

**Movement**

Captain can move left, move right, and jump. To control Captain the player can use the keyboard or a gamepad. A double jump upgrade can be unlocked by collecting the double jump collectible.

Movement using the keyboard:
 - Move left using 'A'. Movement speed is constant.
 - Move right using 'D'. Movement speed is constant.
 - Jump using 'W'.
 - Key bindings cannot be modified for simplicity.

Movement using a gamepad:
 - Move left/right by tilting the left analog stick to the left/right. Movement speed depends on the stick position. At maximum tilt movement speed is the same as when pressing 'A'/'D' on the keyboard.
 - Jump using 'B' on the gamepad.

Double jump means that the player can make Captain jump higher by pressing Jump key while Captain is mid-air. This additional jump can be done once per jump.

Captain's horizontal speed can be controlled mid-air by using the same left/right movement controls.

**Enemies**

There are four types of enemies in CrustyPirate - Crabby, Pink Star, Fierce Tooth and Cannon. The first three are humanoid characters capable of walking, jumping and attacking in close range. Cannon is a stationary enemy shooting projectiles at steady rate.

Crabby <img width="72" height="32" alt="Crabby" src="https://github.com/user-attachments/assets/60b6f742-7315-419d-9732-670e4c97df45" />

This enemy sees well in both directions. It's not possible to sneak behind it.

Pink Star <img width="34" height="30" alt="Pink Star" src="https://github.com/user-attachments/assets/19109294-7929-48db-9c39-5d3335923669" />

This enemy jumps at the player character to attack. Keeping distance is key.

Fierce Tooth <img width="34" height="30" alt="Fierce Tooth" src="https://github.com/user-attachments/assets/8e74c73e-7e47-408d-8bc7-b325b9108559" />

This enemy is faster than the other two. If it spots you, it will close distance easily.

Cannon <img width="40" height="26" alt="1" src="https://github.com/user-attachments/assets/3b9ad200-f7e5-4f83-aea6-04de23eb7159" />

Cannons can't move or change direction of shooting, so make sure to attach from behind. They shoot at steady pace, so another option is to just wait for it to start reloading to attack.

Other interactions:
 - Cannon balls can damage other enemies, barrels and boxes.
 - Enemies block each other, but can pass next to Cannons.

**Combat system**

**Health system**

**Collectibles**

**Destructibles**

There are two kinds of destructibles in CrustyPirate, both working the same - Barrel and Box. Both can be destroyed by attacking them with the sword, throwing sword or with a Cannon ball. After the destructible is destroyed it disappears leaving a bunch of collectibles behind. Barrel leaves more collectibles than Box.

Destructibles block movement of the player character and enemies. Destructibles block throwing swords and Cannon balls. Destructibles can be jumped on and act as platforms for the player character and enemies.

**Treasure chests**

Treasure chests are interactables placed in the level. Each treasure chest is locked initially. To unlock a treasure chest the player character needs to collect a key placed somewhere in the level, and then to move close enough to the treasure chest. When that happens, the treasure chest opens, the key is used, and a bunch of collectibles pop up around the chest.

**Level exits**

Each level ends with a level exit. Level exits using the island tileset look like flags, level exits using the ship tileset look like doors. To proceed to the next level the player character needs to move close enough to the level exit. The level exit needs to be enabled to work. To enable the level exit the player character needs to collect a map piece placed somewhere in the level. Level exits work in one direction.

**Saving/Loading**

### Secondary mechanics

**Throwing swords**

### Story

You, Captain Clown Nose, find yourself on an island full of crabs, sharks and starfish who stole your ship and your treasure. Fight them, recover your ship, collect coins and gems, so you can finally retire and sip drinks on the beach.
