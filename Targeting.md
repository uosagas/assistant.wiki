## Overview
```lua
Targeting.Target(Serial)
Targeting.TargetSelf()
Targeting.TargetLast()
Targeting.WaitForTarget(Milliseconds)
```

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
friendplayer = 5698452

Spells.Cast('Healing')
Targeting.WaitForTarget(2000)

if Targeting.Target(friendplayer) then
   Messages.Print('Successfully targeted!')
end
```
