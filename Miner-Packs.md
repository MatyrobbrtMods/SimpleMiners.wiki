# Miner Packs
Miner packs are "special" data / resource packs used by SimpleMiners for defining catalysts / miners.  
Miner packs are located in the `simpleminers/packs/` folder, and behave like global data / resource packs. Each miner pack can either be a sub-folder or a `.zip` file. Packs **_must_** have a valid `pack.mcmeta` file! Check out the [Unofficial Minecraft Wiki](https://minecraft.fandom.com/wiki/Resource_Pack), specifically the Contents section.

Miners and catalysts can be loaded from miner packs accordingly:
- miners will be loaded from the `miners/` folder in the pack, the name of the miner being `<fileName>_ore` where `<fileName>` is the name of the json file defining the pack
- catalysts will be loaded from the `catalysts.json` file in the pack

Checkout the built-in [Ore Miner Pack](https://github.com/MatyrobbrtMods/SimpleMiners/tree/7d392d2c1609a0ae369ac840d74ae582c324008b/src/packs/generated/ore) as an example.  
Also, the [Schemas](https://github.com/MatyrobbrtMods/SimpleMiners/wiki/Json-Schemas) page explains the structure of the json files defining miners and catalysts.

### It is important that the client and server have the same miner packs, to not cause registry desyncs.

# Built-in Packs
**Built-in packs** are miner packs provided by SimpleMiners by default.
The list of built-in packs includes, _but is not limited to_: Ore Miner Pack, Wood Miner Pack, BYG Compatibility Pack, Mekanism Compatibility Pack,
Powah Compatibility Pack.  
Built-in packs can be disabled in the `simpleminers/packs/builtins.json` file, using the following structure:
```json5
{
  // Can be "blacklist" or "whitelist"
  "mode": mode,
  // A list of packs to disable / enable based on the specified mode (whitelist enables only the packs listed here, blacklist enables all but the packs listed here)
  "packs": [],

  // A list of packs to explicitly disable. Example: ["oreMinerPack", "woodMinerPack", "mekanismMinerPack"]
  "disabled": []
}
```

Built-in packs can be overridden by adding a miner pack with the same name. Ex: in order to override the `oreMinerPack` pack, you create a miner pack in `simpleminers/packs/oreMinerPack`.  
## Commands
Built-in packs can be disabled, enabled, listed or extracted using the `/simpleminers builtinPacks` command, which requires the `admin` permission on servers!
### Disable
The `/simpleminers builtinPacks disable <packName>` can disable a built-in pack with the given name, by adding it to the `disabled` list in the `builtins.json` file.
### Enable
The `/simpleminers builtinPacks enable <packName>` can enable a built-in pack with the given name, by removing it from the `disabled` list in the `builtins.json` file, **ONLY IF** it is disabled.
### Extract
Usage: `/simpleminers builtinPacks extract <packName> [overwrite]`  
This command extracts a built-in pack into the `simpleminers/packs/<packName>` folder.
- `packName`: the name of the built-in pack to extract
- `overwrite` if to overwrite a pack at that path, if one exists already. **The effects of this option cannot be reversed!** Defaults to `false`  
Once extracted, a pack may be modified as you wish.
### List
![image](https://user-images.githubusercontent.com/65940752/193601487-2b05648d-64a8-4769-bad0-3744f4242167.png)
The `/simpleminers builtinPacks list` command can be used in order to list all available built-in packs.  
This command also shows the status of the pack (if it is overridden or disabled).
- clicking the pack name will copy its name to the clipboard;
- clicking the `extract` / `overwrite` word in aqua / red will extract the pack, overwriting it if it exists.
- clicking the green `disable` / `enable` words will disable / enable the pack. (see [the enable command](#enable))