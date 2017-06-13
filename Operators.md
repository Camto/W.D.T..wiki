# Operators

This is a list of all the operators in W.D.T.

## Variables in Examples
```
@L1,2
3,4
5,6

@O1,1

@V1:)2
3:)4
5:)6

@H1:)3:)5
2:)4:)6


@Nff+ai
```
## All Operators

* `=` equals _(`A = B`)_ **example:** `1 = 1` _returns_ `y`
* `~` not equals _(`A ~ B`)_ **example:** `1 ~ 2` _returns_ `n`
* `$` length _(`A$B`)_ **example:** `L$-` _returns_ `2` **example 2:** `L$|` _returns_ `3`
* `?` property _(`A?B`)_ **example:** `L?O` _returns_ `4`
* `|` vertical squish _(`A| B`)_ **example:** ``L| `:)` `` _returns_ `V`
* `-` horizontal squish _(`A- B`)_ **example:** ``L- `:)` `` _returns_ `H`
* `>` increment real _(`>A`)_ **example:** `>N` _returns_ `256+10i`
* `<` decrement real _(`<A`)_ **example:** `<N` _returns_ `254+10i`
* `^` increment imaginary _(`^A`)_ **example:** `^N` _returns_ `255+11i`
* `v` decrement imaginary _(`vA`)_ **example:** `vN` _returns_ `255+9i`
* `}` output _(`} A`)_ **example:** `} L` _outputs_ `L`
* `{` input _(`{`)_ ** example:** `{` _retuns_ user input
* `<` concat pbrain _(`A B<`)_ **example:** `` `Hello, ` `world!` <`` _returns_ `` `Hello, world!` ``
* `∞` infinity _(`∞`)_ **example:** `∞ + 1` _returns_ `∞`
* `\` draw line _(`A B \`)_ **example:** `1+2i 4+3i \` _draws_ line from (1, 2) to (4, 3)
* `□` square _(`A B □`)_ **example:** `1+2i 4+5i □` _draws_ square from (1, 2) to (5, 7)
* `○` circle _(`A B ○`)_ **example:** `2+3i 5 ○` _draws_ circle with middle (2, 3) and radius 5
* `▩` fill current shape _(`▩ A`)_ **example:** `` `black` ▩`` _fills_ the current shape with black
* `✎` stroke current shape _(`✎ A B`)_ **example:** `` `blue` 5 ✎`` _outlines_ the current shape with a blue border 5 pixels thick