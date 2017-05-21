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
|   `‡`    | `ddg`     | `argdup` | `(x -> x -> y) -> x -> y` | Apply twice to same argument
|   `≤`    | `leq`     | `le`     | `(Concrete x) -> x -> x -> TInt` | Less than or equal
|   `≥`    | `geq`     | `ge`     | `(Concrete x) -> x -> x -> TInt` | Greater than or equal
|   `∞`    | `inf`     | `rep`    | `x -> [x]` | Infinite list of copies of the argument
|   `≠`    | `neq`     | `neq`    | `(Concrete x) -> x -> x -> TInt` | Not equal
|   `¬`    | `neg`     | `not`    | `(Concrete x) -> x -> TInt` | Negation of truthiness
|   `÷`    | `div`     | `idiv`   | `(Number m, Number n) => m -> n -> TInt` | Integer division
|   ` `    |           | Space    | | Token separator
|   `"`    |           | Double quote | | String delimiter
|   `#`    |           | `countf` | `(Concrete y) => (x -> y) -> [x] -> TInt` | Number of list elems where function result is truthy
|          |           | `count`  | `(Concrete x) => x -> [x] -> TInt` | Number of occurrences of value in list
|   `%`    |           | `mod`    | `(Number n) => n -> n -> n` | Modulus of second argument by first
|          |           | `modDI`  | `TInt -> TDouble -> TDouble` | Modulus of integer and double
|          |           | `modID`  | `TDouble -> TInt -> TDouble` | Modulus of double and integer
|   `&`    |           | `and`    | `(Concrete x) => x -> x -> x` | First argument if falsy, else second
|          |           | `and'`   | `(Concrete x, Number n) => x -> x -> n` | Are both arguments truthy?
|   `'`    |           | Single quote | | Character delimiter
|   `()`   |           | Parentheses | | Group expressions
|   `*`    |           | `mul`    | `(Number n) => n -> n -> n` | Multiply numbers
|          |           | `mulDI`  | `TInt -> TDouble -> TDouble` | Multiply integer and double
|          |           | `mulID`  | `TDouble -> TInt -> TDouble` | Multiply double and integer
|   `+`    |           | `add`    | `(Number n) => n -> n -> n` | Add numbers
|          |           | `addDI`  | `TInt -> TDouble -> TDouble` | Add integer and double
|          |           | `addID`  | `TDouble -> TInt -> TDouble` | Add double and integer
|          |           | `cat`    | `[x] -> [x] -> [x]` | Concatenate lists
|   `,`    |           | `pair`   | `x -> y -> (x, y)` | Construct pair
|   `-`    |           | `sub`    | `(Number n) => n -> n -> n` | Subtract first argument from second
|          |           | `subDI`  | `TInt -> TDouble -> TDouble` | Subtract integer from double
|          |           | `addID`  | `TDouble -> TInt -> TDouble` | Subtract double from integer
|          |           | `diffl`  | `(Concrete x) => [×] -> [x] -> [x]` | List difference
|          |           | `del`    | `(Concrete x) => x -> [x] -> [x]` | Remove first occurrence of element from list
|   `.`    |           | Decimal point | | Used in floating point literals
|   `/`    |           | `div`    | `(Number m, Number n) => m -> n -> TDouble` | Floating point division
|  `0`-`9` |           | Digits   | | Used in numeric literals