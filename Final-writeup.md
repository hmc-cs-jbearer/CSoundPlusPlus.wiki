* [Introduction](#introduction)
    - [Domain and Target Audience](#domain-and-target-audience)
    - [Motivation](#motivation)
* [Design](#design)
    - [Syntax](#syntax)
    - [Data and Control Flow](#data-and-control-flow)
    - [Compile Time: Options and Error Reporting](#compile-time-options-and-error-reporting)
    - [Run Time: Inputs, Outputs, and Computational Model](#run-time-inputs-outputs-and-computational-model)
    - [Tool Support](#tool-support)
* [Examples](#examples)
* [Implementation](#implementation)
    - [Languages](#languages)
    - [Architecture](#architecture)
        + [Front End: Lexer and Parser](#front-end-lexer-and-parser)
        + [Middle End: Abstract Syntax and Typechecker](#middle-end-abstract-syntax-and-typechecker)
        + [Back End: Translator](#back-end-translator)
* [Evaluation](#evaluation)
    - [How DSL-y is It?](#how-dsl-y-is-it)
    - [What Works?](#what-works)
    - [What Could Be Better?](#what-could-be-better)
    - [Evaluation Strategies](#evaluation-strategies)
    - [Difficulties](#difficulties)

# Introduction

CSound++ is a high-level domain-specific language for digital sound generation. The mission of this
language is to provide a method for creating digital music which combines the best features of
existing solutions, offering a powerful and intuitive music production system which is as usable for
musicians as it is for programmers.

## Domain and Target Audience

CSound++ will allow users to create digital synthesizers and audio effects by writing software.
While one could perform some of the techniques which are traditionally accomplished by using a
digital audio workstation (DAW), CSound++ is not intended to act as a substitute for a DAW. For
example, one would not record or mix an entire musical production in CSound++. Instead, the language
focuses on a small subset of the features contained in most DAWs, and aims to improve on those
features by adding more power and flexibility without sacrificing ease of use. CSound++ is a tool
which can be used _in conjunction with_ a DAW to create a digital music composition.

The anticipated typical user of CSound++ is a reasonably experience musician, producer, or audio
engineer who does not necessarily have a strong programming background. Consequently, the language
and the associated [[documentation|Documentation]] assumes that the user/reader is familiar with
common techniques for audio synthesis and production. However, the language is designed to be
intuitive for users who have never programmed before, and the documentation assumes no prior
programming knowledge, stressing things like good programming practice in addition to providing
CSound++ specific instruction.

## Motivation

There are currently two kinds of tools that can be used to make digital music. The first is a class
of tools called Digital Audio Workstations (DAWs). Popular DAWs like
[Pro Tools](http://www.avid.com/pro-tools/) and [FL Studio](http://www.image-line.com/flstudio/)
usually have built-in digital "instruments" which users can program by writing a MIDI score. These
are usually prefabricated instruments that can only be customized by changing certain parameters.
They lack the fluency to combine and compose instruments; thus, while it is possible to get a range
of sounds out of each instrument, it is hard or impossible to create completely new instruments.

On the other end of the abstraction spectrum lies an excellent DSL called
[CSound](http://www.csounds.com/). CSound is extremely powerful and flexible. It allows users to
work at as low of an abstraction level as they would like, even down to extending the language
itself via the C API. However, this power comes at a cost &mdash; CSound is not an easy language to
learn and use. The opcode-based syntax is intimidating and confusing. The paradigm is primarily
imperative: users must assign the results of each opcode they call to a variable, and then say what
to do to that variable next, and so on.

CSound++ attempts to offer the best of both worlds. It's paradigm is more descriptive than that of
CSound, and consequently it is able to operate at a level closer to the level at which a musician
thinks. However, it still offers the fluency and flexibility of a language. Everything in CSound++
can be combined and composed with very little overhead. A CSound++ program is simply a description
of how the building blocks should combine to form a solution.

# Design

## Syntax

A CSound++ program consists of a list of typed statements. There are three kinds of statements in
CSound++:

1. An import statement, which looks like `import "/path/to/library.csp`, instructs the compiler to
bring any definitions in `library.csp` into the abstract syntax tree for the program currently being
compiled. This process is recursive if the imported library also has imports; however, any given
file can only be imported once. If the compiler encounters an import statement for a file which has
already been imported, the second import statement is ignored.
1. An assignment, which can have the for `<id> = <expr>` or `<id>(<params>) = <expr>`. The first
form defines a constant mapping from the identifier `<id>` to the value of `<expr>`, which can be a
numeric expression, a variable or function, or a component. (See below for more detailed discussion
of data types in CSound++, including numbers and components). The second form is similar, but
defines a parameterized function. When the function is evaluated, values are assigned to the
parameters, which can then be used in the body of the function. CSound++ uses call-by-value for
parameter passing.
1. An instrument, which has the form `instr(<channels>) = <expr>`, where `<channels>` is a
comma-separated list of numbers or expressions with type number. `<expr>` must have type source.
This statement causes incoming MIDI messages on any of the listed channels to be played by the
instrument defined by `<expr>`.

The most powerful features of CSound++'s syntax are [[chains|Tutorial#chains]] and
[[parallel blocks|Tutorial#parallel-blocks]], which allow the user to create new components by
combining existing ones in a descriptive way. These structures are described more in the section
below. They are also described in greater detail in the [[tutorial|Tutorial]].

## Data and Control Flow

The fundamental data item in CSound++ is an audio signal. That's what a user is concerned with
creating and manipulating, and that's what the features of the language are designed to facilitate.
Audio signal processing is achieved by piecing together modular processing units called
[[components|Tutorial#components]]. Components are the building blocks of an audio signal pathway.
Each component accepts a certain number of input signals, processes those signals in some way, and
produces a certain number of output signals. Components can also create audio signals. There are
many built-in components which take no inputs, but generate and output a new signal.

CSound++ provides two control structures which make it very easy to create new components by
combining existing ones. The first is a [[chain|Tutorial#chains]], which describes a sequence of
components through which the input signals should pass in series. That is, the output of the first
component becomes the input to the next component and so on. The second control structure is called
a [[parallel block|Tutorial#parallel-blocks]]. It maps each of the input signals to one of the
subcomponents of the block, creating a set of parallel signal paths. Since chains and parallel
blocks themselves define components, they can be nested inside of each other to create arbitrarily
complex "audio circuits".

The chain/parallel method of control flow is well-suited to the domain, because it mimics the way
effects chains are created in a typical DAW. Therefore, creating a new component should feel to a
domain expert like they are simply describing the effects chain that they want to create.

In addition to audio signals, CSound++ has another kind of data, numbers. These are used primarily
as parameters for components, and can be manipulated with basic arithmetic operations and by writing
functions which result in a number.

For more discussion of components and numbers, see the [[type system documentation|Types]].

## Compile Time: Options and Error Reporting

The compilation process is very simple. The usage of the compiler is as follows:
```
cspp compile [options] <file>

Compile the CSound++ program written in <file>.

Options:
  -h | --human-readable
        generate readble CSound code (results in larger output files)
  -d | --debug
        compile with debug information, which can be used by CSPP analysis tools
  -o <file> | --out <file>
        place the output into <file> (default is stdout)
```

There are a few classes of errors which can occur at compile time:

* Syntax errors: either an invalid token or a token used in an invalid context.
* Type errors: using a value of one type where another type was required. See [[here|Types]].
* Semantic errors: the broadest class of errors. May include things like referencing an unknown
identifier, redefining a known identifier, importing a file which does not exist, etc.

All of these errors are caught by the compiler. In every case, a descriptive error message is
reported along with the name of the file in which the error was encountered and the line and column
at which the error occurred.

Because CSound++ is strongly typed, any code which is accepted by the compiler is guaranteed to run
successfully, as long as the inputs to the compiled program (i.e. the path to the MIDI file
containing the score) are valid. Testing so far supports this notion.

## Run Time: Inputs, Outputs, and Computational Model

A compiled program can be run with the following command:
```
cspp play [options] <program> <score>

Play the MIDI score contained in <score> using the instruments defined by <program>

Options:
  -o <file> | --out <file>
```

In addition, on any sane operating system (sorry, Windows) which recognizes shebangs, the compiled
program in `/path/to/program` can be run as follows:
```
/path/to/program [options] <score>
```
This method of running a program accepts the same options as `cspp play`.

It should be obvious from this that a CSound++ program takes one input, the path to a MIDI file
containing the score to perform. The output of the program is the generated audio data. This is
played on the computer's speakers by default, but can instead be written to a .wav file with the
`-o` option.

There are actually two computational models underlying CSound++. The first is the construction of a
dependency graph. This happens at compile time, and involves generating for each component the
directed acyclic graph which describes the path of audio signals through that component. In the
current implementation, the graph is representing by assigning an identifier to the output of each
subcomponent, and assigning the same identifier to the input of the next component the signal should
pass through. The information encoded in the graph facilitates the translation to CSound, which
requires this labeling of inputs and outputs. One could argue that this graph construction is the
primary benefit offered by CSound++ over CSound, because it allows users to simply describe their
components and let the system implement the structure.

The second computation happens at runtime, and (at least in this implementation) is handled
entirely by CSound's runtime system. This computation is the production of audio signals given a
stream of MIDI events, and is best modeled as production rules. One can think of each instrument in
a CSound++ program as a rule which describes how to produce an audio signal given an incoming MIDI
event.

## Tool Support

The `cspp` program described above provides support for compiling and playing CSound++ programs. It
also provides error checking, since the compiler provides error checking.

In addition, the repository [CsppSublime](https://github.com/hmc-cs-jbearer/CsppSublime) contains a
Sublime Text plugin with some CSound++ support. For now, the only feature of this plugin is a syntax
definition file, which provides syntax highlighting, and a comments file, which enables Sublime's
Toggle Comment command to work properly.

In the future, I would like to expand this plugin to include many of the features one might find in
an IDE. These could include a linter (which would really just be an interface to the parser and
typechecker), a build system (interface to `cspp`), and a GUI window with a keyboard, so that the
user could get some real time feedback.

Unfortunately, for now there is just `cspp` and syntax highlighting.

# Examples

A handful of example programs can be found
[here](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/tree/master/resources/examples).

For the more interesting ones, the output generated by running the program with
[pentatonic.mid](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/blob/master/resources/examples/pentatonic.mid)
as input is included. The output files have the same names as the programs that generated them, with
a .wav extension.

Note that, sadly, the file
[parallel.csp](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/blob/master/resources/examples/parallel.csp)
does not compile with the current implementation, because `channel` has not yet been implemented.
However, the first part of the program, which demonstrates a parallel block with the `average`
component, does work. The output of just that code is included in `parallel.wav`.

There are also numerous examples in the [[tutorial|Tutorial]].

# Implementation

## Languages

CSound++ is an external DSL which compiles to CSound. The advantages of using CSound as a target
language should be fairly clear; it has a powerful audio synthesis and manipulation framework
built-in, which means most of the more technical parts of the semantics of CSound++ are deferred to
CSound. It is also, according to its README, "user-programmable and user-extensible" (through
user-defined opcodes and through its API). This makes it a convenient platform on which to build a
language.

One may ask why CSound++ was not written as an internal DSL in CSound. The reason is that CSound's
syntax was deemed inadequate for the project's purposes. As extensible as CSound is, it is
impossible to break out of the imperative, opcode-based syntax through the normal methods. To do so
would require changing the way CSound is parsed, and at that point there would be no reason not to
just write a parser for an external language.

In addition to compiling to CSound, the project includes a small amount of hand-written CSound code
which defines some built-in primitives, and is prepended to every generated program.

The compiler itself is written in Scala. The host language could be chosen
without regard for the language's support for audio processing libraries and the like, since that
part of the project is handled by CSound. Scala was chosen for two reasons:

1. It has good support for general language implementation features, especially an excellent parser
combinators library.
1. Since it runs on the JVM, it is cross-platform.

Finally, there is a small amount of Python code which interfaces with CSound by launching the
program `csound` as a subprocess. This simplifies the process of running a compiled CSound++
program, which of course must be interpreted by `csound`. Python was used for this because its
`subprocess` library is better than the equivalent in Scala.

## Architecture

The architecture of the language consists of three layers, described in detail below. The front end
handles tokenization and parsing; the middle end defines an abstract syntax and performs a
transformation on that abstract syntax (typechecking); and the back end handles CSound code
generation.

### Front End: Lexer and Parser

The first step in compiling a program is tokenization. This is handled by the object 'CsppLexer',
which uses Scala's Parser Combinators library with `RegexParsers` to break the incoming character
stream into a sequence of tokens. The primary purpose of having a lexer, rather than just parsing
the input string directly, is to differentiate between keywords and identifiers. This is tedious to
do in the parser, because if the parser is expecting an identifier and sees a string that matches,
its default behavior is to just accept that string. However, if the string is really a keyword, the
compiler should emit an error message, and so the parser would have to explicitly check if every
potential identifier was a keyword.

The next step is parsing. The parser also uses Parser Combinators, and makes use of `PackratParsers`
to handle the left-recursive [[grammar|Grammar]]. The parser's job is to analyze the incoming token
stream and produce an abstract syntax tree (actually a forest). For most tokens, this is a
straightforward transformation. The only time it gets a bit complicated is with `import` statements.
When parsing an import statement, the compiler invokes itself recursively on the imported file,
stopping after the abstract syntax forest has been produced. The abstract syntax produced from
parsing the import statement is that produced from parsing the imported file. The parser keeps track
of all files it has imported so far, and ignores repeated attempts to import the same files.

Both the lexer and the parser use the `positioned` combinator to annotate their outputs with
location tags, so that error messages can report the location where the error occurred.

### Middle End: Abstract Syntax and Typechecker

The abstract syntax consists of a trait/class hierarchy. All abstract syntax elements extend
`trait ASTElem`, which itself extends `CsppPositional`, containing the location annotation described
above.

The top level of the abstract syntax is a sequence of `Statement`s. There are two types of
statements in the abstract syntax:

* `case class Assignment(name: Ident, params: Seq[Ident], definition: Expr) extends Statement`

Binds the value `definition` to the function called `name`, which takes parameters identified by
`params`.

* `case class Instrument(channels: Seq[Expr], definition: Expr) extends Statement`

Represents the definition of an instrument, whose source is the value of `definition`, and which is
mapped to the specified MIDI `channels`.

Note that the `import` statement is not represented in the abstract statement, because these
statements are replaced by full abstract syntax forests in the parse phase.

All `Expression`s extend `trait TypeAnnotation`, which is used by the typechecker to keep track of
the type of various subexpressions as it does its job. Types are represented as case classes
extending `CsppType`. Case classes extending `Expression` are:

* `case class Chain(body: Seq[Expr], ty: Option[CsppType] = None) extends Expr`

Represents the [chain](#data-and-control-flow) whose subcomponents are contained in `body`.

* `case class Parallel(body: Seq[Expr], ty: Option[CsppType] = None) extends Expr`

Represents the [parallel block](#data-and-control-flow) whose subcomponents are contained in `body`.

* `case class Application(name: Ident, args: Seq[Expr], ty: Option[CsppType] = None) extends Expr`

Represents the application of the function `name` applied to `args`.

* `case class BinOp(left: Expr, op: Bop, right: Expr, ty: Option[CsppType] = None)`

Represents an arithmetic operation with two operands.

* `case class Num(value: Double, ty: Option[CsppType] = None) extends Expr`

Represents a numeric constant.

The abstract syntax types described above make up the nouns of the middle end; the main verb is
implemented by the typechecker. The typechecker's job is to annotate each expression in the program
with the proper `CsppType`, or emit an error if it is unable to do so.

The typechecker evaluates each statement in order. Note that this means any component, constant, or
function must be defined before it is used. I plan to change this in the future by reordering the
statements whenever a previously undefined identifier is encountered, to bring the definition of
this identifier forward, if possible.

For each statement, the typechecker annotates each subexpression. For an instrument definition,
these are the expressions representing the channels, which must have type number, and the body,
which must have type source. For an assignment, the only subexpression is the body, which can have
any type. When an assignment is processed, an entry is added to the environment mapping the new
identifier to the type of the body. If each subexpression can be annotated successfully, and has the
proper type after annotation, the statement has been processed successfully.

Expressions are annotated by recursively annotating any subexpressions and then ensuring they have
the correct type. See [[here|Types]] for a discussion of the types required by each expression.

### Back End: Translator

The main challenge in generating CSound code is in generating unique variables where necessary and
keeping track of which variables correspond to which data. For example, consider the following
CSound++ code:
```
{
    source
    effect
}
```
A possible translation of this code is:
```csound
a0 cspp_source
a1 cspp_effect a0
```
A few things may jump out of the output code. One is the odd way CSound opcodes are called, with the
outputs on the left and the inputs on the right. Another is the transformation of the names from
`source` to `cspp_source`, and from `effect` to `cspp_effect`. This is done to prevent user-defined
names from clashing with names built in to CSound, and to control which CSound primitives are
exposed to the user.

The point of this example, though, is to point out how signals are propagated in CSound: by
assigning the output of one component to a variable, and then using that same variable as the input
to the next component. One can imagine how it becomes difficult to keep track of this, especially as
the CSound++ code gets complicated and mixes parallel and serial blocks.

This challenge is handled by preprocessing the incoming abstract syntax to produce the directed
acyclic graph described [above](#run-time-inputs-outputs-and-computational-model). Basically, the
DAG is constructed by allocated a CSound variable unique to its scope for each edge, and annotating
each component with the variable assigned to its input edge and output edge. The translator can then
use this information to generate CSound code without worrying about the structure of the CSound++
components it is translating.

# Evaluation

## How DSL-y is It?

CSound++ is very close to the extreme DSL side of the DSL-GPL spectrum. The control structures and
primitive components are useless for doing anything other than building more components. The only
numeric functions which it is capable of computing are continuous pure functions, due to its
complete lack of conditionals, loops, and recursion.

## What Works?

The process of creating an audio signal path maps extremely well onto the language. Chains even look
like their counterparts in a DAW, except the DAW's icons are replaced by text. I am particularly
pleased with how elegantly `parallel` blocks turned out, given the difficulties encountered in
designing them (see below).

## What Could Be Better?

* It should be possible to overload components based on the number of input signals they accept.
For example, there is currently a 1-input `compress` and a 2-input `sidechain_compress`, which takes
the same parameters. It should be possible to call the 2-input version `compress` as well.
* It should be possible to create variadic components. For example, `average` should be able to
average an arbitrary number of input signals. This is possible in CSound but will need to be
integrated into the CSound++ type system.
* It should be possible to overload any definition based on the number of parameters. (Overloading
based on parameter _types_, by contrast, is impossible, because all parameters must be numbers.)
* It should be possible to create default values for function arguments. This will be easy to add
once overloading is implemented.
* The import system should be made more powerful. Right now imports are similar to `#include`s in C,
but it would be nice if they worked more like imports in Python or Scala.
* The packaging of the language should be improved. See the README to get an understanding of how
tedious the install process is.
* Many more built-in components need to be implemented, including `channel`. Hopefully a lot of
these can be implemented in CSound++.

## Evaluation Strategies

As planned, I relied heavily on unit testing to validate the implementation.

The biggest help in evaluating the design came from critique groups. Anthony provided a lot of good
direction and brainstorming help throughout the process. See the [[notebook|Notebook]] for more on
that.

I also tested my language in more detail on Daniel Zhang and got some useful feedback.

In my opinion, the most important result of the feedback I reserved during the process was the
`parallel` feature. I had originally planned a less general feature called a multiplexer (described
[[here|Design-and-Implementation]]). I struggled with this feature for much of the duration of the
project, because I could not find a way to make it convenient, flexible, and consistent with the
other features in the language. All of the feedback I received was very helpful in convincing me
that none of my proposed solutions were adequate. Had I not received that criticism, I might have
gone ahead and implemented a subpar solution.

Instead, thanks to the feedback, I kept searching. Eventually, I found that I was able to adopt
Anthony's solution to a different but related problem to fit my purposes. I'm very happy with the
result, because I feel it captures all of the benefits of my various proposals without their
drawbacks. The solution has the flexibility to handle all use cases without introducing a lot of
overhead into the language, and it composes very easily with the existing features like chains.

The major evaluation strategy which I did not use was testing the language on potential users. The
reason for this is that it is difficult to find people, especially in the Mudd community, who have
music production experience but no programming experience. I have some production experience myself,
so while I'm far from an expert I was not navigating completely blind; I had some sense of which
features would be necessary and, more generally, how to mimic familiar concepts in the design of my
language. However, I also have programming experience. To truly evaluate the language I would need
to test it on some potential users who have not used a programming language before.

## Difficulties

The most difficult feature to design was, by far, parallel blocks. Solving this required a
significant departure from my original thinking, which was to have three types of components:
sources with no inputs and no outputs, effects with one input and one output, and multiplexers with
many inputs and one output.

This turned out to be awkward to design for several reasons. For one, it combines the notion of
parallelism with a mechanism for collapsing parallel signals to a single signal. The other features
of the language then have no notion of parallelism, and inconsistencies result. The only way I could
imagine to make multiplexers consistent with chains was this:
```
{
    first input
}
{
    second input
}
multiplexer
```
which clearly involves a significant overhead &mdash; 7 lines for about the simplest multiplexer one
could imagine. Other syntaxes I considered looked more like
```
multiplexer(first input, second input)
```
This has two problems:

1. It is not consistent with the rest of the language, where signal paths move vertically from top
to bottom and only numbers are passed as parameters.
1. It does not generalize well to more complicated inputs.

The problem with both of these ideas is that they are too narrow. By abandoning the notion of
sources, effects, and multiplexers and introducing an infinite family of types, each with an
arbitrary number of inputs and outputs, I was able to design a more flexible solution. This infinite
family of types, it turns out, can be generated by two features: chains and parallel blocks. Each of
these features is a component, and their textual representations look similar enough to be
consistent but different enough to not be confusing. They compose very well together via nesting.
They work well for simple examples without adding much overhead but generalize easily to more
complicated components. In short, they offer the best of all worlds.
