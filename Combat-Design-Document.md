The combat will center around the following damage types:
* Physical
  * Slash
  * Pierce
  * Crush
* Elemental
  * Heat
  * Cold
  * Electric
  * Poison

Each character will have a core set of attributes:
* Movement
  * WalkSpeed
  * SprintSpeed
  * TurnSpeed
  * MaxStamina
  * RegenStamina
* Combat
  * MaxHealth
  * RegenHealth
  * MaxMana
  * ManaRegen

During a session, the character will have the following additional attributes:
* CurrentHealth
* CurrentMana
* CurrentStamina
* BaseResistance
  * [DamageType]Resistance
* Bonus[DamageType]Damage
* Multiplier[DamageType]Damage

The purpose of the project is to explore different design styles through a modular sandbox. The main styles will be:
* Soulsbourne
  * Slower paced
  * Rolling/evading
  * Stamina management
  * Focus on tight windows of opportunity
  * Grounded
  * 1-on-1 combat, boss fights
* Spectacle fighter
  * Fast paced
  * Combo/skill counter
  * Large combos with juggling
  * Over the top
  * Small groups of enemies
* Brawler
  * Fast paced
  * Chaotic
  * Short combos
  * Lots of AOE and mobility
  * Large groups of enemies

All game modes will be done from a 3P character at first, with 1P coming later depending on momentum.

# Collision

A central problem to any melee action game is collision detection. There are many different ways of doing this, the primary approach I want to take for this project is a collider based approach. This will mean attaching colliders at editor time, and then enabling/disabling them at runtime through animation notifies.

There's three notable categories of collision detection that needs to happen:
- Skeletal colliders
    - Mostly used by melee animations
- Sweeps
    - Used for AOE abilities, raycasts, anything which won't have a actor or mesh representation in the world.
- Projectiles
    - Range attacks, breath attacks, etc

