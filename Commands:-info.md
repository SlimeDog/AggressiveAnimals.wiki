![AggressiveAnimals-overview-large](https://user-images.githubusercontent.com/17748923/151051409-d6a571d5-eb48-4068-a1d5-310da9df9377.png)

### Synopsis

```
/aggressiveanimals info <mob-type> [ all ] [ page ]
/aggressiveanimals info defaults [ page ]
```

<> parameters are required.

### Description

The **info** command displays information about the configuration of the selected mob-type.

### Required parameters

* mob-type | defaults

### Optional parameters

* all
* page (in-game only)

### Output

* Configuration information for the mob-type. By default, only non-default values are listed. For more, specific `all`.

<!--
In-game, the next-page command is clickable.
-->

### Examples

```
/aggro info chicken
enabled: enabled always-aggressive: false speed-multiplier: 1.50 attack-damage: 1.00 attack-damage-limit: 2.00 attack-speed: 20.00 attack-leap-height: 0.30 acquisition-range: 16.00 deacquisition-range: 20.00 attacker-health-threshold: 5.00 age.adult: true age.baby: false ignore-npcs: true named-mobs-only: true override-targeting: false group-aggression-range: 20.00 player-movement.standing: true player-movement.sneaking: true player-movement.walking: true player-movement.sprinting: true player-movement.looking: true player-movement.sleeping: true player-movement.gliding: true enabled-worlds: all disabled-worlds: world_example
```

```
/aggro info axolotl
enabled: disabled always-aggressive: false speed-multiplier: 1.00 attack-damage: 1.00 attack-damage-limit: 2.00 attack-speed: 20.00 attack-leap-height: 0.30 acquisition-range: 16.00 deacquisition-range: 20.00 attacker-health-threshold: 5.00 age.adult: true age.baby: false ignore-npcs: true named-mobs-only: true override-targeting: false group-aggression-range: 20.00 player-movement.standing: true player-movement.sneaking: true player-movement.walking: true player-movement.sprinting: true player-movement.looking: true player-movement.sleeping: true player-movement.gliding: true enabled-worlds: all disabled-worlds: none
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/AggressiveAnimals/wiki/Localization).