The following explain different json schemas in the mod.  
*Note that any `//` followed by text is a comment, and that the json spec does not actually support comments, so remove them, otherwise errors will be thrown.*
# Miner
Miner JSON structure:
```json5
{
  // Optional energy usage related configuration
  // If not provided, the miner will not use energy
  "energy": {
    "capacity": 10000, // Energy buffer capacity. Defaults to `usagePerTick * 100`
    "ioRate": 1000, // Energy input rate / tick. Defaults to `usagePerTick * 10`
    "usagePerTick": 100 // Energy usage per tick
  },

  // Optional auto-generated model
  // If not provided, you will be required to add your own model in the miner pack, to a block with the ID of `simpleminers:<minerName>_miner`
  "modelData": {
    // The texture to overlay the default animated drill texture on, to create the mining effect
    "overlay": "minecraft:textures/block/iron_ore.png"
  },
  // How many times the miner will roll the results poll / operation. Defaults to one.
  "rollsPerOperation": 1,

  // How many ticks the miner needs in order to complete an operation cycle, and roll the results poll
  "ticksPerOperation": 400,

  // The en_us (english) localization of the miner
  "translation": "Ore Miner",

  // Used in order to configure upgrades
  "upgrades": {
    "minecraft:energy": {
      "usageDecrease": 25 // The energy ONE energy upgrade will decrease from the usage per tick
    },

    "minecraft:speed": {
      "energyUsage": 50, // The amount of energy ONE speed upgrade consumes / tick
      "timeDecrease": 30 // The operation time (in ticks) ONE speed upgrade decreases
    },
 
    // Generic upgrade configuration example
    // upgradeModId:upgradeName: { configuration }
    "modId:upgradeName": {
      "enabled": false // Disable the upgrade
    }
  }
}
```
Refer to the [Built-in Ore Miner](https://github.com/MatyrobbrtMods/SimpleMiners/blob/7d392d2c1609a0ae369ac840d74ae582c324008b/src/packs/generated/ore/miners/ore.json) for an example.
# Catalyst
Catalyst json files can define multiple catalysts, as it follows:
```json5
{
  "catalyst_name": {
    // Catalyst configuration
  }
}
```
The structure of a catalyst is:
```json5
{
  // The rarity of the catalyst item. Optional. Can be one of: uncommon, common, rare, epic
  "rarity": "rare",

  // The en_us (English) localization of the catalyst
  "translation": "Some Catalyst"
}
```
Refer to the [Built-in Ore Catalysts](https://github.com/MatyrobbrtMods/SimpleMiners/blob/7d392d2c1609a0ae369ac840d74ae582c324008b/src/packs/generated/ore/catalysts.json) for an example.