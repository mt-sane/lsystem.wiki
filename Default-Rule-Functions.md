# Default Rules Functions
LSystem supplies as set of build functions that perform actions that are commonly needed. These functions are kept in the `LSystem.Rule.B' namespace (table).

## Diag
Logs diagnostic infos using [minetest.log](http://dev.minetest.net/minetest.log).
For full details have a look at the functions source.

## Move
Adds `dir` to `pos` in the local [state](glossary#state) passed to the rule functions as the `state` field in the `info` parameter.
