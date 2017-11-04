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
- `/` for division,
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
As usual, floating point literals use the period `.`, like in `2.25`.

When using these functions, you may notice one oddity: `-/÷%^` take their arguments in the "wrong" order.
The expression `-4 2` evaluates to `-2` instead of `2`.
There is a reason for this, but for now, it's just something you'll have to keep in mind.



## Taking input

Now, instead of having a program that always outputs `4`, we'd like to make one that adds 2 to a given number.
In Husk, inputs are taken as command line arguments to the interpreter.
You can refer to the inputs explicitly via the superscript digits `⁰¹²³⁴⁵⁶⁷⁸⁹`.
The easiest way to turn an expression into a program is to replace one or more literals with `⁰` and add one command-line argument, whose value is passed to the `⁰`s.

    +2⁰

[Try it!](https://tio.run/##yygtzv7/X9voUeOG////GwMA)
If you want to have more than one input, just use the next superscript.
This program adds together two numbers.

    +⁰¹

[Try it!](https://tio.run/##yygtzv7/X/tR44ZDO////2/83wgA)
Somewhat counter-intuitively, `⁰` refers to the _last_ command-line argument that a supercript us used for, `¹` to the second-to-last, and so on, up to the _number of inputs that you use the supercripts with_.
If you skip a superscript, for example by using `¹` but not `⁰`, the corresponding argument is _ignored_.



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
If you use the explicit superscript for some input, then it is _not_ added as an implicit argument for the program.
For example, this program takes four arguments `p q r s` and computes `(r+q)*s - p`.

    -¹*+⁰
    
[Try it!](https://tio.run/##yygtzv7/X/fQTi3tR40b/v//b/hf1@y/0X8TAA)
It works by substituting `p` and `q` to the superscripts `¹` and `⁰` (remember the counter-intuitive order or superscripts), and then adding `r` and `s` as implicit arguments.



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
The functions `↑↓!€` can take their arguments in either order: since one is a list and the other is a number, the correct behavior is always clear.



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