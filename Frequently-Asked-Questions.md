# Table of contents

- [Q: The plugin doesn't start. Why?](#q-the-plugin-doesnt-start-why)
- [Q: What are the permissions?](#q-what-are-the-permissions)
- [Q: How do I disable the items that fly out of pets (like particles)?](#q-how-do-i-disable-the-items-that-fly-out-of-pets-like-particles)
- [Q: Why can't I see particle effects, death effects, or projectile effects?](#q-why-cant-i-see-particle-effects-death-effects-or-projectile-effects)
- [Q: How do I prevent specific types of cosmetics in specific areas or worlds?]()
- [Q: How do I add/remove the ender chest from everyone's hotbars?](#q-how-do-i-addremove-the-ender-chest-from-everyones-hotbars)
- [Q: I only get money from treasure chests. What's up?](#q-i-only-get-money-from-treasure-chests-whats-up)
- [Q: How can I make it so players teleport to a specific spot when opening a treasure chest?](#q-how-can-i-make-it-so-players-teleport-to-a-specific-spot-when-opening-a-treasure-chest)
- [Q: How can I get help/report bugs/request features?](#q-how-can-i-get-helpreport-bugsrequest-features)

### Q: The plugin doesn't start. Why?
**A:** Ensure you're using a [[supported configuration|Supported-Configurations]]. Also check that there are no errors in the console. If you can't resolve the errors yourself, please drop into the [Discord server](https://discord.gg/PgSXZT37JV).

---

### Q: What are the permissions?
**A:** The most up-to-date list can be found in the UC plugin folder on your server, but you can also check the [[wiki page|Permissions]].

---

### Q: How do I disable the items that fly out of pets (like particles)?
**A:** In the `config.yml`, set `Pets-Drop-Items: false`

---

### Q: Why can't I see particle effects, death effects, or projectile effects?
**A:** You probably have particles set to "minimal" in your client settings. In the pause menu, go to Options -> Video Settings, and click the particles button until it says "Particles: All".

---

### Q: How do I prevent specific types of cosmetics in specific areas or worlds?
**A:** Use UC's WorldGuard flag `uc-blocked-cosmetics`. See the [[wiki page|WorldGuard-integration]] on WorldGuard, and note that each world has a built-in region `__global__` that applies to the entire world.

---

### Q: How do I add/remove the ender chest from everyone's hotbars?
**A:** In `config.yml`, under the `Menu-Item` section, set `Enabled` to `true` (or `false` if you want to disable it), and restart the server. Then you can use `/uc menu` to open the UltraCosmetics main menu.

---

### Q: I only get money from treasure chests. What's up?
**A:** Users that have permission to use every cosmetic, such as with OP, `*` permission, or `ultracosmetics.allcosmetics`, will not be able to win more cosmetics.

---

### Q: How can I make it so players teleport to a specific spot when opening a treasure chest?
**A:** Set the config options at the path `TreasureChest.Location` (X, Y, Z, World)

---

### Q: How can I get help/report bugs/request features?
**A:** For requesting features, use the [Issues](https://github.com/UltraCosmetics/UltraCosmetics/issues) tab. For support or bug reports, join the [UtraCosmetics Discord server](https://discord.gg/PgSXZT37JV). Asking in the #english channel will likely get you the fastest support, but there are also French, Spanish, and Russian support channels.