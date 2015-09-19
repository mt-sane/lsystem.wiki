# LSystem
This is a [l-system](https://en.wikipedia.org/wiki/L-system) library (a mod) for [minetest](http://www.minetest.net/).

LSystem consists out of the three objects [system](### System), [rules](### Rule) and [states](### State). These objects are used to build the [l-system's](https://en.wikipedia.org/wiki/L-system) generations.

## How to use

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

## Glossar

### Axiom
A sequence of charactes. 

### Generation
The current [axiom](### Axiom) of the [system](### System).

### Rule
The rules define how the current [generation](### Generation) is to be transformed into the next. In the simplest case that is by replacing the charactes of the old [axiom](### Axiom) by the charactes of the rule.

### State
The state carries the information that the [rules](### Rule) can use to make their decisions.

### System
The system is the center piece which contains the other parts. It is used to build the [l-system](https://en.wikipedia.org/wiki/L-system)'s generations. [Generations](### Generation) are essentially [axioms](### Axiom) that are generated out of the [axiom](### Axiom) of the previous [generation](### Generation) using the [rules](### Rule). 
