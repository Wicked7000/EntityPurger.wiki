# EntityPurger 1.2.2

## Known Bugs:
- FTB Utilities integration currently does not work.

## Commands

***

All commands require OP to be used (including look), in singleplayer they can be used without cheats enabled. (survival)

* **/entitypurge force**

Run the purge operation immediately (even if you have disabled with the /entitypurge disable command)

* **/entitypurge enable**

Re-enables the timer to purge entities

* **/entitypurge disable**

Disables the timer to purge entities

* **/entitypurge list**

Lists entities grouped by their current dimension and name (Canonical Name)

* **/entitypurge reload**

Reloads the entitypurger configuration file. (Any errors in loading will be sent back in the console / to the sender)

* **/entitypurge look**

Toggles look mode on/off,
Look mode will display entity names (Canonical Name) above an entity. Primarily used to help find the names of entities that may be causing problems especially with mod entities where the canonical name may not be known. 

**NOTE:** Requires the mod to be installed client-side to work.

## Config

***

The config file will be called entitypurger.json located in the config folder after the first run of the server/client.

**version**

Used internally to make sure that the config file is not outdated. (DO NOT EDIT IT)


**logging**

This will enable logging when entities are purged. (true/false, default: false)

 

**whitelist**

The names of entities (CanonicalName) to be whitelisted (the only entities that will purged), if whitelist has non-zero entries then an entity has to be in this list to be purged. The names of these entities support Regex as show below:

```json
"whitelist": ["net.minecraft.entity.passive.*"]
```
The above configuration will match all passive mobs in standard minecraft. (Allowing them to be purged)

**blacklist**

The names of entities (CanonicalName) to be blacklisted (the only entities that will not be purged), if blacklist has non-zero entries then an entity has to not be in this list to be purged. The names of these entities support Regex as shown below:

```json
"blacklist": ["net.minecraft.entity.passive.*"]
```
The above configuration will match all passive mobs in standard minecraft. (Stopping them from being purged)

**defaultThreshold**

If an entity is not specified in entitySettings (or a threshold is not specified) the default threshold is used. (If the number of entities of a type goes over the threshold it is reduced to meet it)

 
**defaultLifetimeSeconds**

if an entity is not specified in entitySettings (or lifetime is not specified) the default lifetime is used. (Once a entity has been alive longer than the lifetime it will be purged on the next 'check')


**checkTimeSeconds**

How many seconds before 'checking' where thresholds and lifetimes are evaluated and entities are purged. (Decreasing this to a very low value will negatively affect performance)

**purgeTamedEntities**

Will determine if the purge operation will purge entities that have been tamed by a player.
 
**blacklistedChunksNearPlayer**

How many chunks around a player will not be purged. (Recommended to be set between 3-5)

**claimedChunksAreBlacklisted**

Will not purge entities that are within claimed chunks (Requires **FTBUtilities** to work)

**entitySettings**

Specific settings for an entity each entry can look like shown below:
```json
{
    "entityId": "net.minecraft.entity.passive.EntityCow",
    "useThreshold": true,
    "threshold": 40
}
```

**entityId**(required) -> The entity to configure (this also supports regex in the same fashion as blacklist and whitelist), keep in mind that the entitySettings are ordered so the following below would allow for Pigs to have different settings to the rest of the passive entitys:

```json
{
    "entityId": "net.minecraft.entity.passive.EntityPig",
    "useThreshold": true,
    "threshold": 20
},
{
    "entityId": "net.minecraft.entity.passive.*",
    "useThreshold": true,
    "threshold": 1
}
```

**useThreshold** (required) -> Set this to true to use thresholds and false to use lifetime

**threshold** (optional) -> Once the number of entities of that type exceed the threshold reduce it back to the threshold.

**lifetime** (optional) -> The number of seconds the entity can exist before being purged (only works if useThreshold is false)