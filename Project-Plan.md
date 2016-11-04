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

The [[tutorial|Tutorial]] details all of the features that I currently plan to
implement. Here, I give a three-phase plan for implementing these features.
Each phase will require implementing new features from the top of the stack
(the parser) to the bottom (the translator). The choice of features in each
phase is designed to minimize the time to a prototype and a minimum viable
product, and features added in phase 3 should be considered stretch goals.

The following describes each phase with a target date of completion, a list of
features to be included in that phase, and a grammar describing the changes to
the language with each phase. The inclusive grammar for the completed language
can be found [[here|Grammar]].

### <a name="phase1"></a> Phase 1 (November 20)

* Top level constant declarations
* Top level unparameterized sources and effects
* Built-in FM source
* Built-in compressor effect

```
<program> := <statement>*

<statement> := <declaration> | <instrument>

<declaration> := <ident> = <ident>
               | <ident> = <number>
               | <ident> = <chain>

<instrument> := instr( <channels> ) = <chain>

<channels> := <ident>
            | <number>
            | <ident>, <channels>
            | <number>, <channels>

<chain> := { <component>* }

<component> := <ident>
```

The identifiers `fm` and `compress` are built in, and can be used like so:
```
fm(amplitude, frequency, index)     // This is a source
compress(threshold, ratio)          // This is an effect
```

### Phase 2 (November 27)

* Parameterized sources and effects
* Arithmetic

```
<declaration> := <ident> = <expr>
               | <ident>( <ident>* ) = <chain>

<component> := <ident>( <params> )

<params> := <ident>
          | <number>
          | <expr>
          | <ident>, <params>
          | <number>, <params>
          | <expr>, <params>

<expr> := <expr> + <term>
        | <expr> - <term>
        | <term>

<term> := <term> * <factor>
        | <term> / <factor>
        | <factor>

<factor> := <ident> | <number> | ( <expr> ) | <factor> ^ <factor>
```

### Phase 3 (December 4)

* Multiplexers
* Built-in average and side-chain compression multiplexers
* Built-in channel source

```
<declaration> := <ident> = <mux>
               | <ident>( <ident>* ) = <mux>

<component> := <mux>

<mux> := <chain>* <ident>
       | <chain>* <ident>( <params> )
```

## Contingency plan

The most likely source of trouble is the CSound stuff. It is possible that I
will run into implementation difficulties that take a while to sort out.
However, the plan detailed above is designed so that it's not the end of the
world if I miss a deadline. For demo purposes, and as long as I have a solid
design on paper for the language as a whole, the only phase that absolutely
must be implemented is phase 1. This should be more than doable even if I run
into implementation problems. Phase 2 would be very nice to have done for the
demo, but phase 3 is not strictly necessary for a prototype, and so the
implementation of phase 2 could roll over into phase 3's alloted time if
necessary. In addition to all of that, I've left the last week before demos
free in case of last minute unforeseen problems.
