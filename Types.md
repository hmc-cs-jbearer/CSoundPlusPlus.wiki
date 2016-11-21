# CSound++ Type System

CSound++ is a strongly typed language with type inference. This means that
every expression, like `x + 1` or `fm(amp, freq, ratio, index)` has one of the
three possible types outlined below. It also means that if you try to use an
expression which has one type in a context that requires another type, the
compiler will complain.

Unlike some other strongly typed languages, CSound++ has no notion of subtyping.
It is impossible to convert an expression from one type to another in this
language.

## The Types

### Source

A source is a component of an audio signal pathway, which has no input and one
output. Sources can be used as the first component in a chain which will become
a new source, and they can be used as the definition of an instrument.

Expressions which have type source are of one of the following forms:

* `x`, where `x` is a variable which has been bound to something of type source.
* `x(<args>)` where `<args>` is a sequence of numbers and `x` is bound to an
expression of type source.
* `{ x, <effects> }`, where `x` is a source and `<effects>` is a sequence of
zero or more effects.

### Effect

Like a source, an effect is a component of a signal pathway. Unlike a source, it
has one input and one output. Effects can be used anywhere in a chain which will
become a new source, or as the second or later element in a chain whose first
element is a source. The chain will then become a source.

Expressions which have type effect are of one of the following forms:

* `x`, where `x` is a variable which has been bound to something of type effect.
* `x(<args>)` where `<args>` is a sequence of numbers and `x` is bound to an
expression of type effect.
* `{ <effects> }`, where `<effects>` is a sequence of zero or more effects. Note
that the empty chain is an effect which passes its input through unchanged.

### Number

Numbers can be used in arithmetic expressions, as arguments to parameterized
components, and as the channel parameters in an instrument definition. All
numbers in CSound++ are represented as double precision floating point numbers,
and all numeric operations are floating point operations.

Expressions which have type number are of one of the following forms:

* `x`, where `x` is a variable which has been bound to something of type number.
* `x(<args>)`, where `<args>` is a sequence of numbers and `x` is bound to an
expression of type number.
* `<lhs> <op> <rhs>` where `<lhs>` and `<rhs>` have type number and `<op>` is
one of `+`, `-`, `*`, or `/`.
* Any floating point literal.