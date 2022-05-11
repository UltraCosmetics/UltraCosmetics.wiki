- [Q: The plugin doesn't load, it's red. Why?](#q-the-plugin-doesnt-load-its-red-why)
- [Q: What are the permissions?](#q-what-are-the-permissions)
- [Q: How can I get help/report bugs/request features?](#q-how-can-i-get-helpreport-bugsrequest-features)
- [Q: How do I add/remove the ender chest from everyone's hotbars?](#q-how-do-i-addremove-the-ender-chest-from-everyones-hotbars)
- [Q: I only get money from treasure chests. What's up?](#q-i-only-get-money-from-treasure-chests-whats-up)
- [Q: How can I make it so players teleport to a specific spot when opening a treasure chest?](#q-how-can-i-make-it-so-players-teleport-to-a-specific-spot-when-opening-a-treasure-chest)
- [Q: Where is the reload command?](#q-where-is-the-reload-command)

## Q: The plugin doesn't load, it's red. Why?
**A:** Ensure you're using a supported version of Spigot (1.8.8, 1.12.2, 1.16.5, 1.17.1, or 1.18.2). Also check that there are no errors in the console. If you can't resolve the errors yourself, please drop into the [Discord server](https://discord.gg/UKAnmXC).

## Q: What are the permissions?
**A:** The most up-to-date list can be found in the UC plugin folder on your server, but you can also check the [wiki page](https://github.com/iSach/UltraCosmetics/wiki/Permissions) or http://bit.ly/PermsUC.

## Q: How can I get help/report bugs/request features?
**A:** For requesting features, use the [Issues](https://github.com/iSach/UltraCosmetics/issues) tab. For support or bug reports, join the [UC Discord server](https://discord.gg/UKAnmXC). Asking in the #english channel will likely get you the fastest support, but there are also French and Spanish support channels.

## Q: How do I add/remove the ender chest from everyone's hotbars?
**A:** In `config.yml`, under the `Menu-Item` section, set `Enabled` to `true` (or `false` if you want to disable it), and restart the server. Then you can use `/uc menu main` to open the UltraCosmetics main menu.

## Q: I only get money from treasure chests. What's up?
**A:** Users that have permission to use every cosmetic, such as with OP, `*` permission, or `ultracosmetics.allcosmetics`, will not be able to win more cosmetics.

## Q: How can I make it so players teleport to a specific spot when opening a treasure chest?
**A:** Set the config options at the path `TreasureChest.Location` (X, Y, Z, World)

## Q: Where is the reload command?
**A:** There currently isn't one, much of UC would need to be rewritten to support that. For now, just restart the server.