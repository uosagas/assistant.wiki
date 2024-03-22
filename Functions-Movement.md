## Turn

```lua
Turn(direction)
``` 

**Parameters**
* `direction`: The direction in which the player character should turn.
* expressions: `"north"`, `"right"`, `"east"`, `"down"`, `"south"`, `"left"`, `"west"`, `"up"` 

**Returns**
*  `true` if the turning action is successful; otherwise, `false`.

**Example**
```lua
Turn("north")
``` 

***

## Walk

```lua
Walk(direction)
``` 

**Parameters**
* `direction`: The direction in which the player character should walk.
* expressions: `"north"`, `"right"`, `"east"`, `"down"`, `"south"`, `"left"`, `"west"`, `"up"` 

**Returns**
*  `true` if the turning action is successful; otherwise, `false`.

**Example**
```lua
Walk("north")
``` 

***

## Run

```lua
Run(direction)
``` 

**Parameters**
* `direction`: The direction in which the player character should run.
* expressions: `"north"`, `"right"`, `"east"`, `"down"`, `"south"`, `"left"`, `"west"`, `"up"` 

**Returns**
*  `true` if the turning action is successful; otherwise, `false`.

**Example**
```lua
Run("north")
``` 

***

**Sample**
```lua
--Turn north
Turn("north")
--Walk 10 tiles to the north
for i = 10,1,-1 
do 
   Walk("north") 
end
```


