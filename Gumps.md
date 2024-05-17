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
    Messages.Print("Gump found with serial: " .. gumpSerial)
else
    Messages.Print("Gump not found")
end
```

---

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
    Messages.Print("Gump appeared within the timeout period")
else
    Messages.Print("Gump did not appear within the timeout period")
end
```

---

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
    Messages.Print("Gump is active")
else
    Messages.Print("Gump is not active")
end
```

---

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
    Messages.Print("Button pressed successfully")
else
    Messages.Print("Failed to press button")
end
```

---