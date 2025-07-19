UltraCosmetics currently supports a few types of custom cosmetics, added through `custom_cosmetics.yml`. Each section here has an example for one custom cosmetic, but you can add more by simply adding more sections under the cosmetic type section, for example:
```yaml
Hats: # Base config section
    BarrelHat:
        url: <...>
    HatOfChest:
        url: <...>
    CraftingTable:
        url: <...>
    <and so on>
```

## Hats

Hats are simple, you just need the `textures.minecraft.net` URL of the hat. Some Minecraft heads sites will give you this directly, for example [minecraft-heads.com](https://minecraft-heads.com). You can find a texture URL from a player directly too, but it's a little more difficult. See [[here|Retrieve-a-player's-skin-texture-URL]] for how to do that.

Once you have the texture URL, remove the last slash and everything before, so you end up with just the data at the end, like `74d1e08b0bb7e9f590af27758125bbed1778ac6cef729aedfcb9613e9911ae75`. Pick out an internal name for it, which should be alphanumeric only and 32 characters or less. (The display name can be customized separately.) Now you can assemble the hat section:
```yaml
Hats: # Base config section in custom_cosmetics.yml
    Thinkofdeath: # Chosen name
        url: 74d1e08b0bb7e9f590af27758125bbed1778ac6cef729aedfcb9613e9911ae75
```

Alternatively, instead of using a skull, you can use a block with optional custom model data. Here's an example with custom model data:

```yaml
CarvedPumpkinBlock:
    # 'type' should be the material name of the hat. If not present (like in the above example,) 'PLAYER_HEAD' is assumed.
    type: CARVED_PUMPKIN
    # 'custom-model-data' should be the custom model data of the hat. If not present, 0 is assumed.
    custom-model-data: 10
```

That's it! Once you restart/reload UC, it'll generate messages for it in your messages file, so you can customize as needed.

## Emotes

Emotes are very similar to hats, but with multiple textures since they're animated. The first option is `ticksPerFrame`. 20 ticks is 1 second, so a value of 2 will switch textures 10 times per second. After that, all you need is the list of texture URLs, and again the internal name of the emote. For example:
```yaml
Emotes: # Base config section in custom_cosmetics.yml
    DealWithItCustom: # Chosen name
        ticksPerFrame: 2
        urls:
        - 72bb8ba79648718fe80687ed4df2b9e284e732583e05658e227efd7fdf80f4
        - 29b5b1f2c92a1283456f608b29ec3617191aba2bd31bd4b4b08e6cba6806227
        - 7959ef5fabb3f83fb19bba6ca67bb97758eec60235cf46e71d834b237337c4
        - 6313411e97963d104322218967a85a5d691330bad5f7192e3781d9565ebbdf
        - fa3f7f2f6970d32db284261520c8c441fe4b3268ac0c99aeb4a5248656bd
```
Again, it'll generate messages in your messages file after first load, so you can customize it.

## Pets

Pets are a little different, in that you can't create completely new pets, only customize existing pets. This is because many pets have slightly different ways that their AI needs to be set up, and many pets that don't exist currently are missing because they don't work.

The available properties for pets are `type`, `item`, and `customization`. `type` will be the entity type. As mentioned, only pet types listed below will work, but [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)'s the list of values for reference. `item` will be the item that the pet drops, if enabled, as well as its icon in the pets menu. See [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) for valid values.

Finally, the `customization` parameter depends on what pet type you're customizing:

- **Axolotl**: specify a color, options are (BLUE, CYAN, GOLD, LUCY, WILD)
- **Cat**: style, options are (ALL_BLACK, BLACK, BRITISH_SHORTHAIR, CALICO, JELLIE, PERSIAN, RAGDOLL, RED, SIAMESE, TABBY, WHITE)
- **Creeper**: charged, options are (true)
- **Enderman**: held item, options are any valid block\*\*
- **Fox**: fox type, options are (RED, SNOW)
- **Frog**: frog type (controls color) options are (COLD, TEMPERATE, WARM)
- **Goat**: left horn, right horn, and screaming, (true/false separated by ':') for example a screaming goat with no horns would be "false,false,true"
- **Horse**: color and style, separated by ':'. Options for color are (BLACK, BROWN, CHESTNUT, CREAMY, DARK_BROWN, GRAY, WHITE), options for style are (BLACK_DOTS, NONE, WHITE, WHITE_DOTS, WHITEFIELD)
- **Iron Golem**: held item, options are any item\*\* with optional custom model data separated by ':'
- **Llama**: color and optionally carpet, separated by ':', color options are (BROWN, CREAMY, GRAY, WHITE) and carpet options are technically any valid block\*\*, but carpets are standard.
- **Mooshroom**: variant, options are (BROWN, RED)
- **Panda**: personality, options are (AGGRESSIVE, BROWN, LAZY, NORMAL, PLAYFUL, WEAK, WORRIED)
- **Parrot**: color, options are (BLUE, CYAN, GRAY, GREEN, RED)
- **Sheep**: color, options are any valid dye color\*.
- **Slime**: size, options are any number 1 to 127. (4 is the largest that spawns naturally.)
- **Snowman**: sheared (no pumpkin), options are (true).
- **Villager**: biome and profession, separated by ':'. Biome options: (DESERT, JUNGLE, PLAINS, SAVANNA, SNOW, SWAMP, TAIGA), profession options: (ARMORER, BUTCHER, CARTOGRAPHER, CLERIC, FARMER, FISHERMAN, FLETCHER, LEATHERWORKER, LIBRARIAN, MASON, NITWIT, NONE, SHEPHERD, TOOLSMITH, WEAPONSMITH)
- **Wolf**: collar color* and variant, separated by ':'. Options for variant are ASHEN, BLACK, CHESTNUT, PALE, RUSTY, SNOWY, SPOTTED, STRIPED, WOODS

\* Valid dye colors: (BLACK, BLUE, BROWN, CYAN, GRAY, GREEN, LIGHT_BLUE, LIGHT_GRAY, LIME, MAGENTA, ORANGE, PINK, PURPLE, RED, WHITE, YELLOW)

\*\* Valid blocks/items: [link](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

With that out of the way, here's how you put it together:
```yaml
Pets: # Base config section in custom_cosmetics.yml
    ExamplePet: # Internal name for the pet. Same rules as hats.
        type: AXOLOTL # The entity type
        item: AXOLOTL_BUCKET # The pet's item
        customization: BLUE # Whatever customization you want from the above list
```

## Suits

Start with the internal name of the cosmetic. The same rules apply.
Then, add a section for Helmet, Chestplate, Leggings, and Boots (all are required.)

The sections should be filled out according to XItemStack format: https://github.com/CryptoMorin/XSeries/wiki/XItemStack

For example, this is an example of an enchanted netherite suit but with a dark gray leather chestplate:
```yaml
Netherite: # Choose an internal name
    Helmet: # Should appear exactly like this
        # 'material' should be the material name of the helmet.
        material: NETHERITE_HELMET
        # 'enchants' should be a list of enchantments in the format "enchantment: level"
        enchants:
        - PROTECTION: 4
    Chestplate:
        material: LEATHER_CHESTPLATE
        # 'color' should be a list of RGB values, like '31, 31, 31' for dark gray
        color: 31, 31, 31
    Leggings:
        material: NETHERITE_LEGGINGS
        enchants:
        - PROTECTION: 4
    Boots:
        material: NETHERITE_BOOTS
        enchants:
        - PROTECTION: 4
```

Once the suit is loaded, you will be able to change the display name and description in the messages file.