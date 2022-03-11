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
Info for chicken
enabled: true
speed-multiplier: 1.5
attack-leap-height: 0.3
Remaining settings are defaults; type /aggro info defaults
```

```
/aggro info axolotl
Info for axolotl all
enabled: false
always-aggressive: false
speed-multiplier: 1.0
attack-damage: 1.0
attack-damage-limit: 2.0
attack-speed: 20.0
attack-leap-height: 0.3
acquisition-range: 16.0
deacquisition-range: 20.0
attacker-health-threshold: 25.0
age.adult: true
age.baby: false
include-npcs: false
include-named-mobs: false
override-targeting: false
group-aggression-distance: 20.0
player-movement.standing: true
player-movement.sneaking: true
player-movement.walking: true
player-movement.sprinting: true
player-movement.looking: true
player-movement.sleeping: true
player-movement.guiding: true
enabled-worlds: []
disabled-worlds: []
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/AggressiveAnimals/wiki/Localization).