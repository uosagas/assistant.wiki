# Player Class Documentation

The `Player` class provides static properties and methods for retrieving information about the player character and interacting with the game world. Below are the available properties, methods, their descriptions, and examples of how to use them in Lua.

## Properties

- `X`: The current X-coordinate of the player.
- `Y`: The current Y-coordinate of the player.
- `Z`: The current Z-coordinate of the player.
- `PhysicalResistance`: The physical resistance of the player.
- `FireResistance`: The fire resistance of the player.
- `ColdResistance`: The cold resistance of the player.
- `PoisonResistance`: The poison resistance of the player.
- `EnergyResistance`: The energy resistance of the player.
- `Str`: The strength attribute of the player.
- `Dex`: The dexterity attribute of the player.
- `Int`: The intelligence attribute of the player.
- `Hits`: The current hit points of the player.
- `HitsMax`: The maximum hit points of the player.
- `DiffHits`: The difference between maximum and current hit points.
- `Stam`: The current stamina points of the player.
- `MaxStam`: The maximum stamina points of the player.
- `Mana`: The current mana points of the player.
- `MaxMana`: The maximum mana points of the player.
- `Followers`: The number of followers the player currently has.
- `MaxFollowers`: The maximum number of followers the player can have.
- `Gold`: The amount of gold the player possesses.
- `IsHidden`: Indicates whether the player character is hidden.
- `Luck`: The luck attribute of the player.
- `TithingPoints`: The tithing points of the player.
- `Weight`: The current weight of the player's backpack.
- `MaxWeight`: The maximum weight capacity of the player's backpack.
- `DiffWeight`: The difference between maximum and current backpack weight.

## Methods

### `Say`

Lets the player character say something in the game world.

#### Parameters

- `message` (dynamic): The message to be said.
- `args` (dynamic[]): Optional arguments:
  1. `Hue` (ushort): The hue of the message.
  2. `MessageType` (MessageType): The type of message.
  3. `Font` (byte): The font style of the message.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.Say("Hello, world!") then
    Messages.Print("Message sent successfully")
else
    Messages.Print("Failed to send message")
end
```

### `SayParty`

Sends a message to the player character's party members.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayParty("I need assistance!") then
    Messages.Print("Party message sent successfully")
else
    Messages.Print("Failed to send party message")
end
```

### `SayGuild`

Sends a message to the player character's guild members.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayGuild("Greetings, guildmates!") then
    Messages.Print("Guild message sent successfully")
else
    Messages.Print("Failed to send guild message")
end
```

### `SayAlliance`

Sends a message to the player character's alliance members.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayAlliance("Greetings, allies!") then
    Messages.Print("Alliance message sent successfully")
else
    Messages.Print("Failed to send alliance message")
end
```

### `SayWhisper`

Sends a whisper message to a specific player.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayWhisper("Are you there?") then
    Messages.Print("Whisper message sent successfully")
else
    Messages.Print("Failed to send whisper message")
end
```

### `SayYell`

Sends a yell message.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayYell("Help!") then
    Messages.Print("Yell message sent successfully")
else
    Messages.Print("Failed to send yell message")
end
```

### `SayChat`

Sends a chat message.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayChat("Hello, everyone!") then
    Messages.Print("Chat message sent successfully")
else
    Messages.Print("Failed to send chat message")
end
```

### `SayEmote`

Sends an emote message.

#### Parameters

- `message` (dynamic): The message to be sent.

#### Returns

- `bool`: `true` if the message was successfully sent, `false` otherwise.

#### Example (Lua)

```lua
if Player.SayEmote("laughs") then
    Messages.Print("Emote message sent successfully")
else
    Messages.Print("Failed to send emote message")
end
```

Feel free to use these properties and methods to interact with the player character in your Lua scripts for various in-game actions and communications.