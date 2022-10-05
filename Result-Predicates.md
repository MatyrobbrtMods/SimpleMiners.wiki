Result predicates are applied on miner results, and determine if the miner is able to produce a result.
# Json Structure
```json5
{
  "type": "modid:predicate_type",
  // additional fields as specified by the type
}
```
# Built-in types
SimpleMiners provides the following result predicates by default. Mods may add their own custom predicate.

## `minecraft:in_dimension`
Allows the production of the result only if the miner is in the specified dimension.  
```json5
{
  "type": "minecraft:in_dimension",
  // The ID of the dimension to check for
  "dimension": "minecraft:the_nether"
}
```

## `minecraft:and`
Combines the requirements of multiple predicates.
```json5
{
  "type": "minecraft:and",
  // A list of predicates to combine
  "predicates": []
}
```

## `minecraft:in_biome`
Requires the miner to be in a biome in order to produce the result.  
See the [FCW Documentation](https://forge.gemwire.uk/wiki/Holders) on HolderSets in order to see the structure of HolderSets.
```json5
{
  "type": "minecraft:in_biome",
  // A HolderSet of the biome(s) to check for
  "biomes": "minecraft:desert"
}
```

## `minecraft:position`
Requires the miner to match a position predicate.
```json5
{
  "type": "minecraft:position",
  // The axis to check the position. Can be "x", "y" or "z"
  "axis": "y",
  // How to compare the miner's position to the target. Can be "smaller", "smaller_or_equal", "equal", "greater" or "greater_or_equal"
  "comparison": "smaller",
  // The position to check for
  "position": 0
}
```