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
if Targeting.Target(Serial) then
   Messages.Print('Successfully targeted!')
end
```
