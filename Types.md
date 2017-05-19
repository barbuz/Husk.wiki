This page documents the Husk type system.

## Atomic types

The following Husk types are called _atomic_:

* Arbitrary-precision integers; type `TInt`.
* Floating point numbers; type `TFloat`.
* Characters; type `TChar`.
* (Unit type `()`.)

As a convention, integers are also used as truth values in built-in functions.
The unit type is used as a placeholder during type inference, and cannot actually be produced by the programmer.

## Compound types

In addition to atomic types, Husk has the following _compound types_:

* Lists of values of some type; type `TList a`, shortened to `[a]`.
* Pairs of values of some, possibly different, types; type `TPair a b`, shortened to `(a, b)`.
* Functions from values of type `a` to values of type `b`; type `TFunc a b`, shortened to `a -> b`.

A Husk list is homogeneous, which means it can only contain values of one type.
A list of integers is a list of integers, and you cannot append a character to it.
This applies to empty lists too: if the type of an empty list has been inferred as `[TInt]`, it is a list of integers.

A function of two or more arguments has type `a -> (b -> c)`, and is _curried_ (partially applied) automatically: it is really a one-argument function that takes a value of type `a`, and produces a function of type `b -> c`.
A function of type `a -> b` can be applied to a value of type `a` to produce a value of type `b`.
_Type variables_ are lowercase letters, which can be substituted with any type.
For example, the list reversal function `rev` has type `[a] -> [a]`, meaning that it takes a list of values of some type `a`, and produces a list of the same type.

## Type classes

Husk has the following _typeclasses_:

* The class of number types, `Number`, which only contains `TInt` and `TFloat`.
* The class of concrete types, `Concrete`. Atomic types are concrete, and lists and pairs of concrete types are concrete.
* The class of vectorizable types, `Vect`. The constraint `Vect a b x y` means that `x` is a nested list of `a`s and `y` is a nested list of `b`s of the same nesting depth.

Some built-in functions have typeclass-constrained types.
For example, the equality-testing function `eq` has type `(Concrete x) => x -> x -> TInt`.
This means that for any type `x` in the class `Concrete`, the function `eq` can have type `x -> x -> TInt`.
For example, you can call `eq` on two lists of integers, since `[TInt]` is a concrete type, but not on two lists of functions, or a character and an integer.

## Nondeterministic types

Many built-in commands in Husk have several implementations, each with a different type.
We call this _nondeterministic typing_.
For example, the command `:` has the implementation `cons` of type `a -> [a] -> [a]`, which prepends a value to the beginning of a list, and `snoc` of type `[a] -> a -> [a]`, which appends a value to the end of a list.
During compile time, both of these are tried for each occurrence of `:` in the source file.
The first value that results in a well-typed program (taking into account the types of inputs to the whole program) is chosen as the "true value" of a particular occurrence.