# LSystem
This is a [l-system](https://en.wikipedia.org/wiki/L-system) library (a mod) for [minetest](http://www.minetest.net/).

As well as the LSystem library this page aims at modders. So to understand it you'll need some knowledge about [minetest](http://www.minetest.net/) modding and a bit about the [Lua](http://www.lua.org/manual/5.1/#index) language. Also it might be needed to have a peek at the involved mod sources.

LSystem consists out of the three objects [system](#system), [rules](#rule) and [states](#state). These objects are used to build the [l-system's](https://en.wikipedia.org/wiki/L-system) [generations](#generation).

## How to use

### Algae
Let's start with the classical [algae](https://en.wikipedia.org/wiki/L-system#Example_1:_Algae).
```lua
local sys = LSystem.New("A")

sys.rules.A = LSystem.Rule.New("AB")
sys.rules.B = LSystem.Rule.New("A")

sys:Build()
sys:Build()
sys:Build()
sys:Build()

print(table.concat(sys.axiom)) --> ABAABABA
```
Note the `table.concat(sys.axiom))`. LSystem keeps it's [axiom](#axiom) for efficiency reasons in a table rather than in a string.

### Adding some state
Now let's give that [system](#system) some state. Let's add a position and a direction. 

```lua
local sys = LSystem.New(
	"A"
	, { diag = "action", } 
	, { pos = Lib.Cardinal.C.c, dir = Lib.Cardinal.C.n, }
)
sys.rules.A = LSystem.Rule.New("AB", LSystem.Rule.B.Move)
sys.rules.B = LSystem.Rule.New("A",  LSystem.Rule.B.Diag)

sys:Build()
sys:Build()
sys:Build()
sys:Build()
```
Resulting log:
``` 
ACTION[Main]: LSystem axiom='A'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,0)', dir='(0,0,1)'.
ACTION[Main]: LSystem axiom='AB'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,0)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'B', pos='(0,0,1)', dir='(0,0,1)'.
ACTION[Main]: LSystem axiom='ABA'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,0)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'B', pos='(0,0,1)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,1)', dir='(0,0,1)'.
ACTION[Main]: LSystem axiom='ABAAB'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,0)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'B', pos='(0,0,1)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,1)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'A', pos='(0,0,2)', dir='(0,0,1)'.
ACTION[Main]: LSystem Rule 'B', pos='(0,0,3)', dir='(0,0,1)'.
```
The `LSystem.New` gets two new parameters. The frist `{ diag = "action", }` is the global [state](#state). The second is the local [state](#state).

The global [state](#state) has a field `diag` set to `action`. That field is evaluated by the dafault rule function [Diag](#diag), and used to decide wether it should log diagnostics or not. The passed value decides the stream to log to.

The local [state](#state) has a `pos` and a `dir` field. `pos` is the current position. `dir` is the current direction. They are set to values from `Lib.Cardinal.C` which are the cardinal direction vectors.  
Both fields are used by the dafault rule function [Move](#move). That function simply adds `dir` to `pos`. 

The rules now use their [build function](#build-function) paramter to `New`.  
[Rule](#rule) 'A' uses the default function [Move](#move) to advance `pos` every time the character 'A' is met in the current [axiom](#axiom).  
[Rule](#rule) 'B' uses the default function [Diag](#diag) to produce the logged information. Note that [Move](#move) also produces a diag output. That is because all default function call [Diag](#diag) before actually doing their work. Also note that all [rules](#rule) that are created without an explicit [build function](#build-function) will also call [Diag](#diag). So `LSystem.Rule.New("A", LSystem.Rule.B.Diag)` and `LSystem.Rule.New("A")` produce exactly the same output.

### Adding some randomness
Up to now our [system](#system) is perfectly static. Whenever you make a certain number of calles to `Build` you will get the exact same results. Let's give us a chance and change that.

```lua
todo
```

## Default Rules
LSystem supplies as set of build functions that perform actions that are commonly needed. These functions are kept in the `LSystem.Rule.B' namespace (table).

### Diag
Logs diagnostic infos using [minetest.log](http://dev.minetest.net/minetest.log).
For full details have a look at the functions source.

### Move
Adds `dir` to `pos` in the local [state](#state) passed to the rule functions as the `state` field in the `info` parameter.

## Glossar

### Axiom
A sequence of charactes.

### Build
The function of the [system](#system) that executes the current [axiom](#axiom) to buld the next [generation](#generation).

### Build Function
A function that is called on [rules](#rule) whenever their character is met in the [system's](#system) [axiom](#axiom) while building the next [generation](#generation).

### Generation
The current [axiom](#axiom) of the [system](#aystem).

### Rule
The rules define how the current [generation](#generation) is to be transformed into the next. In the simplest case that is by replacing the charactes of the old [axiom](#axiom) by the charactes of the rule.

### State
The state carries the information that the [rules](#rule) can use to make their decisions.

There are two kinds of state a global and a local. Global in that context means that this state is kept from [generation](#generation) to [generation](#generation) while the local state is reset to it's initial values.

### System
The system is the center piece which contains the other parts. It is used to build the [l-system](https://en.wikipedia.org/wiki/L-system)'s generations. [Generations](#generation) are essentially [axioms](#axiom) that are generated out of the [axiom](#axiom) of the previous [generation](#generation) using the [rules](#rule).