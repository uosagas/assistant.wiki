# Player Class Documentation

The `Player` class provides static methods for accessing and controlling the player character. Below are the available methods, their descriptions, and examples of how to use them in Lua.

## Properties

- `X`: The X-coordinate of the player character.
- `Y`: The Y-coordinate of the player character.
- `Z`: The Z-coordinate of the player character.
- `PhysicalResistance`: The physical resistance of the player character.
- `FireResistance`: The fire resistance of the player character.
- `ColdResistance`: The cold resistance of the player character.
- `PoisonResistance`: The poison resistance of the player character.
- `EnergyResistance`: The energy resistance of the player character.
- `Str`: The strength attribute of the player character.
- `Dex`: The dexterity attribute of the player character.
- `Int`: The intelligence attribute of the player character.
- `Hits`: The current hit points of the player character.
- `HitsMax`: The maximum hit points of the player character.
- `DiffHits`: The difference between maximum hit points and current hit points.
- `Stam`: The current stamina of the player character.
- `MaxStam`: The maximum stamina of the player character.
- `Mana`: The current mana of the player character.
- `MaxMana`: The maximum mana of the player character.
- `Followers`: The number of followers the player character has.
- `MaxFollowers`: The maximum number of followers the player character can have.
- `Gold`: The amount of gold the player character possesses.
- `IsHidden`: Indicates whether the player character is hidden.
- `Luck`: The luck attribute of the player character.
- `TithingPoints`: The tithing points of the player character.
- `Weight`: The current weight carried by the player character.
- `MaxWeight`: The maximum weight the player character can carry.
- `DiffWeight`: The difference between maximum weight and current weight.

## Methods

### `Say`

Lets the player character say something.

#### Parameters

- `message` (string): The message to be said.
- `args` (dynamic[]): Optional arguments:
  1. `Hue` (ushort): The hue of the message.
  2. `MessageType` (MessageType): The type of message.
  3. `Font` (byte): The font of the message.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.Say("Hello, world!", 33, MessageType.Regular, 5)
```

---

### `SayParty`

Sends a message to the player character's party.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayParty("Heal me, please!")
```

---

### `SayGuild`

Sends a message to the player character's guild.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayGuild("Need assistance at dungeon entrance!")
```

---

### `SayAlliance`

Sends a message to the player character's alliance.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayAlliance("Prepare for battle!")
```

---

### `SayWhisper`

Sends a whisper message.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayWhisper("Are you there?")
```

---

### `SayYell`

Sends a yell message.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayYell("Help!")
```

---

### `SayChat`

Sends a chat message.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayChat("Anybody knows the way out?")
```

---

### `SayEmote`

Sends an emote message.

#### Parameters

- `message` (string): The message to be sent.

#### Returns

- `bool`: `true` if the message is successfully sent, `false` otherwise.

#### Example (Lua)

```lua
Player.SayEmote("laughs")
```

---

### `UseObject`

Uses an object by its server serial.

#### Parameters

- `serial` (uint): The server serial of the object to be used.

#### Returns

- `bool`: `true` if the object is successfully used, `false` otherwise.

#### Example (Lua)

```lua
Player.UseObject(123456)
```

---

### `ClickObject`

Clicks on an object by its server serial.

#### Parameters

- `serial` (uint): The server serial of the object to be clicked.

#### Returns

- `bool`: `true` if the object is successfully clicked, `false` otherwise.

#### Example (Lua)

```lua
Player.ClickObject(123456)
```

---

### `Attack`

Initiates an attack on a mobile by its server serial.

#### Parameters

- `serial` (uint): The server serial of the mobile to be attacked.

#### Returns

- `bool`: `true` if the attack is successfully initiated, `false` otherwise.

#### Example (Lua)

```lua
Player.Attack(123456)
```

---

### `ToggleFly`

Toggles flying mode for the player character (Gargoyle race only).

#### Returns

- `bool`: `true` if flying mode is successfully toggled, `false` otherwise.

#### Example (Lua)

```lua
Player.ToggleFly()
```

---

### `ClearHands`

Clears the player character's hands by putting equipped items into the backpack.

#### Parameters

- `command` (string): The command indicating which hand(s) to clear ("left", "right", "both").

#### Returns

- `bool`: `true` if the hands are successfully cleared, `false` otherwise.

#### Example (Lua)

```lua
Player.ClearHands("both")
```

---

### `Turn`

Turns the player character in a specific direction.

#### Parameters

- `direction` (string): The direction to turn ("North", "South", "East", "West").

#### Returns

- `bool`: `true` if the player character is successfully turned, `false` otherwise.

#### Example (Lua)

```lua
Player.Turn("North")
```

---

### `Walk`

Moves the player character in a specific direction.

#### Parameters

- `direction` (string): The direction to walk ("North", "South", "East", "West").

#### Returns

- `bool`: `true` if the player character successfully starts walking, `false` otherwise.

#### Example (Lua)

```lua
Player.Walk("East")
```

---

### `Run`

Makes the player character run in a specific direction.

#### Parameters

- `direction` (string): The direction to run ("North", "South", "East", "West").

#### Returns

- `bool`: `true` if the player character successfully starts running, `false` otherwise.

#### Example (Lua)

```lua
Player.Run("South")
```

## Note

Please ensure that all necessary libraries and dependencies are properly imported and initialized before using these methods.