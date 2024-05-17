# Messages Class Documentation

The `Messages` class provides static methods for displaying messages in the game client. Below are the available methods, their descriptions, and examples of how to use them in Lua.

## Methods

### `Print`

Sends a system message to the client.

#### Parameters

- `message` (dynamic): The message to be printed.
- `args` (dynamic[]): Optional arguments:
  1. `Hue` (ushort): The hue of the message.
  2. `MessageType` (MessageType): The type of message.
  3. `Font` (byte): The font style of the message.
  4. `Unicode` (bool): Whether the message should be printed in Unicode.

#### Returns

- `bool`: `true` if the message was successfully printed, `false` otherwise.

#### Example (Lua)

```lua
if Messages.Print("Hello, world!") then
    Messages.Print("Message printed successfully")
else
    Messages.Print("Failed to print message")
end
```

### `Overhead`

Puts a message in the overhead of the entity.

#### Parameters

- `message` (dynamic): The message to be displayed overhead.
- `args` (dynamic[]): Dynamic arguments:
  1. `Entity Serial` (uint): The serial of the entity.
  2. Optional arguments:
     - `Hue` (ushort): The hue of the overhead message.

#### Returns

- `bool`: `true` if the message was successfully displayed overhead, `false` otherwise.

#### Example (Lua)

```lua
local entitySerial = 123456
if Messages.Overhead("Look out!", entitySerial) then
    Messages.Print("Overhead message displayed successfully")
else
    Messages.Print("Failed to display overhead message")
end
```

These methods provide a way to display various types of messages in the game client, allowing for better communication and interaction within the game world.