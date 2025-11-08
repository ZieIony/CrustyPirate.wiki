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

Destructibles block movement for both the player character and the enemies. They also block throwing swords and Cannon projectiles. Destructibles can be jumped onto and act as platforms for the player character and enemies.

**Treasure chests**

Treasure chests are interactables placed in the level. Each treasure chest is locked initially. To unlock a treasure chest the player character needs to collect a key placed somewhere in the level, and then to move close enough to the treasure chest. When that happens, the treasure chest opens, the key is used, and a bunch of collectibles pop up around the chest.

**Level exits**

Each level ends with a level exit. Level exits using the island tileset look like flags, level exits using the ship tileset look like doors. To proceed to the next level the player character needs to move close enough to the level exit. The level exit needs to be enabled to work. To enable the level exit the player character needs to collect a map piece placed somewhere in the level. Level exits work in one direction.