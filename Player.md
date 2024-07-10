Here is the documentation for the `Player` class, adapted to Lua, similar to the format you provided for the `Mobiles` class:

## Overview
```lua
Player.Say(message[, hue[, type[, font]]])
Player.SayParty(message)
Player.SayGuild(message)
Player.SayAlliance(message)
Player.SayWhisper(message)
Player.SayYell(message)
Player.SayChat(message)
Player.SayEmote(message)
Player.UseObject(serial)
Player.UseObjectByType(type)
Player.ClickObject(serial)
Player.Attack(serial)
Player.ToggleFly()
Player.ClearHands(command)
Player.Turn(direction)
Player.Walk(direction)
Player.Run(direction)
Player.Equip(serial)
Player.PickUp(serial)
Player.DropInBackpack()
```
## Variables
- **Serial**: `Integer` - The serial number of the entity.
- **X**: `Integer` - The x-coordinate of the game object's position.
- **Y**: `Integer` - The y-coordinate of the game object's position.
- **Z**: `Integer` - The z-coordinate of the game object's position.
- **PhysicalResistance**: `Integer` - The player's physical resistance.
- **FireResistance**: `Integer` - The player's fire resistance.
- **ColdResistance**: `Integer` - The player's cold resistance.
- **PoisonResistance**: `Integer` - The player's poison resistance.
- **EnergyResistance**: `Integer` - The player's energy resistance.
- **Str**: `Integer` - The player's strength.
- **Dex**: `Integer` - The player's dexterity.
- **Int**: `Integer` - The player's intelligence.
- **Hits**: `Integer` - The player's current health points.
- **HitsMax**: `Integer` - The player's maximum health points.
- **DiffHits**: `Integer` - The difference between the player's maximum and current health points.
- **Stam**: `Integer` - The player's current stamina.
- **MaxStam**: `Integer` - The player's maximum stamina.
- **Mana**: `Integer` - The player's current mana.
- **MaxMana**: `Integer` - The player's maximum mana.
- **Followers**: `Integer` - The number of creatures currently following the player.
- **MaxFollowers**: `Integer` - The maximum number of creatures that can follow the player.
- **Gold**: `Integer` - The amount of gold the player has.
- **IsHidden**: `Boolean` - Indicates whether the player is hidden.
- **Luck**: `Integer` - The player's luck.
- **TithingPoints**: `Integer` - The player's tithing points.
- **Weight**: `Integer` - The player's current weight.
- **MaxWeight**: `Integer` - The player's maximum weight.
- **DiffWeight**: `Integer` - The difference between the player's maximum and current weight.

**Example**
```lua
Messages.Print('Location of myself is x:'..Player.X..' y:'..Player.Y)
```

## Say
```lua
Player.Say(message[, hue[, type[, font]]])
```
**Parameters**<br/>
`message: String value representing the message to say`<br/>
`hue: Optional numeric value representing the hue (default: regular hue)`<br/>
`type: Optional numeric value representing the message type (default: regular message type)`<br/>
`font: Optional numeric value representing the font (default: regular font)`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Say a message with default settings
Player.Say("Hello, world!")

-- Say a message with custom hue, type, and font
Player.Say("Hello, world!", 33, 1, 3)
```

## SayParty
```lua
Player.SayParty(message)
```
**Parameters**<br/>
`message: String value representing the party message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Say a party message
Player.SayParty("Let's regroup at the entrance!")
```

## SayGuild
```lua
Player.SayGuild(message)
```
**Parameters**<br/>
`message: String value representing the guild message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Say a guild message
Player.SayGuild("Guild meeting at 8 PM.")
```

## SayAlliance
```lua
Player.SayAlliance(message)
```
**Parameters**<br/>
`message: String value representing the alliance message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Say an alliance message
Player.SayAlliance("Prepare for the upcoming battle!")
```

## SayWhisper
```lua
Player.SayWhisper(message)
```
**Parameters**<br/>
`message: String value representing the whisper message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Whisper a message
Player.SayWhisper("Keep it secret, keep it safe.")
```

## SayYell
```lua
Player.SayYell(message)
```
**Parameters**<br/>
`message: String value representing the yell message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Yell a message
Player.SayYell("Charge!")
```

## SayChat
```lua
Player.SayChat(message)
```
**Parameters**<br/>
`message: String value representing the chat message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Chat a message
Player.SayChat("Hello everyone.")
```

## SayEmote
```lua
Player.SayEmote(message)
```
**Parameters**<br/>
`message: String value representing the emote message to say`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Emote a message
Player.SayEmote("*waves hello*")
```

## UseObject
```lua
Player.UseObject(serial)
```
**Parameters**<br/>
`serial: Numeric value representing the serial of the object to use`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Use an object by serial
Player.UseObject(123456)
```

## UseObjectByType
```lua
Player.UseObjectByType(type)
```
**Parameters**<br/>
`type: Numeric value representing the type/graphic of the object to use`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Use an object by type
Player.UseObjectByType(3178)
```

## ClickObject
```lua
Player.ClickObject(serial)
```
**Parameters**<br/>
`serial: Numeric value representing the serial of the object to click`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Click an object by serial
Player.ClickObject(123456)
```

## Attack
```lua
Player.Attack(serial)
```
**Parameters**<br/>
`serial: Numeric value representing the serial of the mobile to attack`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Attack a mobile by serial
Player.Attack(123456)
```

## ToggleFly
```lua
Player.ToggleFly()
```
**Parameters**<br/>
`None`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Toggle fly mode for gargoyles
Player.ToggleFly()
```

## ClearHands
```lua
Player.ClearHands(command)
```
**Parameters**<br/>
`command: String value representing the hand(s) to clear ("left", "right", or "both")`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Clear items from both hands
Player.ClearHands("both")
```

## Turn
```lua
Player.Turn(direction)
```
**Parameters**<br/>
`direction: String value representing the direction to turn ("North", "South", "East", "West", "Up", "Down", "Left", "Right")`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Turn the player to the north
Player.Turn("North")
```

## Walk
```lua
Player.Walk(direction)
```
**Parameters**<br/>
`direction: String value representing the direction to walk ("North", "South", "East", "West", "Up", "Down", "Left", "Right")`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Walk the player to the north
Player.Walk("North")
```

## Run
```lua
Player.Run(direction)
```
**Parameters**<br/>
`direction: String value representing the direction to run ("North", "South", "East", "West", "Up", "Down", "Left", "Right")`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- Run the player to the north
Player.Run("North")
```

## Equip
```lua
Player.Equip(serial)
```
**Parameters**<br/>
`Serial: Numeric value representing the entity serial`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
item = Items.FindByType(5486)
Player.Equip(item.Serial)
```

## PickUp
```lua
Player.PickUp(serial)
```
**Parameters**<br/>
`Serial: Numeric value representing the entity serial`

**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
item = Items.FindByType(5486)
Player.PickUp(item.Serial)
```

## DropInBackpack
```lua
Player.DropInBackpack()
```
**Returns**<br/>
`Boolean: True if the action is successful, false otherwise`

**Example**
```lua
-- drops an item in the backpack if holding
Player.DropInBackpack()
```