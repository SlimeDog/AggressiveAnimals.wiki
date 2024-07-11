![AggressiveAnimals-overview-large](https://user-images.githubusercontent.com/17748923/151051409-d6a571d5-eb48-4068-a1d5-310da9df9377.png)

### Supported mob-types
Only the mob-types listed in the [default configuration file](https://github.com/SlimeDog/AggressiveAnimals/blob/master/main/src/main/resources/config.yml) are supported:
- all [passive mob-types](https://minecraft.fandom.com/wiki/Mob#Passive_mobs) except armadillos and bats
- all [neutral mob-types](https://minecraft.fandom.com/wiki/Mob#Neutral_mobs)

### Anomalies due to peculiarities in vanilla AI
- Armadillos would target players even when `state:idle` (ie., rolled up), and are not supported.
- Bats do not target players (or other entities), and are not supported.
- Llamas attack by spitting, do not chase, and do not sustain attacks reliably.
- Rabbits flee in random directions when harmed, which may limit their ability to chase and attack reliably.

### Soft dependencies
By default, **AggressiveAnimals** is configured to ignore NPCs created by other plugins, such as **[Citizens](https://www.spigotmc.org/resources/13811/)**, **[EliteMobs](https://www.spigotmc.org/resources/40090/)**, **[InfernalMobs](https://www.spigotmc.org/resources/2156/)**, and **[Shopkeepers](https://www.spigotmc.org/resources/80756/)**.
