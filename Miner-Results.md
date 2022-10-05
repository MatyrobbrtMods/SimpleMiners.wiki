Miner results can be configured with normal data packs, similar to recipes, but unlike recipes, which are located in the `data/<namespace>/recipes/` folder, results are located in the `data/simpleminers/<namespace>/results/` folder.  
The standard datapack rules apply, and you can override results like you do with recipes.  
# Json Structure
The structure of a json file, is as follows:
```json5
{
  "minerType": "ore", // The name of the miner to configure results for
  "results": [], // A list of results
  "copying" [] // A list of pairs of predicates / modifiers with results. This is useful for mass-adding predicates / modifiers to results 
}
```
## Result structure
The structure of a result, is as follows:
```json5
{
  "item": "minecraft:stone", // The item to produce
  "weight": 12, // The weight of this result. Greater weight = bigger chance at obtaining
  "predicate": {}, // OPTIONAL. A predicate for this result
  "modifier": {}, // OPTIOANL. A modifier for this result
}
```
## `copying` structure
The structure of a `copying` block, is as follows:
```json5
{
  "predicate": {}, // OPTIONAL. A predicate to copy to the results
  "modifier": {}, // OPTIONAL. A modifier to copy to the results
  "results": [] // A list of results to copy the predicate / modifier on
}
```

#### The structure of result predicates can be found [here](https://github.com/MatyrobbrtMods/SimpleMiners/wiki/Result-Predicates). The structure of result modifiers can be found [here](https://github.com/MatyrobbrtMods/SimpleMiners/wiki/Result-Modifiers).

### See the [Ore Miner Pack](https://github.com/MatyrobbrtMods/SimpleMiners/tree/abb6636b32068843c38fbe251894368accc031bf/src/packs/generated/ore/data/simpleminers/simpleminers/results) for an example of results, with modifiers and predicates.