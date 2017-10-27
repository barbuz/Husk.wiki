This page documents the semantics of some non-obvious functions, as well as general conventions.

## Argument order

The argument order of Husk functions is chosen in a way that (hopefully) makes partial application as convenient as possible, which is sometimes in conflict with the "natural" order.
For example, the function `minus` (`-`) takes two numbers, `k` and `n` in this order, and returns `n - k`.
This is because the function that subtracts `k` from its argument is more useful than the function that subtracts its argument from `n`.
In the source code, the partial application `-3` also visually hints that `3` is subtracted from something.
Other functions that take their arguments in a non-obvious order include `/÷%‰` (division and modulus), `&|` (short-circuiting Boolean operators) and `≥≤><` (comparison).

Some functions can take their arguments in either order, since the correct semantics can be inferred from their types.
These include `!` (indexing into lists), `€£` (finding indices in lists), `↑↓` (prefixes and suffixes of lists) and `RṘ` (repeating values).

If a function takes another function as an argument, it is generally the first argument.

## Truthiness

In Husk, a value whose type belongs to the `Concrete` typeclass (numbers and characters, and pairs and lists thereof) has a property called _truthiness_: it can be either _truthy_ or _falsy_.
Some functions, like `if` and `filter`, can inspect the truthiness of a value.
The truthiness of a concrete value is determined as follows:

- A number is falsy if it is equal to `0`, (this includes the floating point value `0.0`), and truthy otherwise.
- Whitespace characters are falsy, others are truthy. This is determined by the Haskell function `Data.Char.isSpace`.
- An empty list is falsy, other lists are truthy.
- A pair is falsy if either component is falsy.

## Boolean functions

Some functions are designed to determine whether a condition holds, like `eq` and `all`, so they return a concrete value whose truthiness encodes the condition.
By convention, such functions return nonnegative integers.
Some only return `0` for falsy and `1` for truthy, but others pack additional information about the condition into the return value.
Here are the semantics of some predicates.

- `eq`, `congr`, `simil` and `divids` (`=≡≈¦`) always return `0` or `1`.
- `neq` (`≠`) returns `0` for equal values, and a "measure of inequality" for distinct values. This is ceiling of absolute difference for numbers, absolute difference of codepoints for characters, and index of first differing element for lists. On a pair, `neq` recurses to the first coordinates and then the second ones, returning the first nonzero result, if any.
- `ge`, `le`, `gt` and `lt` (`≥≤><`) behave similarly to `neq`, except they return `0` for one ordering, and `ge` and `le` have their values incremented by one in the truthy cases.
- `all`, `same`, `small` and variants (`ΛEε`) always return `0` or `1`.
- `any`, `elem`, `oelem` and variants (`V€£`) return the index of the first element that satisfies the predicate, or `0` is one doesn't exist.

## Numeric functions

Numeric values can be of three kinds: arbitrary precision integers, double precision floats, or infinities.
Numeric functions generally conserve the types of their arguments, casting integers to floats if necessary.
However, `div` (`/`) always returns a float or infinity, and `idiv` (`÷`) always returns an integer or infinity.
The rounding functions `floor` and `ceil` (`⌊⌈`) also return an integer of infinity.
Most numeric functions support infinite arguments, although their behavior may not make sense from a mathematical point of view.

## Default values

Every Husk type has a pre-defined _default value_ that's used as a placeholder in some cases, like indexing into an empty list, and in the function `prep0` (`Θ`), which prepends a default value to a list.
The default numeric value is `0`, the default character is a space, the default list is an empty list, and the default tuple is a pair of default values of the respective types.
This means that the default value of a concrete type is always falsy.
For function types, the default value is a function that ignores its argument and returns the default value of the return type.

Concrete types also have pre-defined _minimum and maximum values_, which are used when applying `maxl` or `minl` (`▲▼`) to empty lists.
For numbers, these are negative and positive infinity, and for characters, the null byte and the maximum Unicode character.
The minimum list is the empty list, while the maximum list is an infinite list of maximum values.
For tuples, these values are again defined componentwise.

## Higher order functions

Some functions, like `countf` and `groupBy` (`#ġ`), take functions as arguments and return new functions as results; we call them _higher order functions_.
For example, `groupBy` takes an equality predicate and a list, and splits the list into chunks of equal elements.
Sometimes it's worthwhile to apply `groupBy` on a function that's not semantically an equality predicate, and for that, it's good to know how `groupBy` is implemented.
Here are some detailed descriptions of higher order functions.

- `groupBy` (`ġ`) takes a predicate `p` and a list `xs`, and splits `xs` into chunks between each pair of adjacent elements `x` and `y` for which `p x y` is falsy.
- `nubby` (`ü`) takes a predicate `p` and a list `xs`, and iterates through `xs` from left to right, removing some elements. And element `y` is removed if `p x y` holds for some earlier element `x` that was not removed.