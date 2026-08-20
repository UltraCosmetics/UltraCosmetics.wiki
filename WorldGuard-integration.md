UltraCosmetics provides five WorldGuard flags you can use to control where players can use cosmetics and treasure chests.

`uc-affect-players`, when set to `DENY`, prevents players in the region from being affected by other players' cosmetics (for example the Quake Gun gadget or the Pig morph.)

`uc-cosmetics`, when set to `DENY`, prevents players from equipping or using cosmetics while in the area. Cosmetics are also automatically unequipped when entering the region. Also, players in this area cannot be affected by cosmetics, just like with `uc-affect-players`.

`uc-blocked-categories` is a list of cosmetic categories that cannot be used or equipped while in the region. (It's like a more granular version of `uc-cosmetics`.) Valid categories are: `PETS`, `GADGETS`, `EFFECTS`, `MOUNTS`, `MORPHS`, `HATS`, `EMOTES`, `SUITS_HELMET`, `SUITS_CHESTPLATE`, `SUITS_LEGGINGS`, `SUITS_BOOTS`, `PROJECTILE_EFFECTS`, and `DEATH_EFFECTS`. Cosmetics of blocked categories will also be unequipped when entering the region, just like with `uc-cosmetics`.

`uc-treasurechest`, when set to `DENY`, will prevent players from opening the default structure-based treasure chests while in the region. Players can still use the "simple" treasure chest mode, if enabled.

`uc-showroom`, when set to `ALLOW`, will allow players to use cosmetics they haven't unlocked, while in the region. This can be used to allow players to try out cosmetics before buying.

If you don't want UC to link with WorldGuard for any reason, you can disable it in the config under `WorldGuard-Integration`.

## Setting `uc-blocked-categories`

The `uc-blocked-categories` flag is an unusual type of flag in that it has only a certain list of values it allows, and it can contain multiple values. It's a little confusing, but some examples should clear it up.

### Setting blocked categories

Block pets and gadgets from being used in the region `spawn`:
```
/rg flag spawn uc-blocked-categories PETS,GADGETS
```

### Clearing blocked categories

Exactly the same as clearing any other WorldGuard flag:
```
/rg flag spawn uc-blocked-categories
```

### Setting blocked categories to an empty list

This is different than clearing the flag, in that it will override a parent region's blocked categories with an empty list rather than inheriting the parent region's value. The way you do this is simply pass a single comma (`,`) as a value instead of a list of categories. For example, if you wanted to block pets everywhere in the current world except the region `spawn`, you could do these two commands:
```
/rg flag __global__ uc-blocked-categories PETS
/rg flag spawn uc-blocked-categories ,
```

# Troubleshooting

### This message is printed on startup: `WorldGuard is not enabled yet! Is WorldGuard up to date? Is another plugin interfering with the load order?`

This is usually caused by either WorldGuard not starting correctly, Paper breaking load order, or another plugin doing something bad with its dependencies. For example, UltimateStacker is known to break UC's WorldGuard integration by trying to load both before and after WorldGuard, which obviously makes no sense, considering a plugin can only be loaded once.

To fix WorldGuard not starting correctly, ensure you're using the correct version of it for your server (i.e. 6.x for <1.12, 7.x for >1.13)
If the problem is Paper messing with load order, ensure you are not using the startup flag `-Dpaper.useLegacyPluginLoading=true`
If the problem is another plugin messing with dependencies, you should be able to manually remove the problematic `loadbefore` from the offending plugin's `plugin.yml`.