**HubBasics** allows you to create custom items that have execute certain tasks once used. These items are used in the `Chest Menus` and `Join Items` modules.

Each custom item needs a named yaml file on the `Items` folder. By default, HubBasics ships with two files `example-1.yml` and `menu-opener.yml`. The file name is treated as the ID of the item, this ID is the one you would use on the configuration of the `Chest Menus` or `Join Items` modules.

## List of Configurations

A list of all available configurations is available below.

### Material
This property specifies which Material this item represents (like a Compass or a Grass Block). A list of material names can be found at [SpigotMC](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

**Required**: This property is required for all items.

Example:
```yaml
Material: COMPASS
```

### Durability (or Metadata)
The durability of the item or MetaData (In Minecraft, `Wool:1` has `1` as the metadata, which represents orange wool).

Example:
```yaml
Durability: 1
```

### Amount
Number of items on this stack.

Example:
```yaml
Amount: 1
```

### Name
Pretty name for the Item, supports [color codes](https://minecraft.gamepedia.com/Formatting_codes).

Example:
```yaml
Name: '&aMenu Opener'
```

### Description
Description, also known as Lore, a list of strings that goes on the Item's description. Supports [color codes](https://minecraft.gamepedia.com/Formatting_codes).

Example:
```yaml
Description:
  - '&eMy purpose is to open'
  - '&ethe example menu'
  - '&7>Via right click'
```

### Enchantments
List of item Enchantments, in the `NAME:LEVEL` format. A list of available enchantments can be found at [SpigotMC](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html).

Example:
```yaml
Enchantments:
  - DAMAGE_ALL:10
```

### Flags
List of Item Flags, like the `HIDE_ENCHANTS` (for hiding enchantment names). A list of available flags can be found at [SpigotMC](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html)

Example:
```yaml
Flags:
  - HIDE_ENCHANTS
  - HIDE_UNBREAKABLE
```

### Permission
Permission node to receive (`Join Items`) and use this item.

Example:
```yaml
Permission: some.permission.name
```

### AllowDrop
Boolean specifying if the player should be allowed to drop this item from their inventory (or a chest menu).

Example:
```yaml
AllowDrop: false
```

### AllowMove
Boolean specifying if the player should be allowed to move this item around in their inventory (or a chest menu).

Example:
```yaml
AllowMove: false
```

### Slot
Specifies which slot this item should be placed on, this number has to be relative to where the item will be placed.

List of Inventory Numbers:
- [Player Inventories](https://gamepedia.cursecdn.com/minecraft_gamepedia/thumb/b/b2/Items_slot_number.png/300px-Items_slot_number.png)
- [Chest Inventories](https://wiki.vg/images/thumb/b/bb/DoubleChest-slots.png/300px-DoubleChest-slots.png)

**TIP**: Using `-1` here will make the item be _added_ to the inventory, instead of _replacing_ the item at the specific slot.

Example:
```yaml
Slot: 5
```

### Unbreakable
Boolean specifying if this item has the `Unbreakable` attribute.

Example:
```yaml
Unbreakable: true
```

### Run Commands
Toggle of where/how this item will trigger the executable commands.

| Name         | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Inventory    | Trigger commands when the player clicks on this item in their inventory.    |
| LeftClick    | Trigger commands when the player left clicks with this item in their hand.  |
| RightClick   | Trigger commands when the player right clicks with this item in their hand. |
| AllowOffhand | Enables `RightClick` and `LeftClick` for the OffHand. [`1.9+`]              |

Example:
```yaml
RunCommands:
  AllowOffhand: false
  Inventory: false
  LeftClick: false
  RightClick: true
```

### Commands
List of commands this item will run once it is triggered.

Modifiers are supported here as well as [color codes](https://minecraft.gamepedia.com/Formatting_codes) and placeholders.

List of Modifiers:
- **"none"**: Without specifying a modifier, this command will be ran by the player normally.
- `op`: This modifier runs the command as server Operator.
- `console`: This modifier runs the command on the server console.
- `msg`: This modifier sends a customizable message to the player.
- `warp`: Teleports the player to a HubBasics Warp.
- `server`: Transfers a player to another server (Requires BungeeCord).
- `open`: Opens a Chest Menu.

Example:
```yaml
Commands:
  - 'me hi' # Executes a command as the player
  - 'op:say Hi' # Executes a command as OP
  - 'console:say Hello' # Executes a command as the console
  - 'msg:CUSTOM_MESSAGE' # Sends a message to the player from the HubBasics Messages file.
  - 'msg:&aHello There &c${Player.Name}&a!' # Sends a custom message.
  - 'warp:Default'  # Warps to a HubBasics location
  - 'server:Lobby'  # Transfers the player to another Bungee server
  - 'open:MenuName' # Opens a Menu
```