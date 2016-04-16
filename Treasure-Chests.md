# Treasure Chests!

Treasure Chests... I receive a lot of questions about them like every day.

For people who don't know what Treasure Chests are, it's a system similar to CS:GO cases, you get random things by buying a key and opening a Chest.

Now in 2.0, they can work without Vault or Ammo System so I receive already less questions every day but
here are informations about it, how to use them, how to customize them.

# How to activate Treasure Chests?

Simply go in config, search for Treasure Chests and turn them on by changing
'Enabled: false'
to
'Enabled: true'

Then restart or reload.

# Loots
First, what are the loots?
- Money
- Gadget Ammo
- Gadget
- Mount
- Pet
- Morph
- Suit
- Hat
- Particle Effects.

You can change in configuration the chance of each loot, if it should broadcast a message or not, for 
some loots the max that can be gotten etc.
You can also configure for each cosmetic if it can be found in Treasure Chests or not.

Money Loot requires Vault (http://bit.ly/VaultPlugin) and so an economy plugin like economy or Essentials Economy.
Ammo Loot requires Ammo System, for more infos about Ammo System go look on Ammo System page.
If you do not have the requirements for one of these loots, they will simply be disabled, but the rest will work.

# Opening a chest
To open a chest, you can open by clicking on the chest on the main menu or use the command
/uc treasure <player> <x> <y> <z> <world>
Which requires permission ultracosmetics.command.treasure
You need a free area of 5x5 around you.

# Treasure Keys
You need a key to open a chest, there are 3 ways to get a key.
Either opening the key purchase menu:
  Either in the main menu, or /uc menu buykey
Either being given one with command /uc give key <amount> [player]

# Customizing Treasure Chests Designs.

You can customize Treasure Chests designs, not with schematics but within the config.
At the bottom of the Treasure Chests section, you'll find a Design section with the templates.
You can delete the ones you don't want, add news, modify as you want!
Example of how it works.
`  Designs:
    Classic:
      center-block: '169:0'
      around-center: '5:0'
      third-blocks: '5:1'
      below-chests: '17:0'
      barriers: '85:0'
      chest-type: NORMAL
      effect: FLAME`
Here is for example the classic design.

Chest Type is NORMAL or ENDER
Effect is the particles played on Chest spawning. complete list: http://pastebin.com/CVKkufck

About the rest, here is a diagram:
![](http://puu.sh/m714B/db7700fded.png)
You choose the block like this: <id>:<data>
without the <>'s of course.

# Permission giving

The plugin gives permission with a command. This command can be customized in the bottom of Treasure Chests

# FAQ

Q: Can you do like Mineplex?
A: No, but you can use the command which teleports the player to coords and opens a chest there.

Q: Can I add custom loots?
A: Not yet, but it's planned. I didn't have time to add them to 2.0 but should come really soon.

Q: Permission is not given?
A: You need to configure the permission as explained just above!

Q: I get a Nothing item.
A: It means you have already permission to everything and that Money Loot and Ammo loots are disabled.

Q: I get only money and/or ammo.
A: Same as above but Money loot and/or ammo loots are enabled. Can also happen when Vault is still on server, but it wasn't planned to be like that, it shouldn't give money at all if money loot is enabled and it should give the Nothing Item. But if you're getting only money, it means you have everything.