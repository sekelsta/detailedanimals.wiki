The config file is named genelib_config.json.

### Units
You can set this to show pounds, kilograms, both, or both in the other order.
Valid options:
* METRIC
* CUSTOMARY
* IMPERIAL
* METRIC_CUSTOMARY
* METRIC_IMPERIAL
* CUSTOMARY_METRIC
* IMPERIAL_METRIC

### AnimalMeat
Multiplies the meat and fat that animals provide when killed.

**Default 1.0** - This value matches vanilla's numbers reasonably closely while still being consistent across species.

With the default setting, each animal provides 1 meat item per 4 kg (9 lbs) live weight. So a 4 kg (9 lb) hare gives on average 1 redmeat and a 450 kg (990 lb) moose gives on average 112 redmeat.

### MeatScalesWithYearLength
If true, animals will provide more meat on worlds with a higher daysPerMonth value and vice versa. On worlds set to 30 days per month, this scales the amount of meat closer to what the animals should realistically provide assuming the player needs 1500-2000 satiety per day and that meat gained is about 30-50% of live weight.

### InbreedingResistance
Affects the fertility reduction when animals are inbred. Higher numbers mean fewer penalties for inbreeding.

**Default: 0.6**

**Recommended: 0.5 to 0.8**

Allowed range: 0.05 to 0.9

This value affects the likelihood that animals will be created with certain genes when the game spawns them. If changed, it will only affect newly spawned animals, not existing animals or their offspring. The same effect on an animal can be accomplished entirely in-game through [genetic purging](https://en.wikipedia.org/wiki/Genetic_purging), which happens naturally if animals are inbred.

### ConfigVersion
Currently does nothing. In the future, if I change a default setting, this may be used to check whether the value was at the old default and so should be updated to the new one. Best leave it be.