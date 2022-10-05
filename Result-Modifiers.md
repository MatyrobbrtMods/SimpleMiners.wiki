Result modifiers are applied on miner results, and can modify the weight, or the item produced.
# Json Structure
```json5
{
  "type": "modid:predicate_type",
  // additional fields as specified by the type
}
```
# Built-in types
SimpleMiners provides the following result modifiers by default. Mods may add their own custom modifiers.
## `minecraft:and`
Combines multiple modifiers.
```json5
{
  "type": "minecraft:and",
  // A list of modifiers to combine
  "modifiers": []
}
```

## `minecraft:biome_weight_bonus`
Applies a weight modifier if the miner is in a biome.  
See the [FCW Documentation](https://forge.gemwire.uk/wiki/Holders) on HolderSets in order to see the structure of HolderSets.
```json5
{
  "type": "minecraft:biome_weight_bonus",
  // A list of bonuses
  "bonuses": [
    {
      // A HolderSet of the biomes to check, in order to apply the weight modifier
      "biomes": "#forge:is_desert",
      // The bonus to apply to the weight if the biome is matched. Can be positive (1) or negative (-1)
      "bonus": 12
    }
  ]
}
```

## `minecraft:catalyst_weight_bonus`
Applies a weight modifier if the miner has a catalyst.  
See the [FCW Documentation](https://forge.gemwire.uk/wiki/Holders) on HolderSets in order to see the structure of HolderSets.
```json5
{
  "type": "minecraft:catalyst_weight_bonus",
  // A list of bonuses
  "bonuses": [
    {
      // A HolderSet of the catalysts to check for, in order to apply the weight modifier
      "catalyst": "simpleminers:gem_catalyst",
      // The bonus to apply to the weight if the catalyst is found. Can be positive (1) or negative (-1)
      "bonus": 12,
      // If the bonus is additive. Defaults to true. If true, each catalyst found that matches the holderset will further increase the weight. If false, the weight may be applied only once, regardless of the amount of matching catalysts found
      "additive": true
    }
  ]
}
```