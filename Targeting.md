## Overview
```lua
Targeting.Target(Serial)
Targeting.TargetSelf()
Targeting.TargetLast()
Targeting.WaitForTarget(Timeout in Milliseconds)
Targeting.SetLastTarget(Serial)
Targeting.SetSelectedTarget(Serial)
Targeting.GetNewTarget()
```

### Attributes

| **Attribute** | **Type**  | **Description**                                                                 |
|---------------|-----------|---------------------------------------------------------------------------------|
| `LastTarget`           | `Serial` | The serial number of the last target.                                 |
| `SelectedTarget`           | `Serial` | The serial number of the selected target.                                 |

## Target
```lua
Targeting.Target(Serial)
```
**Parameters**<br/>
`Serial: Numeric value of the serial of an entity`

**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
-- Find the mobile
friendplayer = Mobiles.FindByName('Herald')
-- If mobile is not found stop the script
if friendplayer == nil then
   return
end
-- Cast a spell 
Spells.Cast('Heal')
-- Wait for target by timeout of 2 seconds and on fail stop the script
if not Targeting.WaitForTarget(2000) then
   return
end
-- Target friend player
Targeting.Target(friendplayer.Serial)
```

## TargetSelf
```lua
Targeting.TargetSelf()
```
**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
-- Cast a spell 
Spells.Cast('Heal')
-- Wait for target by timeout of 2 seconds
if Targeting.WaitForTarget(2000) then
   Targeting.TargetSelf()
end
```

## TargetLast
```lua
Targeting.TargetLast()
```
**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
-- Cast a spell 
Spells.Cast('Heal')
-- Wait for target by timeout of 2 seconds
if Targeting.WaitForTarget(2000) then
   Targeting.TargetLast()
end
```

## WaitForTarget
```lua
Targeting.WaitForTarget(Milliseconds)
```
**Parameters**<br/>
`Numeric: Timeout as numeric value in milliseconds`

**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
-- Find the mobile
friendplayer = Mobiles.FindByName('Herald')
-- If mobile is not found stop the script
if friendplayer == nil then
   return
end
-- Cast a spell 
Spells.Cast('Heal')
-- Wait for target by timeout of 2 seconds and on fail stop the script
if not Targeting.WaitForTarget(2000) then
   return
end
-- Target friend player
Targeting.Target(friendplayer.Serial)
```

## SetLastTarget
SetLastTarget is used to set the last target for the player. This is useful when you want to quickly re-target the last  target without having to search for it again. 
```lua
Targeting.SetLastTarget(Serial)
```
**Parameters**<br/>
`serial: Numeric value representing the serial number of the target`

**Returns**<br/>
`serial: the serial number of the last target`

**Example**
```lua
Targeting.SetLastTarget(123456)
```

## SetSelectedTarget
SetSelectedTarget is used to set the currently selected target. 
```lua
Targeting.SetSelectedTarget(Serial)
```
**Parameters**<br/>
`serial: Numeric value representing the serial number of the target`

**Returns**<br/>
`serial: the serial number of the selected target`

**Example**
```lua
Targeting.SetSelectedTarget(123456)
```

## GetNewTarget
A target cursor will occure and the function will return the serial of the target on select. This has a default timeout of 10s.
```lua
Targeting.GetNewTarget()
Targeting.GetNewTarget(5000)
```

**Parameters**<br/>
`[optionally] numeric: Numeric value representing a timeout for selection in milliseconds` 

**Returns**<br/>
`Boolean: true on success, false on failure`

**Example**
```lua
local myTarget = Targeting.GetNewTarget() --or
local myTarget = Targeting.GetNewTarget(5000)

Messages.Print(myTarget)
```
