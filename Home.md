# LSystem
This is a [l-system](https://en.wikipedia.org/wiki/L-system) library (a mod) for [minetest](http://www.minetest.net/).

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

## Glossar

### Axiom
A sequence of charactes. 

### Generation
The current [axiom](#axiom) of the [system](#aystem).

### Rule
The rules define how the current [generation](#generation) is to be transformed into the next. In the simplest case that is by replacing the charactes of the old [axiom](#axiom) by the charactes of the rule.

### State
The state carries the information that the [rules](#rule) can use to make their decisions.

### System
The system is the center piece which contains the other parts. It is used to build the [l-system](https://en.wikipedia.org/wiki/L-system)'s generations. [Generations](#generation) are essentially [axioms](#axiom) that are generated out of the [axiom](#axiom) of the previous [generation](#generation) using the [rules](#rule).