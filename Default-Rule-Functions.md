LSystem supplies as set of basic [build functions](glossary#build-function) that perform actions that are commonly needed. These functions are kept in the `LSystem.Rule.B` namespace (table).

# Diag
Logs diagnostic infos using [minetest.log](http://dev.minetest.net/minetest.log).

## Parameters
todo

## Globals
Fields used in the [global state](glossary#state).

### diag  
If nil the function does nothing.
All other values will be passed as first parameter to [minetest.log](http://dev.minetest.net/minetest.log).

### diagLevels  
nil or a table of log levels per [rule](glossary#rule) key.
If nil all [rules](glossary#rule) are logged with level 1.
Log levels:
#### Value 0 - Nothing

#### Value 1 - Action
Logs the [rule's](glossary#rule) key and the parameters that it's [build function](glossary#build-function) is called with.
Default rules use `LSystem.Rule.B.Diag` for action log.

#### Value 2 - Info 
Additionally log what the [rule](glossary#rule) does.
Default [rules](glossary#rule) log when they change info fileds in the [state](glossary#state). If they contain a random component the result will be logged too.

#### Value 3 - Verbose
Additionally log whatever else is deemed necessary.
Default [rules](glossary#rule) do not log anything verbose.

### diagLevels.default  
If nil the default log level is 1.
Other values set the log level for all [rules](glossary#rule) that don not have an explicit log level.

## Locals
Fields used in the [local state](glossary#state).

## Examples

### No log
```lua
local sys = LSystem.New("A")
```
### Log only the current axiom
```lua
local sys = LSystem.New("A", { diag = "action", diagLevels = { default = 0, } } )
```
### Fine grained logging control
This will logg the current [axiom](glossary#axiom). Infos for [rule](glossary#rule) 'A' and basic action for [rule](glossary#rule) 'B' all other [rules](glossary#rule) don't get logged.
```lua
local sys = LSystem.New(
	"A", 
	{	diag = "action", 
		diagLevels = {	default = 0, A=2, B=1, }, 
	}
)
```
This will logg the current axiom. Verbose for [rule](glossary#rule) 'A', info for [rule](glossary#rule) 'B', [rule](glossary#rule) 'C' does not produce diagnostis. All other [rules](glossary#rule) get logged on basic action level.
```lua
local sys = LSystem.New(
	"A", 
	{	diag = "action", 
		diagLevels = {	A=3, B=2, C=0, }, 
	}
)
```

# Move
Moves the current position into the current direction.

This function changes the `pos` field in the local [state](glossary#state). 

## Parameters
todo

## Globals
Fields used in the [global state](glossary#state).
todo

## Locals
Fields used in the [local state](glossary#state).
todo

## Examples
With k being the rule key, and `pos` at the center `{x=0,y=0,z=0}`

Current dir | axiom | resulting 'pos'
--- | --- | ---
west | `a` | `{x=-1,y=0,z=0}`
west | `aaa` | `{x=-3,y=0,z=0}`
noth | `a` | `{x=0,y=0,z=1}`
up | `aa` | `{x=0,y=2,z=0}`

# Select
todo doc

## Parameters
todo

## Globals
Fields used in the [global state](glossary#state).
todo

## Locals
Fields used in the [local state](glossary#state).
todo

## Examples
todo

# SetDir
Sets the current direction to a cardinal.

SetDir sets the `dir` field in the local [state](glossary#state). 

## Parameters
the parameter selects the cardinal.  
`n = vector.new( 0, 0, 1) -- north`  
`s = vector.new( 0, 0,-1) -- south`    
`e = vector.new( 1, 0, 0) -- east`  
`w = vector.new(-1, 0, 0) -- west`  
`u = vector.new( 0, 1, 0) -- up`  
`d = vector.new( 0,-1, 0) -- down`  
`c = vector.new( 0, 0, 0) -- center`  

## Globals
Fields used in the [global state](glossary#state).
todo

## Locals
Fields used in the [local state](glossary#state).
todo

## Examples 
With k being the rule key.  
`(w)k` -> dir = west `{x=-1,y=0,z=0}`  
`(n)k` -> dir = north `{x=0,y=0,z=1}`  
`(s)k` -> dir = south `{x=0,y=0,z=-1}`

# Turn
Changes the current direction by 90°.

Turn changes the `dir` field in the local [state](glossary#state). 

## Parameters
The parameter selects the turning direction.  
Think of the turning direction as the movement keys in computer games.

w = pitch down, s = pitch up  
a = yaw left, d = yaw   right  
q = roll left, e = roll  right  

## Globals
Fields used in the [global state](glossary#state).
todo

## Locals
Fields used in the [local state](glossary#state).
todo

## Examples
With rule key = 'k'  
current dir = north. ( `info.state.dir = Lib.Cardinal.C.n` ).

axiom | resulting dir
--- | ---
`(a)k` | west - Lib.Cardinal.C.w - `(-1, 0, 0)`
`(d)k` | down - Lib.Cardinal.C.d - `(0, -1, 0)`
`(d)k(e)k` | west - Lib.Cardinal.C.w - `(-1, 0, 0)`
