# Items Class Documentation

The `Items` class provides static methods for finding and filtering items within the game world. Below are the available methods, their descriptions, and examples of how to use them in Lua.

## Methods

### `FindItemByLayer`

Finds an item equipped on a specific layer of the player character.

#### Parameters

- `layer` (Layer): The layer to search for the item.

#### Returns

- `AssistantItem`: An object representing the found item, or `null` if no item is found.

#### Example (Lua)

```lua
local layer = Layer.Head
local item = Items.FindItemByLayer(layer)
if item ~= nil then
    Messages.Print("Item found: " .. item.Name)
else
    Messages.Print("No item found on layer " .. layer)
end
```

---

### `FindItemBySerial`

Finds an item by its server serial.

#### Parameters

- `serial` (uint): The server serial of the item.

#### Returns

- `AssistantItem`: An object representing the found item, or `null` if no item is found.

#### Example (Lua)

```lua
local serial = 123456
local item = Items.FindItemBySerial(serial)
if item ~= nil then
    Messages.Print("Item found: " .. item.Name)
else
    Messages.Print("No item found with serial " .. serial)
end
```

---

### `FindItemByType`

Finds an item by its graphic type.

#### Parameters

- `graphic` (ushort): The graphic type of the item.

#### Returns

- `AssistantItem`: An object representing the found item, or `null` if no item is found.

#### Example (Lua)

```lua
local graphic = 0x0EFA  -- Example graphic
local item = Items.FindItemByType(graphic)
if item ~= nil then
    Messages.Print("Item found: " .. item.Name)
else
    Messages.Print("No item found with graphic " .. graphic)
end
```

---

### `FindItemsByFilter`

Finds items based on specified filters.

#### Returns

- `List<AssistantItem>`: A list of items matching the applied filters.

#### Example (Lua)

```lua
-- Reset filters before applying new ones
Items.Filter.Reset()

-- Apply filters
Items.Filter.IsCorpse = true
Items.Filter.IsMovable = true
Items.Filter.Name = "Gold"

-- Find items matching the filters
local items = Items.FindItemsByFilter()
for _, item in ipairs(items) do
    Messages.Print("Found item: " .. item.Name)
end
```

## Filter Management

The `Filter` class provides methods for managing item filters. Before applying new filters, it's essential to reset the filters using `Filter.Reset()` to avoid unintended filtering effects.