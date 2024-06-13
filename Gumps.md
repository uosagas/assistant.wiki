## Overview
```lua
Gumps.GetByText(text)
Gumps.WaitForGump(gumpSerial, milliseconds)
Gumps.IsActive(gumpSerial)
Gumps.PressButton(gumpSerial, buttonId)
```

## GetByText
```lua
Gumps.GetByText(text)
```
**Parameters**<br/>
`text: String value of the text to search for in gumps`

**Returns**<br/>
`Numeric: the serial of the gump containing the text, or 0 if not found`

**Example**
```lua
-- Get the serial of the gump containing the text 'Welcome'
local gumpSerial = Gumps.GetByText('Welcome')
if gumpSerial ~= 0 then
    Messages.Print('Gump found with serial: ' .. gumpSerial)
else
    Messages.Print('Gump not found')
end
```

## WaitForGump
```lua
Gumps.WaitForGump(gumpSerial, milliseconds)
```
**Parameters**<br/>
`gumpSerial: Numeric value of the gump serial to wait for`<br/>
`milliseconds: Numeric value in milliseconds to wait`

**Returns**<br/>
`Boolean: true if the gump is found within the time limit, false otherwise`

**Example**
```lua
-- Wait for a gump with a specific serial for up to 2 seconds
local gumpSerial = 123456
if Gumps.WaitForGump(gumpSerial, 2000) then
    Messages.Print('Gump found')
else
    Messages.Print('Gump not found')
end
```

## IsActive
```lua
Gumps.IsActive(gumpSerial)
```
**Parameters**<br/>
`gumpSerial: Numeric value of the gump serial to check`

**Returns**<br/>
`Boolean: true if the gump is active, false if not`

**Example**
```lua
-- Check if a gump with a specific serial is active
local gumpSerial = 123456
if Gumps.IsActive(gumpSerial) then
    Messages.Print('Gump is active')
else
    Messages.Print('Gump is not active')
end
```

## PressButton
```lua
Gumps.PressButton(gumpSerial, buttonId)
```
**Parameters**<br/>
`gumpSerial: Numeric value of the gump serial containing the button`<br/>
`buttonId: Numeric value of the button to press`

**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
-- Press a button on a gump
local gumpSerial = 123456
local buttonId = 1
if Gumps.PressButton(gumpSerial, buttonId) then
    Messages.Print('Button pressed successfully')
else
    Messages.Print('Failed to press button')
end
```