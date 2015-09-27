LSystem supplies as set of basic [build functions](glossary#build-function) that perform actions that are commonly needed. These functions are kept in the `LSystem.Rule.B` namespace (table).

# Diag
Logs diagnostic infos using [minetest.log](http://dev.minetest.net/minetest.log).

## Global fileds used by Diag
Diag uses some fields in the [global state](glossary#state).

### diag  
If nil the function does nothing.
All other values will be passed as first parameter to [minetest.log](http://dev.minetest.net/minetest.log).

### diagLevels  
nil or a table of log levels per [rule](glossary#rule) key.
If nil all [rules](glossary#rule) are logged with level 1.
Log levels:
#### 0 - Nothing

#### 1 - Action
Logs the [rule's](glossary#rule) key and the parameters that it's [build function](glossary#build-function) is called with.
Default rules use `LSystem.Rule.B.Diag` for action log.

#### 2 - Info 
Additionally log what the [rule](glossary#rule) does.
Default [rules](glossary#rule) log when they change info fileds in the [state](glossary#state). If they contain a random component the result will be logged too.

#### 3 - Verbose
Additionally log whatever else is deemed necessary.
Default [rules](glossary#rule) do not log anything verbose.

### diagLevels.default  
If nil the default log level is 1.
Other values set the log level for all [rules](glossary#rule) that don not have an explicit log level.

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
# SetDir
This sets the `pos` field in the local [state](glossary#state) to a cardinal direction. 

## Examples 
With k being the rule key.  
`(w)k` -> dir = west `{x=-1,y=0,z=0}`  
`(n)k` -> dir = north `{x=0,y=0,z=1}`  
`(s)k` -> dir = south `{x=0,y=0,z=-1}`

# Move
Adds `dir` to `pos` in the local [state](glossary#state) passed to the [rule's](glossary#rule) [build function](glossary#build-function) as the `state` field in the `info` parameter.

# Select
todo doc
