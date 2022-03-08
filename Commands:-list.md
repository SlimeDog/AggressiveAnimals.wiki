![AggressiveAnimals-overview-large](https://user-images.githubusercontent.com/17748923/151051409-d6a571d5-eb48-4068-a1d5-310da9df9377.png)

### Synopsis

```
/aggressiveanimals list [ enabled | disabled ] [ page ]
```

### Description

The **list** command displays a list of mob-types that are configured by **AggressiveAnimals**.

With the **enabled** or **disabled** options, **list** displays only mob-types in that category.
Otherwise, all configured mob-types are displayed.

<!--
### Required parameters

None
-->

### Optional parameters

* enabled | disabled
* page (in-game only)

### Output

* List of configured mob-types

<!--
In-game, the next-page command is clickable.
-->

### Examples

```
/aggro list enabled
Configured mobs
chicken - enabled
```

```
/aggro list
Configured mobs
axolotl - disabled
bat - disabled
bee - disabled
cat - disabled
cave_spider - disabled
chicken - enabled
cod - disabled
cow - disabled
dolphin - disabled
donkey - disabled
enderman - disabled
fox - disabled
glow_squid - disabled
goat - disabled
horse - disabled 
iron_golem - disabled
llama - disabled 
mooshroom - disabled
mule - disabled
ocelot - disabled
panda - disabled 
parrot - disabled
pig - disabled
piglin - disabled
polar_bear - disabled
pufferfish - disabled
rabbit - disabled
salmon - disabled
sheep - disabled 
skeleton_horse - disabled
snow_golem - disabled
spider - disabled
squid - disabled 
strider - disabled
tropical_fish - disabled
turtle - disabled
villager - disabled
wandering_trader - disabled
wolf - disabled
zombified_piglin - disabled
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/AggressiveAnimals/wiki/Localization).