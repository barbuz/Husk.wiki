This page is a short (and incomplete) tutorial to the basics of Husk.
You are encouraged to try out the examples yourself, either by following the links to the online interpreter at [Try It Online](https://tio.run/#husk) (courtesy of [Dennis from PPCG](https://codegolf.stackexchange.com/users/12012/dennis)), or downloading and using the offline interpreter.



## Hello, World!

Our first example is Husk's version of the famous "hello world" program.

    "Hello, World!"

[Try it!](https://tio.run/##yygtzv7/X8kjNScnX0chPL8oJ0VR6f9/AA)
This program exemplifies several things about the syntax and semantics of Husk:

- String literals are defined by double quotes. If you remove the second quote, you'll notice that the program still works. In general, the terminal quote can be omitted at end of each line, and the interpreter will add it implicitly.
- A Husk program can be a single expression. If it is a string (or evaluates to a string), it is automatically printed to STDOUT at execution, without quotes.

Since Husk is a golfing language, there is a shorter way to define string literals: _compressed strings_.
A compressed string uses `¨` as a delimiter instead of `"`, and allows us to replace word fragments with non-ASCII characters.
A compressed "hello world" program looks like this:

    ¨H◄⁰,ω]!

[Try it!](https://tio.run/##yygtzv7//9AKj0fTWx41btA53xmr@P8/AA)
The offline interpreter comes with a tool for finding optimal compressed representations, `compressString.hs`.
You can also use it [online](https://tio.run/##S0oszvj/PzlFQT@/oEQ/o7Q4m6uoNC8jsTg7NSdHITk/t6Aotbg4uKQoMy9dQd0DKJivoxCeX5SToqj@/z8A).
String compression is not a major part of Husk, but it's good to know that it exists.



## Basic arithmetic

As a second example, let's try to add two and two together.
Here is the Husk program that performs this calculation.

    +2 2

[Try it!](https://tio.run/##yygtzv7/X9tIwej/fwA)
You'll see that this program prints `4`, as is expected.
This program is again a single expression whose value is printed to STDOUT at execution, but it is a compound expression, not a literal.
The `+` is a _function_ that takes two numbers as arguments and returns their sum.
In simple expressions like this, Husk uses [Polish notation](https://en.wikipedia.org/wiki/Polish_notation): the arguments go after the function without any separator (whitespace can be used to separate two numbers, if needed).
Thus the expression `3*(2+2)` is `*3+2 2` in Husk; `*` is of course multiplication.

Now, try to remove one of the `2`s (and the separating whitespace) from the "2+2" program, or add an extra number, and see what happens.
The interpreter should now give you the error "Could not infer valid type for program".
Husk is a _strongly typed language_, and the type of the addition function is `TNum -> TNum -> TNum`.
This means that it takes a number, then another number, and returns a third number.
If you try to pass it one or three numbers, the interpreter doesn't know how to run the program and gives up.
We will later see it is possible to pass only one argument to `+` in a way that makes sense, but for now, let's agree that it takes exactly two arguments.

The basic arithmetical functions are

- `+` for addition,
- `-` for subtraction,
- `*` for multiplication,
- `/` for exact division,
- `÷` for integer division,
- `%` for remainder,
- `^` for power,
- `⌉⌋` for LCM and GCD,
- `⌈⌊` for ceiling and floor,
- `▲▼` for maximum and minimum,
- `_` for negation (there are no negative literals),
- `\` for reciprocal,
- `±` for signum,
- `a` for absolute value.

There are also some shortcuts for common operations: `←→` for decrement and increment, `½D` for halve and double, and `√□` for square root and square.
You can experiment with combining these functions into longer expressions.
Most arithmetic operations, including `/` and `\`, return rational numbers if possible, and floats if not.
As usual, floating point literals use the period `.`, like in `2.25`.

When using these functions, you may notice one oddity: `-/÷%^` take their arguments in the "wrong" order.
The expression `-4 2` evaluates to `-2` instead of `2`.
There is a reason for this, but for now, it's just something you'll have to keep in mind.



## Taking input

Now, instead of having a program that always outputs `4`, we'd like to make one that adds 2 to a given number.
In Husk, inputs are taken as command line arguments to the interpreter.
The most basic way of accessing the inputs explicitly is via the even superscript digits `⁰²⁴⁶⁸`.
The easiest way to turn an expression into a program is to replace one or more literals with `⁰` and add one command-line argument, whose value is passed to the `⁰`s.

    +2⁰

[Try it!](https://tio.run/##yygtzv7/X9voUeOG////GwMA)
If you want to have more than one input, use the next even superscript.
This program adds together two numbers.

    +⁰²

[Try it!](https://tio.run/##yygtzv7/X/tR44ZDO////2/83wgA)
Somewhat counter-intuitively, `⁰` refers to the _last_ command-line argument that a superscript is used for, `²` to the second-to-last, and so on, up to the _number of inputs that you use the superscripts with_.
If you skip an even superscript, for example by using `²` but not `⁰`, the corresponding argument is _ignored_.

The odd-numbered superscripts `¹³⁵⁷⁹` also refer to command-line arguments, but the semantics are slightly different.
If you use `¹` instead of `⁰`, then an extra copy of the argument is implicitly appended to the program when it is parsed.
For example, the programs `+⁰⁰` and `+¹` are equivalent, as the second one is transformed into `+¹¹`.
In general, superscripts **2k** and **2k+1** can be used to refer to the same command-line argument, and the latter causes a copy of it to be inserted at the end of the line; we refer to them as a _block_ of two variables.
If both variables of a block are used in the program, they refer to _different_ command-line arguments, with the same reverse indexing as above.
If neither of them are used, but variables of some higher block are, then the single corresponding argument is ignored.

As a moderately complex example, consider the program

    +⁷*¹/⁰-

The highest two-variable block used in this program is `6,7`, so we consider the four blocks `0,1`, `2,3`, `4,5`, `6,7`.
Both variables `⁰` and `¹` of the first block are present, so they refer to different variables; call them `x0` and `x1`.
The next two blocks are not used at all, so to each of them corresponds one ignored variable; call them `x23` and `x45`.
From the final block, we only use the second variable `⁷`, which refers to a single variable `x7`.
Finally, copies of the odd-numbered variables are inserted to the end of the line, which happens in inverse numerical order:

    +⁷*¹/⁰-⁷¹

Since the arguments are also taken in reverse numerical order, this program computes the function `x7, x45, x23, x1, x0 -> (((x1 - x7) / x0) * x1) + x7`.



## Implicit inputs and partial application

You may think that superscript digits are a clunky way to take input, and you wouldn't be wrong.
Fortunately, Husk also supports _implicit inputs_.
Take as an example this program.

    +2

[Try it!](https://tio.run/##yygtzv7/X9vo////xgA)
We tried to run this program before, but got a type error.
If we add a command-line argument, it now adds 2 to it and prints the result.
You can think of this as the interpreter implicitly inserting the input at the end of the program before evaluating it.
Another way of seeing this is that besides a single expression, a Husk program can be a single function.
On execution, it is called on the input values, and the result is implicitly printed.
The expression `+2` is indeed a function: it is the binary function `+` _partially applied_ to the value `2`, which makes it a one-argument function that takes a number `n` and returns `2 + n`.
Partial application is a major part of Husk programming, and thus it happens implicitly.

Partially applied functions can be _chained_ perform more than one operation to an input.
As with expressions, the evaluation happend from right to left.
This program multiplies its input by 3 and then adds 1.

    +1*3

[Try it!](https://tio.run/##yygtzv7/X9tQy/j///9GAA)

You can take more than one implicit input, and chain the results.
This program computes the average (halved sum) of two numbers.

    /2+

[Try it!](https://tio.run/##yygtzv7/X99I@////4b/TQE)
Partial application is the main reason for the strange argument order of some functions: dividing an unknown value by a constant is a much more common operation than dividing a constant by an unknown value.

It is also possible to chain binary functions that are not partially applied.
In general, if you chain two functions `f` and `g`, it means that the result value of `g` is used as the _first unused argument_ of `f`, and the other arguments are taken afterwards.
This program takes three numbers `p q r`, and computes the value `abs(p+q)*r`.

    *a+

[Try it!](https://tio.run/##yygtzv7/XytR@////4b/dc3@GwEA)
The first two inputs are given to `+`, the rightmost function.
The result of that is given to `a`, which computes the absolute value.
The result of that is passed as the first argument of `*`, and the second argument is the third input.
This is consistent with the interpretation that `p q r` are tacked to the end of the program and the resulting expression is evaluated.

It is also possible to combine explicit and implicit inputs.
If you use an explicit even-numbered superscript to refer to an input value, then it is _not_ added as an implicit argument for the program.
For example, this program takes four arguments `p q r s` and computes `(r+q)*s - p`.

    -²*+⁰
    
[Try it!](https://tio.run/##yygtzv7/X/fQTi3tR40b/v//b/hf1@y/0X8TAA)
It works by substituting `p` and `q` to the superscripts `²` and `⁰` (remember the reverse order or superscripts), and after that adding `r` and `s` as implicit arguments.



## List manipulation

Besides numbers and strings, Husk also has _lists_.
In fact, a string is just a list of characters.
The syntax for a list as a program argument is `[1,2,3]`, so square brackets and commas.
List literals cannot be used in source code, however.
Here are some basic functions for working with lists:

- `:` tacks a value to the beginning or end of a list,
- `+` concatenates two lists,
- `;` wraps a value into a singleton list,
- `←→` extract the first and last element of a list,
- `th` drop the first and last element of a list,
- `↑↓` take and drop a given number of elements from a list,
- `!` gives the element at a specified (1-based modular) index,
- `€` gives the index of an element in a list, or `0` if it's not an element,
- `↔` reverses a list,
- `L` gives the length of a list,
- `ḣŀṡṫ` give different kinds of ranges for a single number,
- `…` gives the range from one number to another.

For example, this program takes a list of numbers `x`, a number `n`, and another number `k`, and finds the index of `k` in the first `n` elements of `x`.

    €↑

[Try it!](https://tio.run/##yygtzv7//1HTmkdtE////x9tqmOgY6RjDoKx/43/GwEA)
Try to analyze how implicit arguments and chaining work in this example.

At this point you should note that some of these functions were already used for arithmetic, like `+`.
Such functions are _overloaded_, which means they have several different behaviors that depend on the types of their arguments.
Given two numbers, `+` adds them together, but given two lists, it concatenates them.
What's not important at this point, but will become very important later on, is that the correct behavior of each function _depends on the entire program and the inputs_: the interpreter chooses the behavior of the functions so that the program makes sense as a whole, and only then executes it.

Returning to lists, it's important to note that Husk lists are _homogeneous_, which means that they can't contain values of different types.
You can't insert a character into a list of numbers, or a list of numbers into a list of lists of strings.
Even an empty list always has a specific type; the type of a list that contains elements of some type `a` is denoted `[a]`.
This is how functions like `:` know how to behave when given two lists as inputs.
If the left argument is a list that could contain the right argument, it's tacked to the end; if the right argument is a list that could contain the left argument, it's tacked to the beginning.
The functions `↑↓!€` can take their arguments in either order: since one is a list and the other is a number or list element, the correct behavior is always clear.



## Higher order functions: basics

These basic functions and others like them can only get you so far.
Eventually you'll want to build programs with flow control: conditional statements, loops and such.
In Husk and many other functional programming languages, this is a bit different than in imperative languages, as flow control is achieved with _higher order functions_.
These are functions that take other functions as arguments and/or give functions as return values.

Let's take `map`, which is assigned to the symbol `m`, as an example.
It's a function of type `(a -> b) -> [a] -> [b]`, which means that it takes as arguments a function of type `a -> b` (which takes an `a` and returns a `b`) and a list containing elements of type `a`, and returns a list of elements of type `b`.
Its behavior is to apply the function to each element of the input list, and return the list of results.
This program multiplies every element in a list by four.

    m*4

[Try it!](https://tio.run/##yygtzv7/P1fL5P///9FGOoY6uoaxAA)
The `*4` is a partial application of `*` to `4`, so a function that multiplies by four, and `m` takes this function as its first argument.
Why is `*4` not applied directly to the input?
Because this would not result in a well-typed program: `m` expects a function as its first argument and a list as its second argument, and the only way to satisfy this is to treat `*4` as function application, and the whole program as the application of `m` to it.

What if you want to multiply by 4 and then add 3 to each list element?
The program `m+3*4` does not work, since `m` tries to grab `+3` as its first argument.
You can skip the following more detailed explanation on first reading.
Internally, since Husk uses Polish notation, programs are parsed from left to right: `m+3*4` is equivalent to `(((m+)3)*)4`, and each pair of two tokens `ab` is treated as either an application of function `a` to value `b`, or the generalized composition of the functions `a` and `b`.
The word "chaining" that we used above means exactly generalized composition.
For the program `m*4`, the interpreter deduces the form `(m {COMPOSE} *) {APPLY} 4`.
When the composition `m*` is applied to the number `4`, the function `*` takes `4` as its first argument and becomes the partially applied function `*4`, and _this_ function is given to `m` as its first argument.
For `m+3*4` the interpreter cannot deduce a form that makes sense.

To fix the error, we use another higher order function, `o`, which is explicit composition of two functions.

    mo+3*4

[Try it!](https://tio.run/##yygtzv7/Pzdf21jL5P///9FGOoY6uoaxAA)
In this program, the arguments of `o` are the partially applied functions `+3` and `*4`.
They are composed, or chained, together into a single function, which is then given to `m`.
The built-ins `ȯ` and `ö` work like `o`, but they compose three and four functions instead of two.
If you want to compose more than four functions (or just prefer more readable programs), you can use parentheses `()` for grouping expressions.
The above program is equivalent to `m(+3*4)`.
Like with the double quotes, a trailing parenthesis `)` can be omitted at the end of a line.



## Maps, zips, filters and folds

Husk has several higher order functions that loop over lists in one way or another.
We already saw `m`, which maps a given function over the elements of a list.
A variant of that is `ṁ`, which sums or concatenates the list after mapping a function over it, depending on whether it is a list of numbers or lists.
For example, `ṁa` gives the sum of the absolute values of a list ([Try it!](https://tio.run/##yygtzv7//@HOxsT///9HG@qY6@iaxAIA)).

If you have two lists and want to apply a binary function on them element-by-element, use `zip`, which is assigned to `z`.
For example, `z+` takes two lists and adds their corresponding elements together.
[Try it!](https://tio.run/##yygtzv7/v0r7////0YY6RjrGsf@jLXQMdIxiAQ)
If one of the lists is shorter than the other, the extraneous elements are simply discarded.
There is also a version of `zip`, assigned to `ż`, that keeps the extraneous elements intact, but you can only use it if the two lists and the result all have the same type.

Sometimes you'll also want to add a single number to all elements of a list.
You can of course use `m` for that, but sometimes it's shorter to use `M` or `Ṁ`.
The first of these, `M`, takes a binary function, a list and a value, and applies the function to each list element and the value.
[Try it!](https://tio.run/##yygtzv7/31f7////0YY6RjrGsf9NAQ)
The function `Ṁ` works similarly, but takes the value before the list.

What if you want to apply a binary function to all possible pairs of elements drawn from two lists?
For that, Husk provides `table` (`Ṫ`) and `mix` (`×`), both of which take a binary function and two lists.
`table` constructs a "multiplication table" by the function ([Try it!](https://tio.run/##yygtzv7//@HOVVr///@PNtQx0jGO/R9trGOqYx4LAA)), whereas `mix` just enumerates the results in a single flat list ([Try it!](https://tio.run/##yygtzv7///B0rf///0cb6hjpGMf@jzbWMdUxjwUA)).

The function `filter` (`f`) walks through the list and deletes its elements according to a condition.
It takes a function and a list, and deletes those elements for which the function returns a falsy value.
At this point, I should mention that some Husk values have a property called _truthiness_: they can be either _truthy_ or _falsy_.
The most common cases are numbers, characters and lists.
The only falsy number is `0`; all other numbers are truthy.
As a convention, most Husk functions that are designed to test a condition use nonnegative integers as return values.
A character is falsy if it's a whitespace character.
This includes spaces, tabs and such.
A list is falsy precisely when it is empty.

Here are some examples of condition functions:

- `=≠` test for equality and inequality.
- `<>≤≥` are ordering conditions. Note that their arguments are flipped: `<2 3` returns `0`.
- `€` returns the 1-based index of a value in a list, as we saw before. It can also be used to test whether a value occurs in a list.
- `¦` takes two numbers and tests whether the first divides the second.
- `E` tests whether all elements of a list are equal.
- `ε` tests whether a number has absolute value at most 1, or whether a list contains exactly one element.
- `I`, the identity function, can be used as a truthiness test.
- `¬` tests whether a value is falsy.

For example, the program `f¦3` takes a list of numbers and keeps those that are multiples of 3.
[Try it!](https://tio.run/##yygtzv7/P@3QMuP///9HG@oY6RjrGBromOkY6OgaxwIA)

The function `#` works like `f`, but counts the number of truthy results instead of collecting them into a list.
If `#` is given a value and a list, it counts the number of occurrences of that value.

Finally, Husk has several versions of the fold/reduce function, which intuitively combines the elements of a list into a single value.
`foldl` (`F`) and `foldr` (`Ḟ`) reduce a list from the left and right, respectively.
Their arguments are a binary function, an initial value and a list.
For example, `F-0` applied to `[1,2,4]` gives `3` (which is `4-(2-(1-0))`), while `Ḟ-0` applied to it gives `-7` (which is `((0-4)-2)-1`); note that Husk's `-` takes its arguments in the reversed order.
The variants `foldl1` and `foldr1`, which are bound to the same characters, work without the initial values.
Cumulative reduce, or "scan" in Haskell terminology, is achieved with the functions `G` and `Ġ`, which correspond to `F` and `Ḟ` but collect all intermediate results into a list.
They can also be used with or without initial values.

There are a few built-in folds and scans for common special cases:

- `sum` (`Σ`) adds together a list of numbers.
- `concat` (`Σ`) concatenates a list of lists.
- `prod` (`Π`) gives the product of a list of numbers.
- `cartes` (`Π`) is the Cartesian product of a list of lists.
- `cumsum` (`∫`) is cumulative sum of a list of numbers.
- `cumcat` (`∫`) is cumulative concatenation of a list of lists.