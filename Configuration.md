![AggressiveAnimals-overview-large](https://user-images.githubusercontent.com/17748923/151051409-d6a571d5-eb48-4068-a1d5-310da9df9377.png)

### Configuration

The [current default configuration file](https://github.com/SlimeDog/AggressiveAnimals/blob/master/src/main/resources/config.yml) may be found on [GitHub](https://github.com/SlimeDog/AggressiveAnimals/blob/master/src/main/resources/config.yml).

The configuration options may be changed to reflect your preferences

<table>
<tr><td><b>parameter&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><b>default</b></td><td><b>description</b></td></tr>
<tr><td> check-for-updates </td><td> true </td><td> If you do not want available updates announced in the console log, you may disable it. </td></tr>
<tr><td> enable-metrics </td><td> true </td><td> By default, the plugins collects and transmits anonymous statistics to bstats.org. Data collection may be disabled here, or generally in bStats/config.yml.</td></tr>
<tr><td> <i>mob-type</i> </td><td> </td><td> One of the supported mob-types. </td></tr>
<tr><td> <i>mob-type</i>.enabled </td><td> false </td><td> Each mob-type must be explicitly enabled. All except chickens are disabled by default, to avoid surprises and minimize impact. </td></tr>
<tr><td> <i>mob-type</i>.enabled </td><td> true </td> <td> Should revenge attacks by this mob-type be enabled? </td></tr>
<tr><td> <i>mob-type</i>.speed </td><td> 1.5 </td> <td> How fast can the mob move? (1 is regular speed, 0.5 is half speed and 2 is double speed) </td></tr>
<tr><td> <i>mob-type</i>.attack-damage </td><td> 1 </td> <td> How much damage will the mob supposed to inflict per attack? (in half-hearts) </td></tr>
<tr><td> <i>mob-type</i>.attack-unto-death </td><td> false </td> <td> Should the mob kill the player if enough damage is inflicted? If false, the attack will stop at 1 heart </td></tr>
<tr><td> <i>mob-type</i>.attack-speed </td><td> 10 </td> <td> How often can the mob damage the player? (in ticks) </td></tr>
<tr><td> <i>mob-type</i>.attack-range </td><td> 1 </td> <td> From how many blocks away can the mob hit the player? (in blocks) </td></tr>
<tr><td> <i>mob-type</i>.attack-chance </td><td> 50 </td> <td> Chance that the mob will attack the player, per chance-duration? (in percentage) </td></tr>
<tr><td> <i>mob-type</i>.chance-duration </td><td> 100 </td> <td> How often should the attack chance be calculated? (in ticks) </td></tr>
<tr><td> <i>mob-type</i>.acquisition-range </td><td> 12 </td> <td> How close will mobs acquire a player and start an attack? </td></tr>
<tr><td> <i>mob-type</i>.deacquisition-range </td><td> 20 </td> <td> How far away must the player run to stop an attack? </td></tr>
<tr><td> <i>mob-type</i>.health-percentage </td><td> 100 </td> <td> Should the mob attack only if healthy? (in percentage) </td></tr>
<tr><td> <i>mob-type</i>.age.adult </td><td> true </td> <td> Adult mobs should attack </td></tr>
<tr><td> <i>mob-type</i>.age.baby </td><td> false </td> <td> Baby mobs should attack </td></tr>
<tr><td> <i>mob-type</i>.ignore-npcs </td><td> true </td> <td> Ignore NPCs created by Citizens, EliteMobs, InfernalMobs, and Shopkeepers </td></tr>
<tr><td> <i>mob-type</i>.named-mobs-only </td><td> false </td> <td> Should mobs attack only if they are named? </td></tr>
<tr><td> <i>mob-type</i>.retaliate-only </td><td> true </td> <td> Should mobs retaliate only if attacked by the player? </td></tr>
<tr><td> <i>mob-type</i>.group-aggression-distance </td><td> 10 </td> <td> If other mobs of the same type are close enough, they should join the attack (in blocks) </td></tr>
<tr><td> <i>mob-type</i>.player-movement.standing </td><td> true </td> <td>  Mob should attack only if the player is stamdomg </td></tr>
<tr><td> <i>mob-type</i>.player-movement.sneaking </td><td> true </td> <td>  Mob should attack only if the player is sneaking </td></tr>
<tr><td> <i>mob-type</i>.player-movement.walking </td><td> true </td> <td>  Mob should attack only if the player is walking </td></tr>
<tr><td> <i>mob-type</i>.player-movement.sprinting </td><td> true </td> <td>  Mob should attack only if the player is sprinting </td></tr>
<tr><td> <i>mob-type</i>.player-movement.looking </td><td> true </td> <td>  Mob should attack only if the player is looking, like Enderman </td></tr>
<tr><td> <i>mob-type</i>.enabled-worlds </td><td>  </td> <td>                  Worlds in which this mob-type is enabled; if empty, it is enabled in all worlds </td></tr>
<tr><td> <i>mob-type</i>.disabled-worlds </td><td>   </td> <td>                 Worlds in which this mob-type is disabled; must be set explicitly </td></tr>
</table>

**Recommendation**: Save a backup of the file before you change it.

### How to

* Edit <u>_plugins/AggressiveAnimals/config.yml_</u> to suit your preferences.
* Reload **AggressiveAnimals** or restart the server.

The configuration file must contain [valid YAML](http://www.yamllint.com).

&#128681; YAML errors in the configuration may cause **AggressiveAnimals** to be disabled, depending on their severity.
Check the log, correct the errors and restart the server.