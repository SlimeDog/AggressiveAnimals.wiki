![AggressiveAnimals-overview-large](https://user-images.githubusercontent.com/17748923/151051409-d6a571d5-eb48-4068-a1d5-310da9df9377.png)

For each enabled mob-type, any entity of that type within `acquisition-range` of a player may give chase and target the player for attack. Whether an attack is engaged depends on a number of factors. All of these factors may be changed in the configuration, per mob-type.
- The player can escape the attack by moving outside the `deacquisition-range`.
- The attacker must remain healthy, above the configured `attacker-health-threshold` threshold. So the player should fight back, if not prepared to run.
- By default, the attack will not result in death.
- By default, attacks will be waged by only by adult entities.
- By default, managed NPCs will not engage in attacks. Recognized NPCs include those managed by Citizens, EliteMobs, InfernalMobs, and Shopkeepers.
- By default, named mobs will not engage in attacks.
- By default, mobs attack only if attacked by the player.
- By default, players will be attacked regardless of movement status. Standing, sneaking, walking, sprinting, and looking may be individually configured.
- The attacker may call in a melee attack by others of the same mob-type who are within `group-aggression-range` of the attacker.
- Finally, specific worlds may be enabled or disabled.

For non-passive mob-types, vanilla attack behaviors may be overridden, so that they attack based only on the configured attack conditions. This could make the world relatively passive, while still allowing retributive attacks.
