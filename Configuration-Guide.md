When you install the plugin for the first time, you are presented with 3 files; config.yml, holograms.yml and messages.yml. It is worth noticing that whenever the plugin is loaded it iterates through all the values that must be set in both files, so even if you accidentally delete one, all that will happen is that this option/setting will be reset to it's default value. As for holograms.yml, don't touch this file. This is where the holograms are stored once you create them.

Let's start with messages.yml; This file contains every single message HubBasics sends to the players (There are a few more, but these will only be sent to the console/admins). You can edit these messages as you like. This allows you to translate the plugin into any language you want. I dont think there is a lot more to be said about this file, the paths are fairly self explanatory.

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



##"Enabled" and "Load"
####Enabled (Boolean/String list)
This may be a boolean (true or false), corresponding to enabled and disabled, or a list of world names in which the module is enabled.

####Load (Boolean)
This value is found on modules which use a list of world names. If set to false, affected module will NOT load, and vice-versa.

##Items
Items are stored in exactly the same way throughout the configuration file. 

    Type: POTION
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
      OnRightClick:
        Command: kill
        UseConsole: false

####Type ([Material enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html))
Item type
####Amount (Integer)
Amount of item
####Name (String)
Item's display name
####Lore (String list)
This is the item's lore
####Droppable (Boolean)
Whether item can be dropped or not
####SkullOwner (String)
If the item (Type) is a skull, this is where you define the owner

##Commands
These are commands executed when a certain action is performed
###OnInventoryClick
Performed when item is clicked on inside users inventory
####Command (String)
The command, without '/'
####UseConsole (Boolean)
Whether to use console to execute command or not
###OnRightClick
Performed when someone right clicks with item in main hand
####Command (String)
The command, without '/'
####UseConsole (Boolean)
Whether to use console to execute command or not

##Connection_Messages
####Join (String)
Message that is displayed when player joins
####Leave (String)
Message that is displayed when player leaves
####FirstJoin (String)
Message that is displayed when player joins for the first time

##Anti_Void
####Message (String)
Message that is displayed when player falls into void and gets teleported back to spawn

##Jump_Pads
####Force (Double)
Force of jump pads
####Material ([Material enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html))
Material of trigger-block
####RequirePressurePlate (Boolean)
Require stone pressure plate or not

##Double_Jump
####Force (Double)
Force of double jump
####Sound ([Sound enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html))
Sound played when a player double jumps

##Advanced_Motd
####Motds (String list)
List of MOTDs to alter between
####Switchrate (Integer)
How often MOTDs are switched between in seconds

##Command_Override
####Commands (JSON list)
List of overridden commands, permissions required to bypass override and access-denied message

##Automated_Broadcasts
####Messages (String list)
Messages to be broadcasted via chat
####Timing (Integer)
How often a message is broadcasted in seconds
####RandomOrder (Boolean)
Whether or not to broadcast in the same order as the list (Messages)

##Bossbar_Messages
####Messages (String list)
Messages to be broadcasted via bossbar
####Timing (Integer)
How often a message is broadcasted in seconds

##Join_Teleport
####X (Double)
X coordinate
####Y (Double)
Y coordinate
####Z (Double)
Z coordinate
####Yaw (Double)
Yaw coordinate
####Pitch (Double)
World coordinate
####World (String)
World name

##Join_Items
####ClearOnConnect (Boolean)
Clear players inventory on connect
####Items (Item list)
List of items to add to inventory
####AddOnDeath (Boolean)
Add items back on death

##Graphical_Menus
####Menus
#####Title (String)
Menu inventory title
#####Height (Integer)
Height of menu inventory
#####AddToInventory (Boolean)
Add to inventory on connect/death. Requires Join_Items module to be enabled.

