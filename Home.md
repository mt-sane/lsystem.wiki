# LSystem
This is a [l-system](https://en.wikipedia.org/wiki/L-system) library (a mod) for [minetest](http://www.minetest.net/).

As well as the LSystem library this page aims at modders. So to understand it you'll need some knowledge about [minetest](http://www.minetest.net/) modding and a bit about the [Lua](http://www.lua.org/manual/5.1/#index) language. Also it might be needed to have a peek at the involved mod sources.

LSystem consists out of the three objects [system](glossary#system), [rules](glossary#rule) and [states](glossary#state). These objects are used to build the [l-system's](https://en.wikipedia.org/wiki/L-system) [generations](glossary#generation).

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
Note the `table.concat(sys.axiom))`. LSystem keeps it's [axiom](glossary#axiom) for efficiency reasons in a table rather than in a string.

### Adding some state
Now let's give that [system](glossary#system) some state. Let's add a position and a direction. 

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
The `LSystem.New` gets two new parameters. The frist `{ diag = "action", }` is the global [state](glossary#state). The second is the local [state](glossary#state).

The global [state](glossary#state) has a field `diag` set to `action`. That sets diagnostics to on (see [Diag](default-rule-functions#diag)).

The local [state](glossary#state) has a `pos` and a `dir` field. `pos` is the current position. `dir` is the current direction. They are set to values from `Lib.Cardinal.C` which are the cardinal direction vectors.  
Both fields are used by [Move](default-rule-functions#move). That function simply adds `dir` to `pos`. 

The rules now use their [build function](glossary#build-function) paramter to `New`.  
[Rule](glossary#rule) 'A' uses the default function [Move](default-rule-functions#move) to advance `pos` every time the character 'A' is met in the current [axiom](glossary#axiom).  
[Rule](glossary#rule) 'B' uses the default function [Diag](default-rule-functions#diag) to produce the logged information. Note that [Move](default-rule-functions#move) also produces a diag output. That is because all default function call [Diag](default-rule-functions#diag) before actually doing their work. Also note that all [rules](glossary#rule) that are created without an explicit [build function](glossary#build-function) will also call [Diag](default-rule-functions#diag). So `LSystem.Rule.New("A", LSystem.Rule.B.Diag)` and `LSystem.Rule.New("A")` produce exactly the same output.

### Adding some randomness
Up to now our [system](glossary#system) is perfectly static. Whenever you make a certain number of calls to `Build` you will get the exact same results. Let's give us a chance and change that.

```lua
todo
```
