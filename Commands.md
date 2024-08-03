- Permissions for everything can be found [[here|Permissions]].
- \<argument\> indicates the argument is required.
- [argument] indicates the argument is optional.

|Command|Permission|Description|Usable in Console?| 
|-------|----------|-----------|------------------|
|/uc menu [menu] [page]|ultracosmetics.command.menu|Opens the specified menu.|No|
|/uc clear [player] [type]|ultracosmetics.command.clear|Clears the cosmetic type supplied for the specified player (or the player who ran the command if no player specified.) Disables all cosmetics for the player if no type is supplied.|Yes|
|/uc gadgets|ultracosmetics.command.gadgets|Toggles gadget use for the player that ran the command.|No|
|/uc selfview|ultracosmetics.command.selfview|Toggles self-view of morphs for the player that ran the command.|No|
|/uc give key \<amount\> \<player\>    or /uc give ammo <gadget> <amount> <player>|ultracosmetics.command.give|Gives the specified amount of treasure keys or gadget ammo to the player.|Yes|
|/uc toggle \<type\> \<cosmetic\> [player]|ultracosmetics.command.toggle|Toggles the cosmetic specified for the player.|Yes|
|/uc treasure [player] [\<x\> \<y\> \<z\>] [world]|ultracosmetics.command.treasure|Opens a treasure chest at the specified location for the player.|Yes|
|/uc treasurenotification|ultracosmetics.command.treasurenotification|Toggles notifications of loot given to other players.|No|
|/uc migrate \<flatfile\|sql\>|ultracosmetics.subcommand.migrate|Moves player data from flatfile to MySQL and vice versa.|Yes|
|/uc reward \<amount\> [player]|ultracosmetics.command.reward|Gives reward(s) as if a treasure chest was used.|Yes|
|/uc reload|ultracosmetics.command.reload|Reloads UC, including settings and messages|Yes|
|/uc update|ultracosmetics.command.update|Updates UltraCosmetics if an update is available.|Yes|