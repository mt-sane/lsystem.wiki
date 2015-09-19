# Glossary

## Axiom
A sequence of charactes.

## Build
The function of the [system](#system) that executes the current [axiom](#axiom) to buld the next [generation](#generation).

## Build Function
A function that is called on [rules](#rule) whenever their character is met in the [system's](#system) [axiom](#axiom) while building the next [generation](#generation).

## Generation
The current [axiom](#axiom) of the [system](#aystem).

## Rule
The rules define how the current [generation](#generation) is to be transformed into the next. In the simplest case that is by replacing the charactes of the old [axiom](#axiom) by the charactes of the rule.

## State
The state carries the information that the [rules](#rule) can use to make their decisions.

There are two kinds of state a global and a local. Global in that context means that this state is kept from [generation](#generation) to [generation](#generation) while the local state is reset to it's initial values.

## System
The system is the center piece which contains the other parts. It is used to build the [l-system](https://en.wikipedia.org/wiki/L-system)'s generations. [Generations](#generation) are essentially [axioms](#axiom) that are generated out of the [axiom](#axiom) of a previous [generation](#generation) using [rules](#rule).




































.