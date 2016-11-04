This document describes the language design and motivation from a high-level
point of view, and is kept as a record of the origin of the language. For a
more detailed description of the language, which will be updated as the
implementation progresses, see the [[language documentation|Documentation]].

# Project description

CSound++ is for anyone who wants to turn their personal computer into an easy-
to-use digital music production platform. If you want a more powerful and
flexible tool than your DAW, but you don't want to spend hours learning
CSound's confusing syntax, then CSound++ is for you!

## Motivation

There are currently two kinds of tools that can be used to make digital music.
The first is a DSL called [CSound](http://www.csounds.com/). CSound allows
users to combine oscillators -- primitive signal generation components -- and
effects like filters to literally build from scratch their own digital
instruments. This gives the user a lot of power and freedom to create many
different kinds of instruments, but the oscillator- level of abstraction
requires thinking more technically and less conceptually than many musicians
are used to. For this reason, and because of CSound's intimidating opcode-based
syntax, the language is not very popular outside of academia.

On the other end of the abstraction spectrum are Digital Audio Workstations
(DAWs). Popular DAWs like [Pro Tools](http://www.avid.com/pro-tools/) and [FL
Studio](http://www.image-line.com/flstudio/) usually have built-in digital
"instruments" which user's can program by writing a MIDI score. These are
usually prefabricated instruments that can only be customized by changing
certain parameters. They lack the fluency to combine and compose instruments
which is offered by a language like CSound. As a result, it is possible to get
a range of sounds out of each instrument, but it is hard or impossible to
create completely new instruments.

I believe there is a solution which offers the best of both words. A language
with the flexibility of CSound that operates at a level closer to the musician-
oriented DAWs than to the techie-oriented CSound would provide a solution for
musicians looking for more flexibility than offered by a DAW, but who are put
off by the technicalities of CSound. That language will be CSound++.

## Language domain

This language covers the digital music creation domain. Existing solutions in
this domain are stratified by their level of abstraction. As described above,
there are high-level solutions (DAWs) and a low-level solution (CSound).
CSound++ seeks to occupy the middle ground, providing users with the best of
both worlds in terms of flexibility and usability.

## Language design

CSound++ will provide similar functionality to that of CSound, but will be
designed in a way that should be more familiar to musicians. Instead of
building their instruments from the ground up, musicians will be able to
manipulate and combine powerful built-in concepts like physical modeling,
frequency modulation, and amplitude modulation.

A CSound++ program is a list of instruments (similar to a CSound orchestra
file). Each instrument in the program is mapped to a MIDI channel numbered 1
through 16. This mapping need not be one-to-one, channels can be empty, or more
than one instrument could be mapped to the same channel.

When a program runs, it will take a MIDI score as input. Note that this could
be a precomposed MIDI file, or it could be a stream of MIDI events from a
controller such as a keyboard. As events come in, they are dispatched the
correct instrument(s) based on their channel. The MIDI parameters, like note
number, velocity, and so on, are then used to instruct the instrument to
produce a particular sound. The output sound can then be played on the
computer's speakers, or it can be stored in an audio file such as a WAV or an
MP3.

So how does this sound production happen? This is, of course, the critical
question of this language, and the answer should be quite simple. Any CSound++
instrument is composed of two basic parts. Each instrument has a _source_,
which is the component that accepts the incoming MIDI parameters and generates
a corresponding audio signal. Example sources which should be included in the
language are frequency modulation and physical modeling.

In addition to a source, an instrument may pass its signal through a chain of
_effects_ before outputting it. An _effect_ is just a component which takes as
input an audio signal, and produces an altered signal. Examples include
compression, EQ, and distortion. An instrument which includes an effects chain
would attach the output of its source to the input of the effects chain, and
the ultimate output of the instrument would be the output of the effects chain.

Of course, flexibility is one of the primary goals of CSound++, and so users
will be able to easily define their own sources and effects by combining the
built-in ones either in series or in parallel.
