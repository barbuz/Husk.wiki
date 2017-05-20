This page documents the currently implemented commands of Husk in the order that they appear on the codepage.
_The list is currently incomplete._

| **Char** | **Alias** | **Name** | **Type** | **Description**
|   ---    |   ---     |   ---    |   ---    |   ---
|   `↕`    | `ud`      | `span`   | `(Concrete y) => (x -> y) -> [x] -> ([x], [x])` | Split at first value where function gives falsy result
|   `↑`    | `up`      | `take`   | `TInt -> [x] -> [x]` | Take **n** elements from list
|          |           | `takew`  | `(Concrete y) => (x -> y) -> [×] -> [x]` | Longest prefix where function gives truthy result
|   `↓`    | `dow`     | `drop`   | `TInt -> [x] -> [x]` | Drop **n** elements from list
|          |           | `dropw`  | `(Concrete y) => (x -> y) -> [×] -> [x]` | Drop longest prefix where function gives truthy result
|   `↔`    | `lr`      | `swap`   | `(x, y) -> (y, x)` | Swap a pair
|          |           | `rev`    | `[x] -> [x]` | Reverse a list
|   `←`    | `lft`     | `head`   | `[x] -> x` | First value of a list
|          |           | `fst`    | `(x, y) -> x` | Left value of a pair
|          |           | `predN`  | `(Number n) => n -> n` | Decrement number
|          |           | `predC`  | `TChar -> TChar` | Decrement character
|   `→`    | `rgt`     | `last`   | `[x] -> x` | Last value of a list
|          |           | `snd`    | `(x, y) -> y` | Right value of a pair
|          |           | `succN`  | `(Number n) => n -> n` | Increment number
|          |           | `succC`  | `TChar -> TChar` | Increment character
|   `\n`   |           | Newline  | | Separates lines in program
|   `¡`    | `exc`     | `iter`   | `(x -> x) -> x -> [x]` | Apply function repeatedly, collect values in infinite list
|   `‼`    | `dex`     | `index`  | `TInt -> [x] -> x` | Value at modular index
|          |           | `index2` | `[x] -> TInt -> x` | `index` with flipped arguments

