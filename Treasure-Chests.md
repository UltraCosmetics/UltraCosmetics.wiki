# Treasure Chests!
For people who don't know what Treasure Chests are, it's a system similar to CS:GO cases. You get random things by buying a key and opening a Chest.

In version 2.0, Treasure Chests can work without the [Ammo System](https://github.com/datatags/UltraCosmetics/wiki/Ammo-System) or [Vault](http://bit.ly/VaultPlugin).
Below is more information about Treasure Chests, how to use them, and how to customize them.

# Configuration

## How Do I Activate Treasure Chests?
In the configuration file, go to the Treasure Chests section and change `Enabled: false` to `Enabled: true`.  
You must restart the server for the changes to take effect.

## Loot
What loot options are available for Treasure Chests?
- Money
- Gadget Ammo
- All types of cosmetics
- Custom commands

You can change the chance of each loot, if a message should broadcast or not, and for some loot (e.g. ammo), you can specify a maximum amount can be earned. Under each cosmetic item further down in the configuration, you can choose whether it can be found in Treasure Chests or not (`Can-Be-Found-In-Treasure-Chests`).

Money Loot requires [Vault](http://bit.ly/VaultPlugin) and an economy plugin that supports Vault (such as EssentialsX). Ammo Loot requires the [Ammo System](https://github.com/datatags/UltraCosmetics/wiki/Ammo-System) to be enabled. If the requirements for one of the loot options isn't followed, it will simply be disabled. The rest will still work.

If you'd like to change how many rewards are given per key, you can set `TreasureChests.Count` in the config. Minimum is 1, max is 4 (or 12 for large chests, see below.)

## Large chests

Setting `TreasureChests.Large` to `true` in the config will make chests take up more space than normal, but this allows you to give more rewards per chest.

## Opening a Chest
To open a chest, you can either click the Treasure Chest item in the main menu, or use the command `/uc treasure <player> <x> <y> <z> <world>` (requires the permission: `ultracosmetics.command.treasure`). In order to open a Treasure Chest, you'll need a free area of 5x5 around you (7x7 for a large chest.)

# Treasure Keys
You'll need a key to open a Treasure Chest. You can get a key by:
- Opening the key purchase menu (`/uc menu buykey`).
- Clicking the buy key item in the main menu.
- Getting a key from the `/uc give` command (`/uc give key <amount> <player>`).

# Customizing Treasure Chest Designs
You can customize Treasure Chests designs within the configuration file. Schematics aren't supported. At the bottom of the Treasure Chests section, you'll find a design section with templates. You can delete, add, and modify freely!  

Here is an example of the designs section in the configuration file.
```YAML
Designs:
  Classic:
    center-block: SEA_LANTERN
    around-center: OAK_PLANKS
    third-blocks: SPRUCE_PLANKS
    below-chests: OAK_LOG
    barriers: OAK_FENCE
    chest-type: NORMAL
    effect: FLAME
```
- Material syntax is the "item ID" from https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
- `chest-type` can be `NORMAL` or `ENDER`.
- `effect` is the particles that are played upon chest spawning. A list of options can be found at: [http://pastebin.com/CVKkufck](http://pastebin.com/CVKkufck).
- `center-block` is the block in the center of the design that the player stands on.
- `around-center` are the blocks that are around the `center-block`.
- `third-blocks` are the blocks around `around-center`.
- `below-chests` are the blocks below the chests.
- `barriers` are the walls/fences around the chest area.

Here is a diagram that shows most of the options.
![Treasure Chest Diagram](http://puu.sh/m714B/db7700fded.png)

Note: for large chests, the `around-center` block is repeated so it occupies a 7x7 area.

# Giving Permissions
By default, UltraCosmetics will store unlocked cosmetics in player data files or the connected SQL database (this is indicated by `Permission-Add-Command: ''`). Previously, UC would store unlocked cosmetics using permissions, and this is still supported, but no longer required. If you'd like to learn how to link UC with a permissions plugin in this way, read on.

The easiest way to link UC with LuckPerms is by setting `Permission-Add-Command: '!lp-api'`, which uses the [LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) API to add permissions. If you use a different plugin, change `Permission-Add-Command` to the command you use to give a specific permission to a specific player, like the examples below.

## Examples:
**Do not manually replace the placeholders `%name%` and `%permission%`, they will be automatically replaced by UltraCosmetics.**

Command example for LuckPerms (obsolete): `Permission-Add-Command: lp user %name% permission set %permission% true [server] [world]`

Example for PowerRanks: `Permission-Add-Command: pr addplayerperm %name% %permission%`

Example for GroupManager: `Permission-Add-Command: manuaddp %name% %permission%`

Example for PermissionsEx: `Permission-Add-Command: pex user %name% add %permission%`

- `%name%` is the player's username.
- `%permission%` is the permission being added.

# FAQ
**Q:** Can you set a specific place for treasure chests to be opened?  
**A:** Yes, you can either set `TreasureChest.Locations` in the config to do it every time, or you can use `/uc treasure <player> <x> <y> <z> <world>` command to open a treasure chest at that position just once.  

**Q:** Can I add custom loot?  
**A:** You can add custom loots that execute a command upon reception.

**Q:** The permission isn't being given.  
**A:** You need to configure the permission command as explained above!  

**Q:** I get a "Nothing" item.  
**A:** It means you already have permission to everything, and that money and ammo loot are disabled.  

**Q:** I get only money and/or ammo.  
**A:** Same as above, but money and/or ammo loots are enabled.