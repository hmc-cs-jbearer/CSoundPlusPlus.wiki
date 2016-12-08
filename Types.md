# CSound++ Type System

CSound++ is a strongly typed language with type inference. This means that every expression, like
`x + 1` or `fm(amp, freq, ratio, index)` has one of the possible types outlined below. It also means
that if you try to use an expression which has one type in a context that requires another type, the
compiler will complain.

Unlike some other strongly typed languages, CSound++ has no notion of subtyping.
It is impossible to convert an expression from one type to another in this
language.

## The Types

### Number

Numbers can be used in arithmetic expressions, as arguments to parameterized components and
functions, and as the channel parameters in an instrument definition. All numbers in CSound++ are
represented as double precision floating point numbers, and all numeric operations are floating
point operations.

Expressions which have type number are of one of the following forms:

* `x`, where `x` is a variable which has been bound to something of type number.
* `x(<args>)`, where `<args>` is a sequence of numbers and `x` is bound to a function which takes
the proper number of arguments and results in a number.
* `<lhs> <op> <rhs>` where `<lhs>` and `<rhs>` have type number and `<op>` is
one of `+`, `-`, `*`, or `/`.
* Any floating point literal.

### Component

Components are an infinite family of types distinguished by the number of input audio signals they
expect and the number of output signals they produce. For any nonnegative integers `a` and `b`,
there is a distinct type of which any component with `a` inputs and `b` outputs is a member.

Components can be used to build larger components by creating chains and parallel blocks. Components
with no inputs and one output can be used to define instruments.

Expressions which have have component type are of one of the following forms:

* `x`, where `x` is a variable which has been bound to something of component type.
* `x(<args>)` where `<args>` is a sequence of numbers and `x` is bound to a parameterized component
which take the proper number of arguments.
* `{ <components> }`, where `<components>` is a sequence of zero or more components. Note that this
is only a well-typed expression if the output arity of every component in the chain is the same as
the input arity of the next component, if there is one. In this case, the type of the chain is that
of a component with `a` inputs and `b` outputs, where `a` is the number of inputs of the first
component in the chain and `b` is the number of outputs of the last component in the chain.
* `parallel { <components> }`. The type of this expression is that of a component with `a` inputs
and `b` outputs, where `a` is the sum of the number of inputs to each component in the block, and
`b` is the sum of the number of outputs of each component in the block.

### Source

_Source_ is a synonym for a component with no inputs and one outputs. It has its own name due to its
importance in creating instruments: the statement
```
instr(x) = <expr>
```
is well-typed if and only if `x` is a number and `<expr>` has type source.
