# Mobiles Class Documentation

The `Mobiles` class provides static methods for finding and filtering mobiles within the game world. Below are the available methods, their descriptions, and examples of how to use them in Lua.

## Methods

### `FindMobileBySerial`

Finds a mobile by its server serial.

#### Parameters

- `serial` (uint): The server serial of the mobile.

#### Returns

- `AssistantMobile`: An object representing the found mobile, or `null` if no mobile is found.

#### Example (Lua)

```lua
local serial = 123456
local mobile = Mobiles.FindMobileBySerial(serial)
if mobile ~= nil then
    Messages.Print("Mobile found: " .. mobile.Name)
else
    Messages.Print("No mobile found with serial " .. serial)
end
```

---

### `FindMobileByType`

Finds a mobile by its graphic type.

#### Parameters

- `graphic` (ushort): The graphic type of the mobile.

#### Returns

- `AssistantMobile`: An object representing the found mobile, or `null` if no mobile is found.

#### Example (Lua)

```lua
local graphic = 0x0190  -- Example graphic
local mobile = Mobiles.FindMobileByType(graphic)
if mobile ~= nil then
    Messages.Print("Mobile found: " .. mobile.Name)
else
    Messages.Print("No mobile found with graphic " .. graphic)
end
```

---

### `FindMobileByName`

Finds a mobile by its name.

#### Parameters

- `name` (string): The name of the mobile.

#### Returns

- `AssistantMobile`: An object representing the found mobile, or `null` if no mobile is found.

#### Example (Lua)

```lua
local name = "John"
local mobile = Mobiles.FindMobileByName(name)
if mobile ~= nil then
    Messages.Print("Mobile found: " .. mobile.Name)
else
    Messages.Print("No mobile found with name " .. name)
end
```

---

### `FindMobilesByFilter`

Finds mobiles based on specified filters.

#### Returns

- `List<AssistantMobile>`: A list of mobiles matching the applied filters.

#### Example (Lua)

```lua
-- Reset filters before applying new ones
Mobiles.Filter.Reset()

-- Apply filters
Mobiles.Filter.IsDead = false
Mobiles.Filter.IsHuman = true
Mobiles.Filter.Names = {"Guard", "Citizen"}
Mobiles.Filter.RangeMax = 10

-- Find mobiles matching the filters
local mobiles = Mobiles.FindMobilesByFilter()
for _, mobile in ipairs(mobiles) do
    Messages.Print("Found mobile: " .. mobile.Name)
end
```

## Filter Management

The `Filter` class provides methods for managing mobile filters. Before applying new filters, it's essential to reset the filters using `Filter.Reset()` to avoid unintended filtering effects.