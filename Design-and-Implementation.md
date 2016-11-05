# Language design and implementation overview

## Language design

_How does a user write programs in your language (e.g., do they type in
commands, use a visual/graphical tool, speak, etc.)?_

Programs in CSound++ consist of a list of written (typed) commands.

_What is the basic computation that your language performs (i.e., what is the
computational model)?_

The computational model for CSound++ is production rules. Each instrument in
the program is a rule for generating sounds based on the input, which is a
musical score in the form of a MIDI file. The parameters from each MIDI event
(which include the note to be played, the "volume" of the note, and so on) are
routed to an instrument based on the MIDI channel from which the event came.
That instrument then produces a sound based on the parameters.

_What are the basic data structures in your DSL, if any? How does a the user
create and manipulate data?_

The basic data structure is called a _chain_. From the
[[documentation|Tutorial#chains]],
>A _chain_ is a pathway through which an audio signal can travel, and it
>consists of one or more _components_, listed in the order that the audio
>signal will travel.

In other words, chains are like circuits for audio signals. Each chain is a
series of components, which are identifiers referring to other chains or to
built-in components. The two types of chains,
[[sources and effects|Tutorial#sources-and-effects]], can be used to generate
and manipulate sounds.

The users can create and manipulate chains through composition, by defining a
new chain whose components reference existing chains.

As an aside, the data structure underlying all of this is a directed acyclic
graph, whose vertices are components and whose edges point from the output of
one node to the input of the next node in the chain.

_What are the basic control structures in your DSL, if any? How does the user
specify or manipulate control flow?_

The only structure in the language that might be considered a control structure
is the [[multiplexer|Tutorial#multiplexers]]. This is a way to take the output
of two parallel chains and combine it into a single audio signal.

_What kind(s) of input does a program in your DSL require? What kind(s) of
output does a program produce?_

The input to a CSound++ program is a MIDI file (which could be a real-time
stream of MIDI events, or a true file from the disk). As described above, the
output is an audio signal, which could be played back in real time via the
computer's digital-audio converter, or which could be saved to a file such as a
WAV.

_Error handling: How can programs go wrong, and how does your language
communicate those errors to the user?_

Aside from the obvious (parse errors, references to unknown identifiers, and so
on) a program could contain type errors. There are four types of data in this
language: numbers, sources, effects, and multiplexers. None of them are
interchangeable. If the programmer uses any of these types where another is
expected, or uses an identifier which represents one type where another is
expected, then a clear error message should be reported to them. The error
message should contain information about the expected type, the actual type,
and some indication of where in the program to look for the error.

These error messages will be communicated to the user as text output from the
compiler.

_What tool support (e.g., error-checking, development environments) does your
project provide?_

The project will provide a compiler which can be used for producing CSound code
and for providing error messages to the user. The project will also provide a
program which wraps CSound and can be used to run the output of the compiler.
This program will provide options for using a MIDI file or a real-time MIDI
stream as input, and for producing real-time audio or writing output to a file.
With this wrapper, the system will be such that the user never has to be aware
that CSound or CSound code is involved in the process.

Both of these tools (the compiler and the runner) will provide a command line
interface. I think it would be really cool to provide an IDE for CSound++,
which integrates these tools together and an editor into a graphical interface,
and which provides features such as syntax highlighting, static error
reporting, and, perhaps most importantly, a MIDI controller GUI so that the
user can try out their instruments as they develop them without having to
attach a physical MIDI controller to their computer. However, developing such a
system will require far more implementation work than language design, and is
therefore probably outside the scope of this class.

_Are there any other DSLs for this domain? If so, what are they, and how does
your language compare to these other languages?_

I have [[already described|Project-Description#motivation]] two kinds of tools
in this domain. One, CSound, is certainly a DSL. The other, a class of tools
called DAWs, is more of an app than a language in my opinion. Regardless, the
Project Description page describes the drawbacks and benefits of these tools
and makes the case for CSound++ in comparison.

I have recently discovered a third solution for the domain, a protocol called
VST. VST provides a standard interface for creating audio plug-ins for many
DAWs. This is useful for two reasons: first it is standardized and therefore
somewhat portable, and second, plug-ins that integrate with existing DAWs
provide an obvious advantage for musicians already familiar with a DAW.

However, VST is not perfect. For one thing, it [requires separate
installations for Windows, Mac OS X and Linux](
https://en.wikipedia.org/wiki/Virtual_Studio_Technology#VST_plugin_standard).
For another, it requires the developer to learn a general purpose programming language, such as [C++ or Java](
https://en.wikipedia.org/wiki/Virtual_Studio_Technology#Programming_languages).

I think there is an interesting potential for an alternative CSound++ implementation which can use CSound++ code to create a VST plug-in, rather than a CSound orchestra. This is something I would like to explore in the
future. However, for this class, based on my relative familiarity with CSound
compared to VST, I plan to stick with the CSound implementation of CSound++.

## Example computations

A very simple type of instrument that one my write in CSound++ is one that has
a single source and a single effect. For example,

[[FM-Example.png|alt="fm"]]

This program creates one instrument, which is triggered by MIDI events on
channel 1. It uses frequency modulation to generate an audio signal, which is
then passed through a compressor effect, and finally to the channel 1 output.
Once it reaches the output, it will be rendered to a file or played over the
computers DAC, depending on the options specified when running the program.

A more complicated example is the following, which is
[[described in detail|Tutorial#putting-it-all-together-sidechain-compression]]
in the tutorial.

[[Sidechain-Example.png|alt="sidechain"]]

Here, we have created two instruments, a kick drum and a bass. The kick
responds to MIDI events on channel 1 and outputs to channel 1 out. The bass is
more interesting. To let the kick cut through the mix a little better, we want
to compress the bass a bit whenever the kick hits. To accomplish this, we feed
the output from channel 1 (the audio produced by the kick drum) back into the
input of the compressor. The output of the bass source also feeds into the
compressor. The compressor then acts as a multiplexer, using these two input
signals to create a single output. The output is the bass signal, compressed
whenever the amplitude of the kick drum exceeds the compression threshold. The
resulting signal is then sent to channel 2 out.

## Language implementation

_Your choice of an internal vs. external implementation and how and why you
made that choice._

The technical problem of efficient real-time sound generation at 44000 Hz is
one that I am not interested in solving for the purposes of this language.
Instead, I plan to use an existing solution. The only solution that has the
flexibility required to build a language on top of is CSound. So if CSound++
were to be an internal DSL, it would have to be implemented in CSound.

Unfortunately, CSound has nowhere near the syntactic flexibility needed to make
it a suitable candidate for hosting an internal DSL. Worse, the syntax that
CSound does have is an obtuse opcode-based one that is intimidating even for
seasoned programmers. Since CSound++ is targeted at non-programmers, it is
clear that CSound is not a good choice of host language.

The only way to use CSound for sound generation without using it as a host
language is to make CSound++ an external DSL which compiles to CSound, and that
is what I plan to do.

_Your choice of a host language and how and why you made that choice._

I will implement the compiler in Scala. The choice was always between Scala and
Haskell, because I have implemented programming languages in those language
before (in CS131 and earlier in CS111), and I am familiar with libraries such
as parser combinators and with common patterns for language implementation in
each.

I ultimately chose Scala after writing an ideal grammar for CSound++. It is not
a "nice" grammar; it's left recursive. Consequently, I was a bit concerned
about having to write a parser. I've used parser combinators in both Haskell
and Scala, and I prefer Scala's implementation, especially because it has
packrat parsers. Given that I find Haskell and Scala to be quite similar in a
lot of other ways, and that I would rather write the parser in Scala, I decided
to go with Scala.

_Any significant syntax design decisions you've made and the reasons for those decisions._

I chose to go with a curly brace syntax for representing chains. For example,
```
my_chain(frequency, velocity) = {
    fm(velocity, frequency, 10) // Frequency modulation sound generator
    compress(40, 3)             // Compress sounds above 40 dB by a factor of 3
    reverb                      // Add reverberation to the sound
}
```
I had originally wanted to go without curly braces, something more like this:
```
my_chain(frequency, velocity)
    fm(velocity, frequency, 10)
    compress(40, 3)
    reverb

```
I think the second option is a bit cleaner, but the first has a key advantage:
it solves the problem of how to represent nonlinear chains (ie those with
multiplexers). Since the beginning and end of a chain are clearly marked with
braces, the multiple input chains can just be listed above the multiplexer, like in this example of a very simple additive synthesis instrument:
```
instr(1) = {
    {
        sine(frequency)
    }
    {
        sine(2 * frequency)
    }
    average     // Combine the preceding chains by taking their average
}
```
This representation has the benefit that it is consistent with how linear
chains are represented: the input(s) are listed above the component they are to
be fed into.

_An overview of the architecture of your system._

The compiler will be broken into three phases. The front end (parser)
translates CSound++'s concrete syntax into abstract syntax. The middle face is
a type-checker, which annotates the abstract syntax with type information and
reports any type errors to the user. This phase will also catch errors like
undefined identifiers, and so any code that passes the typecheck phase will be
a well-formed program. The back end translates the type-annotated abstract
syntax to CSound code, which it then writes to an output file.

From here, the user could use CSound to run the program. However, for
convenience, I will attempt to provide a second executable with the project.
This will be a script that wraps CSound and provides options for using a MIDI
file or real-time MIDI as input, and for producing a WAV file or real-time
audio as output. This is a small subset of the options provided by CSound, so
the purpose of this script is to reduce the complexity of running a program.
