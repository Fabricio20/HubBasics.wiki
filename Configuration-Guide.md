When you install the plugin for the first time, you are presented with 3 files; config.yml, holograms.yml and messages.yml. It is worth noticing that whenever the plugin is loaded it iterates through all the values that must be set in both files, so even if you accidentally delete one, all that will happen is that this option/setting will be reset to it's default value. As for holograms.yml, don't touch this file. This is where the holograms are stored once you create them.

Let's start with messages.yml; This file contains every single message HubBasics sends to the players (There are a few more, but these will only be sent to the console). You can edit these messages as you like. This allows you to translate the plugin into any language you want. I dont think there is a lot more to be said about this file, the paths are fairly self explanatory.

When opening config.yml for the first time, this is what you will see:

    Messages:
      Debug: false
    Bungeecord: false
    Hub:
      CommandsEnabled: true
      Location:
        Server: none
        X: 0
        Y: 0
        Z: 0
        Yaw: 0
        Pitch: 0
        World: world
    Connection_Messages:
      Enabled: true
      Join: '&8[&a+&8] &f<displayname> &7joined the game'
      Leave: '&8[&c-&8] &f<displayname> &7quit the game'
      FirstJoin: '&9Welcome to the server, &f<displayname>&9!'
    Fixed_Weather:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
    Keep_Food:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
    Keep_Health:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
    Anti_Void:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
      Message: '&e<displayname> &9You got teleported to the spawn.'
    Jump_Pads:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
      Force: 5
      Material: REDSTONE_BLOCK
      RequirePressurePlate: false
    Double_Jump:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
      Force: 0.3
      Sound: ENTITY_BAT_TAKEOFF
    Advanced_Motd:
      Enabled: false
      Motds:
      - '&aThis server has HubBasics!'
      - '&2Maybe the server owner should change these messages?'
      Switchrate: 20
    Command_Override:
      Load: false
      Commands:
      - '{"command":"plugin","aliases":"pl","permission":"hubbasics.bypass.plugin","message":"&cYou
        don''t have permission to execute this command"}'
    Automated_Broadcasts:
      Enabled: false
      Messages:
      - '&3This server uses HubBasics!'
      - '&2This is just an example!'
      Timing: 60
      RandomOrder: false
    Bossbar_Messages:
      Enabled: false
      Messages:
      - '&3This server uses HubBasics!'
      - '&2This is just an example!'
      Timing: 15
    Join_Teleport:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
      X: 0
      Y: 0
      Z: 0
      Yaw: 0
      Pitch: 0
      World: world
    Join_Items:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end
      ClearOnConnect: true
      Items:
      - Type: DIAMOND_SWORD
        Amount: 1
        Name: §cThis is just an example
        Enchantments:
          DAMAGE_ALL: 2
        Droppable: true
      - Type: GOLD_AXE
        Amount: 1
        Name: §aPlease edit the config.yml
        Enchantments:
          DURABILITY: 1
        Droppable: true
        Commands:
          OnRightClick:
            Command: kill
            UseConsole: false
      - Type: POTION
        Amount: 1
        Name: '§3Items use our custom item serialization! NB: Still in BETA!'
        Lore:
        - §7Yay, you can even add lore!
        - §aMake it fancy :)
        Droppable: true
        Commands:
          OnInventoryClick:
            Command: say Hello! I am an example!
            UseConsole: true
      AddOnDeath: true
    Graphical_Menus:
      Load: false
      Menus:
      - Title: §aThis is another example
        Height: 5
        AddToInventory: false
        Item:
          Type: ANVIL
          Amount: 1
          Droppable: true
        Contents:
          '14':
            Type: GOLD_BLOCK
            Amount: 1
            Name: §cYou can add as many as you want!
            Droppable: true
            Commands:
              OnInventoryClick:
                Command: me just tested the cool new HubBasics menu API!
                UseConsole: false
          '10':
            Type: DIAMOND_BLOCK
            Amount: 1
            Name: §cAll items use the same syntax!
            Droppable: true
            Commands:
              OnInventoryClick:
                Command: kill
                UseConsole: false
          '18':
            Type: IRON_BLOCK
            Amount: 1
            Name: §eWanna create a 100% custom server menu?
            Droppable: true
            Commands:
              OnInventoryClick:
                Command: server SERVER_NAME_HERE
                UseConsole: false
          '22':
            Type: EMERALD_BLOCK
            Amount: 1
            Name: §3This system is still in BETA!
            Lore:
            - §fPlease report bugs quickly so we can fix them!
            Droppable: true
            Commands:
              OnInventoryClick:
                Command: me needs to edit the config file :)
                UseConsole: false
    Warps:
      Load: false
      Enabled:
      - pvCore_HUB
      - pvCore_HUB_the_end



You might notice that some of the keys repeat themselves, most commonly "Enabled" and "Load".
####Enabled (Boolean/String list)
This is either true or false, corresponding to enabled and disabled, or a list of world names in which the module is enabled.

####Load (Boolean)
This value is found on modules which use a list of world names. If set to false, affected module will NOT load, and vice-versa.

Now, let's get into the specifics of what each variable does;

##Messages
####Debug (Boolean)
Enables or disables debug messages, and is intended for developers.

##Anti_Void
####Message (String)
Message that is sent to player when module is triggered.

##Jump_Pads
####Force (Double)
Force of the jump pads.
####Material ([Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html))
The material on which a player has to step on for the module to be triggered.
####RequirePressurePlate (Boolean)
If enabled, a stone pressure plate will be required on top of the given material.

##Double_Jump
####Force (Double)
Force of the double jump.
####Sound ([Sound](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html))
Sound played when module is triggered.

##Advanced_Motd
####Motds (String list)
All motds to be alternating between. Supports default color codes using '&'.
####Switchrate (Integer)
How often module switches to next MOTD in seconds.

##Command_Override
####Commands (String list)
Blocked commands using the JSON format.

    {"command":"plugin","aliases":"pl","permission":"hubbasics.bypass.plugin","message":"&cYou
    don''t have permission to execute this command"}

Command defines the command to block, in this case "plugin". Aliases are the aliases of the command, such as "pl". Permission is the permission required to bypass the override and access the command. Message is the message that is displayed when you attempt to use the command.

##Automated_Broadcasts
####Messages (String list)
List of all broadcasts. Supports default color codes using '&'.
####Timing (Integer)
How often a message is sent in seconds.
####RandomOrder (Boolean)
Whether or not to randomize the order the messages are sent in.

##Bossbar_Messages
####Messages (String list)
List of all messages. Supports default color codes using '&'.
####Timing (Integer)
How often module switches between messages in seconds.


THIS IS A WORK IN PROGRESS! It's currently a quarter past 5 AM, I'm going to sleep and will finish this tomorrow.
  - Mister_2