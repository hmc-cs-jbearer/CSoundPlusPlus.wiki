# Project plan

## Language evaluation

CSound++ will be successful if it is possible for users who

  * Have some knowledge in the domain of music production (for example, are
    familiar with basic synthesis and mixing techniques)
  * Do not have prior programming experience

to write basic programs in CSound++ and produce music they can be proud of.

The design of the language can be evaluated in two ways. First, by writing
example programs in the language and comparing the difficulty of writing these
programs to that of equivalent programs in CSound. Second, by finding beta
users and obtaining their feedback about the usability of the language.

The implementation of the language can be evaluated by thorough unit test
coverage.

## Implementation plan

The implementation of this language will be a compiler which outputs CSound
code. This will allow me to use the existing technologies for generating sound
with CSound, thereby eliminating a large part of the backend of the
implementation. Using a compiler as opposed to an internal DSL in CSound is
necessary because of the syntactic rigidities of CSound.

The following implementation plan includes 4 weeks which are primarily
dedicated to design activities: the first two weeks focus on high-level design
including the syntax specification, and the final two weeks focus on language
features.

The middle two weeks focus on building up the backend of the language. One week
is allotted for understanding the techniques for dealing with MIDI data in
CSound, which I know to be a potential tricky area. The second backend week is
dedicated to writing the backend of the compiler, which will be a function from
abstract syntax (specified in week 2) to CSound code.

| Week  | Deliverable                                        |
| ----- | -------------------------------------------------  |
| 10/31 | Design, plan, and example programs in CSound       |
| 11/07 | Concrete syntax, abstract syntax, and parser       |
| 11/14 | CSound system: MIDI interface                      |
| 11/21 | CSound system: Code generation                     |
| 11/28 | Features: frequency modulation and compression     |
| 12/05 | Features: amplitude modulation, EQ, and distortion |

Stretch goal: physical modeling (this will be very difficult to implement).

## Contingency plan

The most likely source of trouble is the CSound stuff. It is possible that I
will run into implementation difficulties that take more than the 2 allotted
weeks to sort out. I've tried to be generous by setting aside 2 contiguous
weeks for this process, so hopefully this won't happen. However, even if it
does, I will have a (featureless) prototype of the language when the backend is
finished. That means whatever time _is_ remaining can still be used to
implement features, and I can sacrifice some of the listed features for a
minimum viable product.

On that note, the number of features I've listed in the last two weeks is
rather ambitious. This is intentional; I should not run out of work to do. If I
can't finish all of the features, it will be okay to sacrifice some as long as
I have one source and one effect. For this reason, the first feature week is
dedicated to frequency modulation (a type of source) and compression (a type of
effect).
