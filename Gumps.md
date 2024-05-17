# Gumps Class Documentation

The `Gumps` class provides static methods for interacting with UI gumps in the framework. Below are the available methods, their descriptions, and examples of how to use them in Lua.

## Methods

### `GetByText`

Finds a gump by searching for a specific text within its controls.

#### Parameters

- `text` (string): The text to search for within the gump's controls.

#### Returns

- `uint`: The server serial of the gump containing the specified text, or `0` if no matching gump is found.

#### Example (Lua)

```lua
local gumpSerial = Gumps.GetByText("Example Text")
if gumpSerial ~= 0 then
    print("Gump found with serial: " .. gumpSerial)
else
    print("Gump not found")
end
```

### `WaitForGump`

Waits for a gump with the specified server serial to appear within a given timeout period.

#### Parameters

- `gumpSerial` (uint): The server serial of the gump to wait for.
- `milliseconds` (int): The maximum time to wait in milliseconds.

#### Returns

- `bool`: `true` if the gump appeared within the timeout period, `false` otherwise.

#### Example (Lua)

```lua
local gumpSerial = 123456
local timeout = 5000  -- 5 seconds

if Gumps.WaitForGump(gumpSerial, timeout) then
    print("Gump appeared within the timeout period")
else
    print("Gump did not appear within the timeout period")
end
```

### `IsActive`

Checks if a gump with the specified server serial is currently active.

#### Parameters

- `gumpSerial` (uint): The server serial of the gump to check.

#### Returns

- `bool`: `true` if the gump is active, `false` otherwise.

#### Example (Lua)

```lua
local gumpSerial = 123456

if Gumps.IsActive(gumpSerial) then
    print("Gump is active")
else
    print("Gump is not active")
end
```

### `PressButton`

Simulates pressing a button on a gump.

#### Parameters

- `gumpSerial` (uint): The server serial of the gump containing the button.
- `buttonId` (int): The ID of the button to press.

#### Returns

- `bool`: `true` if the button press was successful, `false` otherwise.

#### Example (Lua)

```lua
local gumpSerial = 123456
local buttonId = 1

if Gumps.PressButton(gumpSerial, buttonId) then
    print("Button pressed successfully")
else
    print("Failed to press button")
end
```

## Additional Notes

- Ensure that the framework's UIManager and GameActions are properly initialized and available before calling these methods.
- The `WaitForGump` method includes a delay mechanism to periodically check for the gump's appearance, which might be useful in scenarios where gumps are loaded asynchronously.

Feel free to integrate these methods into your Lua scripts as part of the larger framework for enhanced gump manipulation and interaction.