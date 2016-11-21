# Design notebook entry

## Last week's critique

Last week's critique was reassuring, in that Anthony agreed that I seemed to be on the right track
in switching from lots of high-level primitives, to a few low-level primitives with higher level
features implemented in terms of those primitives. He also provided a very useful overview of things
I would have to implement in order to make that transition and arrive at an MVP. I focused getting
those features done this week.

## Description

This was a productive week of implementation. I didn't make a lot of significant design decisions,
but I implemented the following features:

* A CSound header that is prepended to the generated CSound code. This contains some setup code as
well as all built-in primitives.
* An import system. For now, this just consists of a keyword `import` followed by an absolute or
relative file path. Hopefully in the future I can do something more like Scala or Python's package
system.
* A standard library written in CSound++ which is implicitly imported at the beginning of every
CSound++ program. It only has one function in it for now (`fm`, the feature which I wanted for my
MVP) but everything is set up so that it will be easy to add more features to in the future.
* Arithmetic (addition, subtraction, multiplication, and division). This is a generally useful
feature, but I needed in now specifically so that I could implement `fm` in CSound++, rather than in
CSound.
* Various primitives that I hadn't planned to build just yet, but had time for. These include
`compress`, `adsr`, and several different types of filters.
* A nice CLI for building and running programs, as well as a way to run a compiled orchestra file as
if it were a native binary.
* A few example programs.
* A CSound minifier. This was mostly for fun, since I had a little bit of extra time and it's
nowhere near a pressing issue. However, it did turn out to be useful for testing the translator,
since it let's me compare actual output with expected output modulo whitespace and comments.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I talked about this at length in the [[evaluation|Preliminary-evaluation]], but I have one pressing
implementation issue and one design issue.

The implementation issue is an apparent inconsistency between the way CSound++ defines amplitudes
and the way CSound does. CSound++ defines an amplitude as a number between 0 and 1. CSound is not
consistent on the range of values used.

The design issue is multiplexers: how should they look? Can they be done in a way that is consistent
with the existing syntax? I don't know, and my biggest goal for this week is to find a solution.

**What questions do you have for your critique partners? How can they best help
you?**

Do you have any ideas about multiplexers?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 20 hours, but a lot of that was sort of playing around. I probably spent 15 hours on serious
work that needed to be done for the project.
