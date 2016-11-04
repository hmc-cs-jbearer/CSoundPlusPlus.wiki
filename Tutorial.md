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

## Chains

CSound++ is all about generating and manipulating audio signals. Any digital
instrument must start by generating a signal from scratch. That signal can then
be directed through any number of effects until you have the sound you want.
This is just like recording a track and then adding effects to it in a DAW.

Whether creating instruments or effects, the basic unit that you will work with
in CSound++ is called a _chain_. A chain is a pathway through which an audio
signal can travel, and it consists of one or more _components_, listed in the
order that the audio signal will travel. You can define a chain like this:
```
{
    sine(440)
    compress(40, 3)
}
```
This simple chain generates a sine wave at 440 Hz and then passes it through
the built-in `compress` effect.

When you are creating chains, you will often want to give them a name so that
you can refer to them in other parts of the program. You can do this quite
easily:
```
simple_chain1 = {
    compress(40, 3)
}

// Later in the program:
simple_chain2 = {
    sine(440)
    simple_chain1
}
```
Here, `simple_chain2` is equivalent to the unnamed chain we created in the
first example, because it generates a sine wave and then passes the signal
through `simple_chain1`, which simply adds the compression effect.

## Sources and Effects

In the example above, notice that there is an important distinction between
`simple_chain1` and `simple_chain2`. The difference is this: `simple_chain1`
does not produce any audio; it simply takes whatever signal it is given,
compresses it, and then output the results. A chain like this is called an
_effect_.

`simple_chain2`, by contrast, generates a sound from scratch. We call chains
like this _sources_.

It's important to understand this distinction, because sources and effects are
not interchangeable. You can't use an effect where a source is required,
because the effect won't produce any audio. Likewise, it wouldn't make sense to
use a source in place of an effect, because unlike the effect, the source is
not expecting to receive an input signal.

In general, any chain which is made up of a source followed by any number of
effects will be a source, because it is capable of producing audio. An effect
chain is one made up entirely of effects, so that we can give it an input
signal which will pass through each effect in the chain in series.

## Instruments

So now we can define chains, which can be used to create and process audio
signals. But we want a way to instruct these chains to play certain notes at
certain times, in order to create music. In CSound++, this is accomplished by
writing a MIDI score, and mapping each MIDI channel to a special source called
an _instrument_. This is perhaps best illustrated by example:
```
instr(1) = {
    sine(frequency)
}
```
That should look pretty familiar; the syntax for declaring an instrument is
almost exactly the same as the syntax we saw earlier for declaring a named
source chain. The only difference is that instead of giving the instrument a
name, we assign it to `instr(1)`. This tells CSound++ that we are defining an
instrument, and that it should play the notes specified on channel 1 of our
MIDI score.

We could have used any channel number between 1 and 16 for our instrument. In
fact, we could even list multiple channels &mdash; say we have two parts in
our score, on channels 1 and 2. But even though these are written as different
parts, we want to play them on the same virtual instrument. Rather than define
our instrument twice, with `instr(1) = ...` and `instr(2) = ...`, we can just
write `instr(1, 2) = ...`.

As we saw, the right hand side of the instrument declaration is a chain, just
like we were using earlier. Now it's important to remember the distinction
between source chains and effect chains, because the instrument's job is to
produce sound &mdash; the chain assigned to each instrument must be a source
chain; anything else is an error.

The last curious bit of this example is the reference to `frequency`. Where did
that come from? Well, since instruments are reading their parts from a MIDI
file, they have access to all of the data provided by the MIDI protocol. The
[constant](#constants) `frequency` then just represents the frequency in Hz of the note that
this instrument is supposed to be playing. You can also use other MIDI
parameters like `velocity` in the same way.

## Parameters

You don't always want to hardcode the behavior of your chains. For example, say
we have the following setup:
```
my_compressor = {
    compress(40, 3)
}

instr(1) = {
    sine(frequency)
    my_compressor
}
```
And suppose now we want to add another instrument, which has a compression
threshold of 60dB instead of 40dB. We'd have to write:
```
my_compressor60 = {
    compress(60, 3)
}

instr(2) = {
    sine(frequency)
    my_compressor60
}
```

This seems redundant: the code for `my_compressor60` is almost identical to the
code for `my_compressor`; only one number is different. Wouldn't it be nice if
we could just write one compressor, and let each instrument tell it which
threshold to use? Behold:
```
my_compressor(threshold, ratio) = {
    compress(threshold, ratio)
}

instr(1) = {
    sine(frequency)
    my_compressor(40, 3)
}

instr(2) = {
    sine(frequency)
    my_compressor(60, 3)
}
```

Obviously, this example is contrived and not very interesting, since all
`my_compressor` does with its parameters is pass them on to the built-in
`compress` effect. However, as you start writing more complicated custom
instruments, you'll find yourself using this feature quite a bit.

## <a name="constants"></a> Constants

Now imagine that you have some parameter which really is supposed to be the
same for every use of a chain. You could hardcode this parameter, like so:
```
compress_3(threshold) = {
    compress(threshold, 3)
}
```
This is fine enough, but it's not ideal. For one thing, it's a bit hard to read. It's not obvious at a glance that the number 3 in this context is supposed to represent a compression ratio. In addition, suppose as we're tweaking our instruments we decide that we'd rather have a compression ratio of 2, not 3. We'd have to search through the program to find the code that uses the compression ratio, which is tedious.

_Constants_ can solve both of these problems. A constant is just a way to let a
descriptive name, like `ratio`, stand for a number, like 3. We've already
seen some examples of constants. The parameter `threshold` in the code above is
a name which stands a number, in particular, the number which is passed to
`compress_3` by whoever uses it. The MIDI parameters `frequency` and `velocity`
are also constants.

In our latest example, we would like to declare the compression ratio
prominently at the top of the file, so we always know where it is, and any code
that uses it becomes more readable. We can do this quite simply:
```
ratio = 3

compress_n(threshold) = {
    compress(threshold, ratio)
}
```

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

## Multiplexers

So far, we have only dealt with linear signal paths. That is, a signal
originates at a source, and then passes through one effect at a time until it
reaches the output. Further, each effect has exactly one input and one output.

A _multiplexer_ is an advanced feature that lets us break out of line. It works
sort of like an effect, but it has two or more inputs which it combines into a
single output. Soon, we'll describe how you can create your own multiplexers
just like you create your own sources and effects. But first, to clear up any
confusion, let's look at an example of how you might _use_ a multiplexer.
```
instr(1) = {
    {
        sine(frequency)
    }
    {
        sine(2 * frequency)
    }
    average
}
```
The multiplexer in this example is `average`, which is built in to CSound++ and
is perhaps the simplest example of a multiplexer. It takes any number of audio
signals as inputs and outputs the average of its input signals. To use
`average`, we list all of the chains we would like to use for inputs, and then
we call `average` like we would any other effect.

Now let's look at how we might write our own `average` multiplexer. (Like all
of our examples so far, this is rather contrived and relies heavily on the
built in functionality to illustrate the syntax for defining a multiplexer. You
can imagine how you could use the same pattern to define more complicated
custom multiplexers.)
```
my_average = {
    {}
    {}
    average
}
```
That looks pretty confusing, so let's unpack what's going on here. First note
that if you squint, the definition of `my_average` looks just like the
definition of any other chain &mdash; we have a name, an equals sign, and a
definition enclosed by curly braces.

OK, so far so good, but what's this weirdness inside the curly braces? Well,
the pair of empty `{}`s is simply defining two trivial chains; all they do is
pass their inputs through unchanged. Since neither of the `{}` chains produces
any audio on its own, these chains are both effects. That means in order for
`my_average` to work, we would need to connect it to two incoming signals.
That's all a multiplexer is: a chain containing two or more parallel effects
chains, each waiting for an input. Notice that any multiplexer you define will
have to rely on a simpler multiplexer to combine its input chains into a single
output. That lower-level multiplexer could be a built-in, or it could be
another custom multiplexer you've define, which in turn uses another, and
another, until you finally reach a built-in.

Of course, you would almost never see such a trivial example as the one above,
with its pointlessly empty effects chains. Let's look at a _slightly_ less
contrived multiplexer:
```
funny_average = {
    {
        compress(threshold, ratio)
    }
    {
        reverb
    }
    average
}
```
This is much closer to the way you would actually define a multiplexer. It
expects two input signals. It applies compression to the first and reverb to
the second, and then averages the results &mdash; that is, the compressed and
reverberated signals &mdash; to produce its output.

## The `channel` source

CSound++ has (read: will have) many built-in sources, including some of the
most common digital music generation techniques like frequency modulation,
additive synthesis, physical modeling, and so on. One built-in source which you
will not see in any digital music textbook, and which therefore deserves
attention here, is `channel`.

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
    reverb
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

Also, as an aside, note how we've used constants to make this code both
readable and modular. Rather than hard code the channel numbers in the `instr`
declarations, we've defined them as constants at the top of the file. That way,
it's immediately obvious what we mean when we say `channel(sine_channel)`. In
addition, if we later decide we want the sine instrument to play what's on
channel 3, say, then all we have to do is change the definition of
`sine_channel`. The reverb instrument will then automatically get its input
from the correct channel.

## Putting it all together: Sidechain Compression

A common technique in music production is sidechain compression, and it makes
a nicely illustrative example of many of the features we've discussed so far.
In this example, let's say we have a bass part and a kick drum, and we want to
duck the bass a little bit every time the kick hits, so the drum cuts through
the mix a little better. Sidechain compression is the natural way to do this.

To implement sidechain in CSound++, we'll need to use multiplexers, `channel`,
and of course chains and instruments. Let's see how it's done:
```
// Channel mapping
kick_channel = 1
bass_channel = 2

// Compression parameters
c_thresh = 40
c_ratio = 3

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
    {
        bass
    }
    {
        channel(kick_channel)
    }
    compress(c_thresh, c_ratio)
}
```
Everything up to and including the instrument definition for the kick drum
should make perfect sense; we've seen it all before. Things get a little weird
when we go to define the bass instrument, but again, this is just combining
features which were discussed above.

First note that we're using a multiplexer; you can tell by the way we have
defined two consecutive unnamed chains within the outermost chain. Each chain
is a source: the first just uses the code we've already written for our `bass`
instrument, while the second outputs audio from the kick drum track.

Once we've got our two sources in parallel, we need to connect their outputs to
the parallel inputs of a multiplexer, so that we can output a single audio
signal. In this case, the multiplexer we're using is called `compress`. We've
seen something called `compress` before, but in a different context. The
`compress` we know is just a regular effect: it takes one input signal, and
outputs a compressed signal. But, as you can see here, `compress` can also be
used as a 2-way multiplexer. When used this way, we get sidechain compression.
The first input chain is the signal we want to compress; that's our bass in
this example. The second chain is the signal we're using to trigger the
compression. The output is the first signal, compressed whenever the second
signal exceeds the threshold. Two inputs, one output: multiplexer.

You can see from this that the ordinary `compress`-with-one-input, which we've
been using the whole time, is really just a shorthand way of writing the
sidechain version, where both the input signal and the trigger signal are the
same.

## The end

You've now had a brief introduction to all of CSound++'s features, and you've
seen an example that puts these features together in a (kind of) interesting
way. That's it! The rest is up to experimentation and creativity. So go forth
and make music!
