You can add attribute bonuses to cosmetics that occupy armor slots to balance it for survival servers. (UC v3.2+)

The default config adds two armor points (one chestplate icon) for each hat and emote, and no bonuses for suits:
```yaml
Attribute-Bonus:
  EMOTES:
    GENERIC_ARMOR: 2
  HATS:
    GENERIC_ARMOR: 2
  SUITS_HELMET:
  SUITS_CHESTPLATE:
  SUITS_LEGGINGS:
  SUITS_BOOOTS:
```

For each attribute type you want to increase, add a line with the [Spigot name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) of the attribute. If you just want to add armor points, use the attribute GENERIC_ARMOR. You could also subtract attribute points with a negative number.

Suits do not have attribute bonuses by default because most of them are armor pieces that already have stats. Full list of available attributes: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html

You can also override the values listed here for a specific cosmetic by adding an `Attribute-Bonus` section in its config block. For example, if you want the Diamond Block helmet to have 4 armor points (two chestplate icons) instead of the default 2, and a speed bonus, you could do this:
```yaml
  Diamond:
    # if true, the hat will be enabled.
    Enabled: true
...
    Attribute-Bonus:
      GENERIC_ARMOR: 4
      GENERIC_MOVEMENT_SPEED: 0.2
```