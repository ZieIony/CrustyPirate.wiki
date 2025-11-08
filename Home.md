# CrustyPirate

Control Captain Clown Nose in a 2d platform environment. Fight enemies and collect treasure across five different levels.

This is a simple game created along a game development course on gamedev.tv. My goal was to learn how to make games using Unreal Engine 5. I already knew C++, some game design, some graphics, and I had made several small games before. The course comes with a pack of graphical and audio assets, as well as definitions for the core gameplay loop and basic mechanics.

## Introduction

### Design pillars

 - Funkiness - the visual assets and sound should work together to create a fun, colorful environment. Not at all realistic.
 - Interactivity - the player character, enemies and certain items on the map should interact in natural and predictable ways (for example, cutting ropes with the sword).
 - Simple puzzles - the player should solve simple puzzles such as finding keys or maps to in order proceed to another level.
 - Advanced AI - enemies should do more than simply patrol their platforms or move toward the player to attack.

### Platform

The game should work on PC with a keyboard or a gamepad.

### Art style

The visual style is defined by the asset pack provided in the course. It's a simple, fun, colorful pixelart. All assets are 2D and many of them are animated. The sounds provided in the course are limited and there is no background music. The background music should match the visuals: funky, simple and cheerful.

### Technology

The technology is predefined by the course - it's Unreal Engine 5. While the course walks you through implementation details, it does everything in a very simple way. My goal was to follow the course, but also try to improve the code and project's architecture, and to add more after the initial game is finished.

### Timeline

The timeline was well defined: my goal was to finish the game before Pixel Heaven 2025, giving me around four weeks. With this hard deadline, I planned to finish the base game in two weeks in order to have plenty of time for unforseen issues, delays caused by other daily tasks, polishing, and adding extra features if time permitted.

## Concept

### Core loop

The player controls a pirate in a closed 2D environment. The pirate can walk, jump and attack with a sword. There are three types of interactable objects in the world:

 - Enemies that can move around and attack the player.
 - Items that the player can collect to increase their score or restore health.
 - Doors that lead to another level.

### Mechanics

[**Primary mechanics**](https://github.com/ZieIony/CrustyPirate/wiki/Primary-mechanics)

### Secondary mechanics

**Throwing swords**

### Story

You, Captain Clown Nose, find yourself on an island full of crabs, sharks and starfish who stole your ship and your treasure. Fight them, recover your ship, collect coins and gems, so you can finally retire and sip drinks on the beach.
