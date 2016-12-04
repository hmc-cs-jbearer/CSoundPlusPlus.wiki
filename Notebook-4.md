# Design notebook entry

## Last week's critique

Anthony helped me choose from several proposals for the multiplexer syntax, and we eventually
settled on one which seemed to give the benefits of all the possible implementations, with a few
compromises as well, of course. But actually, the most helpful thing was not the critique but rather
reading over Anthony's notebook entry. He came up with a `parallel` block syntax which allowed him
to solve a similar problem, and I realized I could apply something very similar to my multiplexer
problem. This allowed me to design multiplexers (and actually a more general feature, see below) in
a way that was, I believe, more elegant and flexible than any of the proposals.

## Description

I finally solved the multiplexer problem, and in fact the solution was, in a way, not to build
multiplexers at all. In fact, I also abandoned the concepts of sources and effects! These three
concepts are replaced by the more general concept of a component. Components are an infinite family
of types, where a particular Component type has a set number of inputs and outputs. So, the type
formerly known as Source is now a Component with no inputs and one output. Effects are Components
with 1 input and 1 output, and Multiplexers are a family of Components with more than 1 input and 1
output.

But there could in principle be other types of components, combining an arbitrary number of inputs
and outputs. This is all accomplished through the `parallel` block. This simply says, "play these
signals in parallel instead of in series." So the component
```
parallel {
    source
    effect
}
```
has 1 input and 2 outputs. If a block has multiple inputs, such as
```
foo parallel {
    effect1
    effect2
}
```
the inputs are assigned to the various components in the order in which they are passed into the
block. So if we were to write
```
{
    parallel {
        source1
        source2
    }
    foo
}
```
the output of `source1` would be passed to `effect1`, and the output of `source2` would be passed to
`effect2`.

Note that a `parallel` block is itself a component, and so can be used as a component in a chain, as
seen in the previous example. Likewise, a chain can be used as a component in a parallel block. See
[here](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/blob/master/resources/examples/parallel.csp)
for a few more practical examples.

This week, I also looked into CSound plugins a bit. A CSound plugin is a shared library which
exposes various opcode definitions. It can be dynamically loaded by the CSound system at runtime. By
writing CSound plugins which use the CSound API, I can do some things I can't do by writing custom
opcodes in CSound. For example, CSound has no language-level support for variadic opcodes. But I was
able to implement a variadic `average` opcode in C by writing a CSound plugin. I'll definitely need
to use this functionality to implement `channel`, because it needs to play nicely with `out` in a
way which is only possible by digging into the internals a little bit. I believe the built-in
language features will ultimately consist of three layers, in order of increasing abstraction:

1. `libcsoundpp.so`: a shared library containing opcodes which cannot be implemented in CSound, like
`average` and `channel`.
1. `preamble.csd`: opcodes which _can_ be implemented at the CSound level, but which _cannot_ be
implemented in terms of other built-ins.
1. `lib/standard.csp`: components written in CSound++ in terms of the opcodes defined at the two
lower levels.

## Questions

**What is the most pressing issue for your project? What design decision do you need to make, what
implementation issue are you trying to solve, or how are you evaluating your design and
implementation?**

I want to add overloading by input arity. This will allow me to implement, for example, a version of
`compress` which takes one signal and performs regular compression, and another version which takes
two input signals and performs sidechain compression. The work which will be required to add this to
the type system will also be useful when it comes time to add variadic components.

Note that this kind of overloading (_input_ based) is different from overloading based on
_parameters_. The former enables me to write two versions of `compress` _with the same parameters_,
one which expects one input and another which expects two. The latter would allow me to do things
like write different versions of the 1-input `compress` with different parameters, and I could then
implement things like default parameters. I would like to implement parameter-based overloading as
well, but it is less pressing.

Constraints on input overloading:

* Based on inputs only. An overload with a particular number of inputs must have a fixed number of
outputs.
* There may be no more than one overload of a given symbol with the same number of inputs.
* At first (hopefully this will change) overloading may not be used where it makes type inference
ambiguous. See below for details.

**What questions do you have for your critique partners? How can they best help
you?**

There's a problem with how overloading and type inference work together. Consider the block
```
parallel {
    comp1
    comp2
}
```
and suppose we know this block must have 4 inputs. Further, suppose that comp1 has overloads
which allow it to take 1 or 2 inputs, while comp2 has overloads which allow it to take 2 or
3 inputs. We cannot decide based on the number of inputs which overloads to choose: we could
choose either the 2/2 combination, or the 1/3 combination.

The easiest thing to do in this situation would be to error out and tell the user not to mix
overloading with `parallel` blocks in that way. But there ought to be a way for the user to
explicitly tell the typechecker how many inputs `comp1` gets and how many `comp2` gets. I imagine a
syntax like this:
```
parallel {
    1 -> comp1
    3 -> comp2
}
```
When it sees this, the typechecker would treat `comp1` the same way it would if `comp1` only had one
overload, which takes one input, and likewise for `comp2`. It would then simply check that these
forced overload resolutions were consistent with the context in which they appear (ie. the whole
block needs 4 inputs, and 1 + 3 = 4, so this is consistent).

The user could also partially constrain the overload resolution process and let the typechecker
deduce the rest. In our example, it would actually be sufficient to write
```
parallel {
    1 -> comp1
    comp2
}
```
and let the typechecker figure out that `comp2` needs 3 inputs.

With this added syntax, even if the typechecker cannot infer the correct overloads to use, it would
be able to provide a more helpful error message, along the lines of
> Overload resolution is ambiguous. Consider using an explicit overload selector. For example, "1
> -> comp1"

What do you think of this idea?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 6 hours this week, and a few hours last weekend over break.
