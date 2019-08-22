# Treasure Chests!
For people who don't know what Treasure Chests are, it's a system similar to CS:GO cases. You get random things by buying a key and opening a Chest.

In version 2.0, Treasure Chests can work without the [Ammo System](https://github.com/iSach/UltraCosmetics/wiki/Ammo-System) or [Vault](http://bit.ly/VaultPlugin).
Below is more information about Treasure Chests, how to use them, and how to customize them.

# How Do I Activate Treasure Chests?
In the configuration file, go to the Treasure Chests section and change `Enabled: false` to `Enabled: true`.  
You must restart the server for the changes to take effect.

# Loot
What loot options are available for Treasure Chests?
- Money
- Gadget Ammo
- Gadgets
- Mounts
- Pets
- Morphs
- Suits
- Hats
- Particle Effects

You can change the chance of each loot, if a message should broadcast or not, and for some loot (e.g. ammo), you can specify a maximum amount can be earned. Under each cosmetic item further down in the configuration, you can choose whether it can be found in Treasure Chests or not (`Can-Be-Found-In-Treasure-Chests`).

Money Loot requires [Vault](http://bit.ly/VaultPlugin) and an economy plugin that supports Vault (such as iConomy or Essentials Economy). Ammo Loot requires the [Ammo System](https://github.com/iSach/UltraCosmetics/wiki/Ammo-System) to be enabled. More info about the Ammo System can be found on the [Ammo System page](https://github.com/iSach/UltraCosmetics/wiki/Ammo-System).  

If the requirements for one of the loot options isn't followed, it will simply be disabled. The rest will still work.

# Opening a Chest
To open a chest, you can either click the Treasure Chest item in the main menu, or use the command `/uc treasure <player> <x> <y> <z> <world>` (requires the permission: `ultracosmetics.command.treasure`). In order to open a Treasure Chest, you'll need a free area of 5x5 around you.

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
    center-block: '169:0'
    around-center: '5:0'
    third-blocks: '5:1'
    below-chests: '17:0'
    barriers: '85:0'
    chest-type: NORMAL
    effect: FLAME
```
- `chest-type` can be `NORMAL` or `ENDER`.
- `effect` is the particles that are played upon chest spawning. A list of options can be found at: [http://pastebin.com/CVKkufck](http://pastebin.com/CVKkufck).
- `center-block` is the block in the center of the design that the player stands on.
- `around-center` are the blocks that are around the `center-block`.
- `third-blocks` are the blocks around `around-center`.
- `below-chests` are the blocks below the chests.
- `barriers` are the walls/fences around the chest area.

Here is a diagram that shows most of the options.
![Treasure Chest Diagram](http://puu.sh/m714B/db7700fded.png)
The format for blocks is: `<id>:<data>` (where id is the [item id](http://minecraft-ids.grahamedgecombe.com/) and data is the item variant (for blocks like wood and wool). The `<>`'s should not be included.

# Giving Permissions
Permissions are given with a command. By default, it's the command to add permissions with the [PermissionsEx](http://dev.bukkit.org/bukkit-plugins/permissionsex/) plugin. If you use a different plugin, change the command at the bottom of the Treasure Chest section labeled `Permission-Add-Command`.  
`Permission-Add-Command: pex user %name% add %permission%`
- `%name%` is the player's username.
- `%permission%` is the permission being added.

In [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) the command is 'lp user %name% permission set %permission% true [server] [world]' (last two arguments are not necessary).

# FAQ
**Q:** Can you do it like Mineplex?  
**A:** No, but you can utilize the `/uc treasure <player> <x> <y> <z> <world>` command, which teleports the player to coords and opens a Treasure Chest for them.  

**Q:** Can I add custom loot?  
**A:** You can add custom loots that execute a command upon reception.

**Q:** The permission isn't being given.  
**A:** You need to configure the permission command as explained above!  

**Q:** I get a "Nothing" item.  
**A:** It means you already have permission to everything, and that money and ammo loot are disabled.  

**Q:** I get only money and/or ammo.  
**A:** Same as above, but money and/or ammo loots are enabled.