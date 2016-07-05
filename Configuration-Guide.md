When you install the plugin for the first time, you are presented with 3 files; config.yml, holograms.yml and messages.yml. It is worth noticing that whenever the plugin is loaded it iterates through all the values that must be set in both files, so even if you accidentally delete one, all that will happen is that this option/setting will be reset to it's default value. As for holograms.yml, don't touch this file. This is where the holograms are stored once you create them.

Let's start with messages.yml; This file contains every single message HubBasics sends to the players (There are a few more, but these will only be sent to the console). You can edit these messages as you like. This allows you to translate the plugin into any language you want. I dont think there is a lot more to be said about this file, the paths are fairly self explanatory.

When opening config.yml for the first time, this is what you will see:

    Messages:
      Debug: false
    connection_messages:
      Enabled: true
      Join: '&8[&a+&8] &f<displayname> &7joined the game'
      Leave: '&8[&c-&8] &f<displayname> &7quit the game'
      FirstJoin: '&9Welcome to the server, &f<displayname>&9!'
    fixed_weather:
      Enabled:
      - world
      - world_the_end
    keep_food:
      Enabled:
      - world
      - world_the_end
    keep_health:
      Enabled:
      - world
      - world_the_end
    anti_void:
      Enabled:
      - world
      - world_the_end
      Message: '&e<displayname> &9You got teleported to the spawn.'
    jump_pads:
      Enabled:
      - world
      - world_the_end
      Force: 0.3
      Material: REDSTONE_BLOCK
      RequirePressurePlate: false
    double_jump:
      Enabled:
      - world
      - world_the_end
      Force: 0.3
      Sound: ENTITY_BAT_TAKEOFF
    advanced_motd:
      Enabled: true
      Motds:
      - '&aThis server has HubBasics!'
      - '&2Maybe the server owner should change these messages?'
      Switchrate: 20
    command_override:
      Commands:
      - '{"command":"plugin","aliases":"pl","permission":"hubbasics.bypass.plugin","message":"&cYou
        don''t have permission to execute this command"}'
    automated_broadcasts:
      Enabled: false
      Messages:
      - '&3This server uses HubBasics!'
      - '&2This is just an example!'
      Timing: 60
      RandomOrder: false
    bossbar_messages:
      Enabled: true
      Messages:
      - '&3This server uses HubBasics!'
      - '&2This is just an example!'
      Timing: 15

So let's start at the top;

####Messages
Settings related to messages (To change the messages please see messages.yml)
######Debug (Boolean value)
This option allows you to toggle ingame debugging messages. It is not something you really need to worry about, as this     option is intended for developers.

The rest of the options are for the HubBasics modules.
####Connection Messages Module (connection_messages)
The good ol' yellow join and leave messages we all know might get a bit boring. HubBasics allows you to spice them up again, to your liking.
######Enabled (Boolean value)
True for enabled, false for disabled. It enables or disables the entire module.
######Join (String value)
This is the message that will be displayed in the chat when a player joins. <displayname> will be replaced with the players display name, and <name> will be replaced with the players name. It supports default color codes using '&' followed by the character corresponding to the color.
######Leave (String value)
This is the message that will be displayed in the chat when a player leaves. <displayname> will be replaced with the players display name, and <name> will be replaced with the players name. It supports default color codes using '&' followed by the character corresponding to the color.
######FirstJoin (String value)
This is the message that will be displayed in the chat when a player joins for the first time. <displayname> will be replaced with the players display name, and <name> will be replaced with the players name. It supports default color codes using '&' followed by the character corresponding to the color.

####Fixed Weather (fixed_weather)
This module locks the weather to what it's current state is when you enable it.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.

####Keep Food (keep_food)
Locks food level for all players at 100%.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.

####Keep health (keep_health)
Locks health level for all players at 100%.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.

####Anti-void (anti_void)
If a player falls into the void, instead of dying, they are teleported back to the spawnpoint.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.
######Message (String value)
This is the message that will be displayed in the chat when a player falls into the void. <displayname> will be replaced with the players display name, and <name> will be replaced with the players name. It supports default color codes using '&' followed by the character corresponding to the color.

####Jumppads (jump_pads)
Jumppads are a common thing in hubs nowadayas, so of course HubBasics has them.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.
######Force (Double value)
This value controls the force of the jumppads.
######Material ([Material enum value](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html))
The jumppads are triggered when a player steps on a given block. This value defines that block. Case sensitive!
######RequirePressurePlate (Boolean value)
If this is set to true, the jumppads will require a stone pressure plate on top of whatever material you have defined in the setting above.

####Double Jump (double_jump)
With some magical java trickory you can achieve a double jump ability in Minecraft. This allows for some cool parkour courses, among other things.
######Enabled (String list value)
This module will only be enabled in the worlds listed here.
######Force (Double value)
This value controls the force of the secondary jump.
######Sound ([Sound enum value](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html))
The sounds that plays whenever a player uses his/her double jump ability. Case sensitive!

####Advanced MOTD (advanced_motd)
Ever wanted one of those fancy changing MOTDs in the server list? Now you can! Please note that if you are using a BungeeCord proxy and ping_passthrough is not enabled, this MOTD will not be shown.
######Enabled (Boolean value)
True for enabled, false for disabled. It enables or disables the entire module.
######Motds (String list value)
A list of the motds you wish your server to be switching between. It supports default color codes using '&' followed by the character corresponding to the color.
######Switchrate (Integer value)
How often the MOTD switches in seconds.

####Command Override (command_override)
An easy way to block the usage of certain commands, such as /plugins.
######Commands (String list value)
These are the commands you wish to block. It uses a JSON format for input, with a specific set of keys. Here is an example that blocks the /plugin command;

    {"command":"plugin","aliases":"pl","permission":"hubbasics.bypass.plugin","message":"&cYou
    don''t have permission to execute this command"}

Let's break it down:
  Command defines the command to block, in this case "plugin".
  Aliases are the aliases of the command, such as "pl".
  Permission is the permission required to bypass the override and access the command.
  Message is the message that is displayed when you attempt to use the command.

####Automated Broadcasts (automated_broadcasts)
Automated broadcasts in the chat.
######Enabled (Boolean value)
True for enabled, false for disabled. It enables or disables the entire module.
######Messages (String list value)
These are the messages that will be broadcasted in the public chat. It supports default color codes using '&' followed by the character corresponding to the color.
######Timing (Integer value)
The delay between broadcasts in seconds.
######RandomOrder (Boolean value)
Broadcast in a random order or chronological order.

####Boss Bar Messages (bossbar_messages)
Use the boss health bar at the top of the screen to display a message.
######Enabled (Boolean value)
True for enabled, false for disabled. It enables or disables the entire module.
######Messages (String list value)
These are the messages that will be displayed. It supports default color codes using '&' followed by the character corresponding to the color. JSON is also supported here, if you wish to select which color the bar should be. Here is an example:

    {"message":"&2This is just an example!","color":"blue","style":"solid"}

Message is just the message as you would normally put it, with color codes and all.
Color is the color of the bar. It uses the [BarColor enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/boss/BarColor.html).
Style is the style of the bar. It uses the [BarStyle enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/boss/BarStyle.html).
######Timing (Integer value)
How often the bar switches between the messages in seconds.