# Getting started with CSound++

Welcome to CSound++! If you have a desire to explore the potential of computer
generated music, and if you find DAWs limiting or
[CSound](http://www.csounds.com/) intimidating, then you've come to the right
place!

CSound++ is designed to give you the power and flexibility of CSound, while
being understandable and usable even to those without any programming
experience.

Take a few minutes to read this tutorial and you'll be making great digital
music in no time!

## Contents

* [Components: the building blocks of music](#components)
* [Types of components: inputs and outputs](#types-of-components)
* [Chains: one component at a time](#chains)
* [Parallel blocks: all the components at once](#parallel-blocks)
* [Nesting: putting chains and parallel blocks together](#nesting)
* [Parameters: customize your components](#parameters)
* [Instruments: where sound comes from](#instruments)
* [The `channel` source: get some feedback](#the-channel-source)
* [Best practices: constants and functions](#constants-and-functions)
* [Best practices: comments](#comments)
* [Packages and imports: sharing your designs](#packages-and-imports)
* [Putting it all together: sidechain compression](#putting-it-all-together)

## Components

CSound++ is all about generating and manipulating audio signals. Any digital instrument must start
by generating an audio signal from scratch. That signal can then be directed through any number of
effects until you have the sound you want. This is just like recording a track and then adding
effects to it in a DAW.

Every signal source and effect through which your signal passes is called a _component_, and so
components can be thought of as the basic building block of an audio signal chain. Later on in this
tutorial, we'll see how you can compose many smaller components to create your own custom
components, which can then in turn be composed to create other components as well as
[instruments](#instruments).

It would probably be a good idea to familiarize yourself with the [[built-in components|Built-Ins]]
provided by the language, as you'll be using these to build your own components.

## Types of Components

Components can be classified into _types_ based on how many input and output signals they accept.
For example, the built-in component `sine`, which generates a sine wave, has no inputs and one
output. Another built-in, `fm`, also has no inputs and one output. So we would say that `sine` and
`fm` (as well as others) belong to the same type.

Likewise, the built-in `average` can take two input signals and produce a single output by combining
its inputs. Since `average` has two inputs, it belongs to a different type than `sine` and `fm`.
Another member of the two-input-one-output type is `compress`, which we will discuss later in this
tutorial.

We have a special name for the type of component with no inputs and one output &mdash; the type
of which `sine` and `fm` are members. We call these components _sources_, since they act as a source
for generating a signal from scratch. Sources get this special name because of their importance in
creating [instruments](#instruments), which will be discussed later on in the tutorial.

For more discussion about the CSound++ type system, see [[here|Types]].

## Chains

Now that you understand components and their types, let's look at how you can go about creating your
own components. CSound++ provides two ways to create new components. The first involves creating a
_chain_. A chain is simply a series of components through which an audio signal (or multiple
signals) can pass in order. You can define a chain like this:
```
my_chain = {
    sine(1, 440)
    compress(40, 3)
}
```
This defines a simple component called `my_chain`, which generates a sine wave with maximum
amplitude and a frequency of 440 Hz and then passes it through the built-in `compress` effect. Don't
worry about the utility of this particular chain right now; we're just using it as a simple example.

In case it's not yet clear how chains work, we'll describe what happens when `my_chain` is used to
process an audio signal:

* The first subcomponent in `my_chain` is `sine`, which takes no inputs. Therefore, `my_chain` will
take no input signals. Instead, it will generate a signal using `sine`.
* The output of `sine` becomes the input of the next subcomponent, `compress`. Compress processes
that signal and produces one output signal.
* Since there are no components left in the chain, the output of `compress` becomes the final output
of `my_chain`.

From this description, a few general principles should be clear:

1. The number of inputs which a chain expects is the same as the number of inputs its first
component expects.
1. The number of outputs which a chain produces is the same as the number of outputs its last
component produces.
1. The number of outputs produced by each component in the chain must be the same as the number of
inputs expected by the next component in the chain.

Notice that these properties of chains make it easy to figure out the type of any chain you create.
Remember that the type of a component is determined by the number of inputs and outputs it has.
Therefore, to determine the type of a chain, figure out the types of its first and last components.
The type of the whole chain has the same number of inputs as the type of its first component, and
the same number of outputs as the type of its last component.

Once you've created a chain, you can use it elsewhere in your program to build larger chains or, as
we'll see later, to define instruments. For example, you might say:
```
my_chain2 = {
    my_chain
    adsr(0.05, 0.01, 0.7, 0.01)
}
```
This creates a component, `my_chain2`, which uses `my_chain` as a source and then adds an `adsr`
envelope to the signal.

## Parallel Blocks

The second way of creating a component is to use a _parallel block_. These are very similar in
appearance to chains, differing only in the use of the keyword `parallel`. For example,
```
my_parallel = parallel {
    fm(1, 440, 2, 3)
    fm(0.7, 880, 3, 4)
}
```
(Don't worry about the arguments to `fm` right now. Just understand that `fm` is a source; that is,
a component with no inputs and one output, like `sine`. If you're interested in learning more, read
the [[documentation|Built-Ins#fm-source]].)

One thing you should notice about this example is that it doesn't follow the typing rules we
established for chains &mdash; if this were a chain, then the first `fm` should have the same number
of outputs as the second `fm` has inputs. But `fm` has one output and no inputs, so this doesn't
work as a chain.

Fortunately, it isn't a chain &mdash; it's a parallel! And now we see the big difference between
chains and parallel blocks &mdash; chains pass a signal through each of their subcomponents in
order, where the output of one subcomponent becomes the input to the next, and so on. Parallel
blocks, by contrast, define multiple signal paths, each of which is processed by one of the
subcomponents _at the same time_. So in this case, each `fm` describes a parallel signal pathway,
and the overall block has two outputs: one from each path.

To make this crystal clear, we'll look at one more example. This time we'll create a parallel block
which has two inputs, and which processes them both in parallel.
```
my_parallel_effect = parallel {
    adsr(0.01, 0.05, 0.7, 0.01)
    hipass(200, 6, 10)
}
```
Again, don't worry much about what `adsr` and `hipass` do. Just realize that they are both
components which take one input and produce one output. Also, don't worry about how contrived this
example is. It's just an example!

Here we have two effects in parallel, so the overall effect will take two inputs. The first input
will be processed by the first subcomponent, `adsr`. The output of `adsr` will be the first output
of the overall component. The second input will be processed by `hipass`, and the output of that
will be the second output.

In terms of types, it should be clear that the number of inputs to a parallel block is the sum of
the inputs of each subcomponent. Likewise, the number of outputs is the sum of the outputs of each
subcomponent.

## Nesting

Since a chain is made out of components, and a chain _is_ a component, and a parallel block is made
out of components, and a parallel block _is_ a component... it stands to reason that we can use
chains as subcomponents of parallel blocks, and vice versa. This is called nesting, and it is a very
useful technique. Here's an example.

```
foo = {
    parallel {
        sine(1, 440)
        sine(0.7, 880)
    }
    average
}
```

This is perhaps our first somewhat practical example. In it, we create a component called `foo`,
which performs a very simple variation of additive synthesis. We generate, in parallel, two sine
waves. The first is at the fundamental frequency A4 (440 Hz). The second is at the first harmonic,
or twice the fundamental frequency.

The output of the parallel component is both sine waves in parallel. Since the overall component is
a chain, this output becomes the input to the next subcomponent `average`. Fortunately, `average` is
perfectly happy to accept to inputs. It takes the two sine waves and, well, averages them, to get a
single output.

The whole component `foo` then is a source. It has no inputs, since its first subcomponent, the
parallel block, had no inputs. And it has one output, since `average` has one output. This example
should start to give you an idea of how you can combine chains and parallel blocks to create
interesting and complex components.

## Instruments

So now we can define components, which can be used to create and process audio signals. But we want
a way to instruct these components to play certain notes at certain times, in order to create music.
In CSound++, this is accomplished by writing a MIDI score, and mapping each MIDI channel to a
special source called an _instrument_. This is perhaps best illustrated by example:
```
instr(1) = {
    sine(amp, freq)
}
```
That should look pretty familiar; the syntax for declaring an instrument is almost exactly the same
as the syntax we saw earlier for declaring a chain or a parallel block. The only difference is that
instead of giving the instrument a name, we assign the component to `instr(1)`. This tells CSound++
that we are defining an instrument, and that it should play the notes specified on channel 1 of our
MIDI score.

We could have used any channel number between 1 and 16 for our instrument. In fact, we could even
list multiple channels &mdash; say we have two parts in our score, on channels 1 and 2. But even
though these are written as different parts, we want to play them on the same virtual instrument.
Rather than define our instrument twice, with `instr(1) = ...` and `instr(2) = ...`, we can just
write `instr(1, 2) = ...`.

As we saw, the right hand side of the instrument declaration is a chain, just like we were using
earlier. In particular, it is a source: a chain with no inputs and one output. Instruments in
CSound++ are required to belong to the chain type, since, after all, they must end up generating a
sound somehow.

The last curious bit of this example is the reference to `amp` and `freq`. Where did they come from?
Well, since instruments are reading their parts from a MIDI file, they have access to all of the
data provided by the MIDI protocol. The [constant](#constants-and-functions) `freq` just represents
the frequency in Hz of the note that this instrument is supposed to be playing. Similarly, `amp`
represents the amplitude of the note, on a scale from 0 to 1, with 0 being silent and 1 being as
loud as possible.

## The `channel` source

_(Note: this has not yet been implemented, but is coming soon.)_

CSound++ has (or will have) many built-in sources, including some of the most common digital music
generation techniques like frequency modulation, additive synthesis, physical modeling, and so on.
One built-in source which you will not see in any digital music textbook is `channel`. This is
covered in the [[built-in components documentation|Built-Ins#channel-source]], but it gets its own
section here as well, because it behaves a bit differently than other built-in components, and has
some additional constraints.

The `channel` source allows you to create a kind of feedback loop in your
program, by using the output of one of the 16 MIDI channels as a source
elsewhere in the program. Once again, this is best illustrated with an example:
```
sine_channel = 1
verb_channel = 2

instr(sine_channel) = {
    sine(frequency)
}

instr(verb_channel) = {
    channel(sine_channel)
    reverb // Reverb is also unimplemented, but will eventually be included as a built-in
}
```
This example implements a common-enough technique in music production. We have
one instrument playing its part normally. In this case, it just plays a boring
sine wave, but in reality it could be an arbitrarily complicated instrument. We
then have another instrument which doubles the first part, but adds some
reverb. We accomplish this by using `channel(sine_channel)` as the source for
our second instrument. The output of this `channel` source will be whatever the
output of the first instrument is. We can then add effects just like we
normally would; in this case, we add a `reverb` effect.

A couple of subtleties to note here. First, since we are getting our source
directly from the output of another MIDI channel, we are completely ignoring
the notes incoming from channel 2. The reverb instrument will play exactly the
same notes as the sine instrument, whichever notes come in from channel 1. For
this reason, we can actually map the reverb instrument to a channel with no
score, since we're just going to ignore the score anyways. In fact, this is how
this technique should be implemented. Below, we'll see a different technique
that uses the `channel` source as well as the score for both channels.

When using `channel`, there is one pitfall which, though uncommon, you should be aware of, as it
doesn't occur with any other component in the language. Suppose we wrote the following program:
```
instr(1) = channel(2)
instr(2) = channel(1)
```
What would happen if we ran this program? What should be the output of the first instrument? Well,
it should be whatever the output of channel 2 is, which is just the output of the first
instrument....

Uh oh. Seems like we have a problem if two instruments require each other's output to work. For this
reason, code like the example above will not compile in CSound++; instead, you'll get an error
message telling you that you have cyclic `channel` sources.

## Parameters

You don't always want to hardcode the behavior of your chains. For example, say
we have the following setup:
```
envelope = {
    adsr(0.01, 0.05, 0.7, 0.01)
}

instr(1) = {
    sine(frequency)
    envelope
}
```
And suppose now we want to add another instrument, which has a sustain level of 0.5 instead of 0.7.
We'd have to write:
```
envelope2 = {
    adsr(0.01, 0.05, 0.5, 0.01)
}

instr(2) = {
    sine(amp, freq)
    envelope2
}
```

This seems redundant: the code for `envelope2` is almost identical to the code for `envelope`; only
one number is different. Wouldn't it be nice if we could just write one envelope, and let each
instrument tell it which level to use? Behold:
```
envelope(attack, decay, sustain, release) = {
    // This is a trivial example, since we just pass the parameters on to the built-in function adsr
    // But you can imagine doing the same thing in a more complicated scenario.
    adsr(attack, decay, sustain, release)
}

instr(1) = {
    sine(amp, freq)
    envelope(0.01, 0.05, 0.7, 0.01)
}

instr(2) = {
    sine(amp, freq)
    envelope(0.01, 0.05, 0.5, 0.01)
}
```

## Constants and Functions

Now imagine that you have some parameter which really is supposed to be the same for every use of a
component. You could hardcode this parameter, like so:
```
envelope(attack, decay, release) = {
    adsr(attack, decay, 0.7, release)
}
```
This is fine enough, but it's not ideal. For one thing, it's a bit hard to read. It's not obvious at
a glance that the number 0.7 in this context is supposed to represent the sustain level. (OK, it's
a little obvious, but in a nontrivial example it might not be.) In addition, suppose as we're
tweaking our instruments we decide that we'd rather have a sustain of 0.5, not 0.7. We'd have
to search through the program to find the code that uses the level, which is tedious.

_Constants_ can solve both of these problems. A constant is just a way to let a descriptive name,
like `level`, stand for a number, like 3. We've already seen some examples of constants. The
parameters `attack`, `decay`, and `release` in the code above are names which stand for numbers, in
particular, the numbers which are passed to `envelope` by whoever uses it. The MIDI parameters
`freq` and `amp` are also constants.

In our latest example, we would like to declare the sustain level prominently at the top of the
file, so we always know where it is, and any code that uses it becomes more readable. We can do this
quite simply:
```
level = 0.7

envelope(attack, decay, release) = {
    adsr(attack, decay, level, release)
}
```

Just like components, constants can also be parameterized. A parameterized constant is called a
function, and it looks like this:
```
s(x) = x + 1
```
Now `s` refers to the function which takes its argument and adds 1 to it. So `s(0) = 1`, `s(1) = 2`,
and so one.

## Comments

Speaking of readability, we should briefly describe CSound++'s comments.
Two types of comments are supported. Inline comments last from a `//` to the
end of the line:
```
not_a_comment = 1 // Comment until the end of line
```

Block comments are enclosed by `/*` and `*/`, and can span multiple lines:
```
/*
    Comment spanning multiple lines.
*/
```

Comments should be used to document your code &mdash; especially if you are writing a package, which
is meant to be used by other people, every component should have a comment describing what it does.
You can also use comments to clarify any confusing bits of code that you write (try not to write
confusing code though!)

## Packages and Imports

_(Note: this is likely to change significantly in the future, as I want to build a more powerful
package system than what is described here.)_

CSound++ allows you to include code from other files in the programs you write. This is beneficial
for two reasons:

1. It lets you keep code that you reuse often in one, centralized file. The code can then be used in
lots of different programs.
1. It lets you share synths and effects that you develop with other users, by distributing a
package.

Before we get into writing a package (which is a more advanced use of CSound++) we'll talk about how
to use one. Suppose you have a CSound++ package residing in `/path/to/package.csp`. Then you import
the contents of that package in your program by typing `import "/path/to/package.csp"` at the top of
your file. You can then use any components, functions, and constants defined in the package just as
you would if you had defined them in your program.

Many of the built-in components we have seen are implemented this way: they are kept in the package
`standard.csp`, which is implicitly imported at the start of every `CSound++` program.

Now, writing a package. Writing a package is done basically the same way as writing any other
CSound++ program. It is especially important to keep good documentation and comments in a package,
because code in a package is likely to be around a long time and to be used by lots of people. The
only other guideline for package writing is not to include any `instr` definitions. Your package
should consist solely of components, constants, and functions. Users of the package can then define
instruments in their programs which use your components.

## Putting it all together

A common technique in music production is sidechain compression, and it makes
a nicely illustrative example of many of the features we've discussed so far.
In this example, let's say we have a bass part and a kick drum, and we want to
duck the bass a little bit every time the kick hits, so the drum cuts through
the mix a little better. Sidechain compression is the natural way to do this.

To implement sidechain compression in CSound++, we'll need to use parallel blocks, `channel`, and of
course chains and instruments. Let's see how it's done:
```
// Channel mapping
kick_channel = 1
bass_channel = 2

// Compression parameters
c_thresh = 40
c_ratio = 3
c_attack = 0.01
c_release = 0.1

// Source definitions

kick = {
    // Code to create a kick drum sound goes here
}

bass = {
    // Code to create a bass sound goes here
}

// Instruments

// Kick drum instrument
instr(kick_channel) = {
    kick
}

// Bass instrument, with sidechain compression triggered by the kick drum
instr(bass_channel) = {
    parallel {
        bass
        channel(kick_channel)
    }
    sidechain_compress(c_thresh, c_thresh, c_ratio, c_attack, c_release)
}
```
Everything up to and including the instrument definition for the kick drum
should make perfect sense; we've seen it all before. Things get a little weird
when we go to define the bass instrument, but again, this is just combining
features which were discussed above.

First note that we're using a parallel block, which combines two signal pathways, each of which is a
source: the first just uses the code we've already written for our `bass` instrument, while the
second outputs audio from the kick drum track.

Once we've got our two sources in parallel, we need to connect their outputs to the parallel inputs
of a component with two inputs and one output, so that we can output a single audio signal. In this
case, the component we're using is called `sidechain_compress`. This works exactly the same way as
the one-input-one-output `compress`, except that instead of triggering the compressor with the same
signal being compressed (which is effectively what `compress` does) `sidechain_compress` triggers
the compressor based on the second input, but actually compresses the first signal. So the output of
`channel(kick_channel)` will cause the compressor to activate whenever it gets louder than
threshold. But the compressor will then start processing the output of `bass`, and the ultimate
output of the instrument will be the compressed version of `bass`. This is exactly what we wanted.

## The end

You've now had a brief introduction to all of CSound++'s features, and you've
seen an example that puts these features together in a (kind of) interesting
way. That's it! The rest is up to experimentation and creativity. So go forth
and make music!
