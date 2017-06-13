# Operators

This is a list of all the operators in W.D.T.

## Variables in Examples
```
@F()
@L1,2
3,4
5,6

@V1:)2
3:)4
5:)6

@H1:)3:)5
2:)4:)6


@Nff+ai
```
## How operator definition syntax works

An operator definition looks like:

* `+` --- operator
* plus --- name
* _(`X + Y`)_ --- syntax
* **example:** `1 + 1` --- example use
* _returns_ --- effect
* 2 --- effect details according to example

What variable names mean in operator syntax:
```
A is generic1
B is generic2
C is generic3
D is none
E is none
F is operator1
G is operator2
H is operator3
I is none
J is none
K is none
L is table1
M is table2
N is table3
O is variable name
P is none
Q is none
R is none
S is pbrain1
T is pbrain2
U is pbrain3
V is none
W is none
X is number1
Y is number2
Z is number3
```

## All Operators

> _**NOTE:** `x` is a special operator, it is the only operator than can take a variable name as an argument_

* `x` UN-operator _(`xO`)_ **example:** `xF` _returns_ `F` as argument
* `+` plus _(`X + Y`)_ **example:** `1 + 1` _returns_ `2`
* `=` equals _(`A = B`)_ **example:** `1 = 1` _returns_ `y`
* `~` not equals _(`A ~ B`)_ **example:** `1 ~ 2` _returns_ `n`
* `$` length _(`L$A`)_ **example:** `L$-` _returns_ `2` **example 2:** `L$|` _returns_ `3`
* `?` property _(`L?A`)_ **example:** `L?1+1i` _returns_ `4`
* `|` vertical squish _(`L| S`)_ **example:** ``L| `:)` `` _returns_ `V`
* `-` horizontal squish _(`L- S`)_ **example:** ``L- `:)` `` _returns_ `H`
* `>` increment real _(`>X`)_ **example:** `>N` _returns_ `256+10i`
* `<` decrement real _(`<X`)_ **example:** `<N` _returns_ `254+10i`
* `^` increment imaginary _(`^X`)_ **example:** `^N` _returns_ `255+11i`
* `v` decrement imaginary _(`vX`)_ **example:** `vN` _returns_ `255+9i`
* `}` output _(`} A`)_ **example:** `} L` _outputs_ `L`
* `{` input _(`{`)_ **example:** `{` _returns_ user input
* `<` concat pbrain _(`S T<`)_ **example:** `` `Hello, ` `world!`<`` _returns_ `` `Hello, world!` ``
* `∞` infinity _(`∞`)_ **example:** `∞ + 1` _returns_ `∞`
* `\` draw line _(`X Y \`)_ **example:** `1+2i 4+3i \` _draws_ line from (1, 2) to (4, 3)
* `□` square _(`X Y □`)_ **example:** `1+2i 4+5i □` _draws_ square from (1, 2) to (5, 7)
* `○` circle _(`X Y ○`)_ **example:** `2+3i 5 ○` _draws_ circle with middle (2, 3) and radius 5
* `▩` fill current shape _(`▩ S`)_ **example:** ``▩ `black` `` _fills_ the current shape with black
* `✎` stroke current shape _(`✎ S X`)_ **example:** ``✎ `blue` 5 `` _outlines_ the current shape with a blue border 5 pixels thick