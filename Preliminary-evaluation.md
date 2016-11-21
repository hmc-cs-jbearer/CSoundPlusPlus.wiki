_Describe what you've done to evaluate your design. Have you tried it out on potential users? If so,
what did you ask the users to do?_

In class last Monday, I worked with Daniel and Sophia, and I spend a bit of time showing them my
language. I described the syntax and a couple of the basic features that I've been working on. We
didn't have a lot of time to go into great depth, but I was able to at least get their first
impressions of the language.

Later, I did a much more in depth evaluation using Daniel as a test user. I spent a bit of time
going over the syntax with him again, as it had been a while since we discussed it in class. I also
described in greater detail the built-in components, what they do, how they work, and what all of
their parameters mean. I then described a simple program that could be written in the language, and
asked Daniel to write it. Aside from having to look up the parameters and names of some of the
built-in components, he was able to do so with little difficulty. The program is replicated
[here](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/blob/master/resources/examples/demo.csp).

After he had written a simple program, I showed him how to compile and run the program, using a MIDI
file which I had already composed and had previously been using for testing. Once he understood the
build process, I asked him to play around with some of the parameters, to get a sense of what the
feedback loop is like when programming in CSound++.

Finally, I asked him to test out my proposed syntax for a more advanced feature, multiplexers, which
I have not yet implemented. I showed him how the syntax works and gave a simple example. I then
described a slightly more complicated problem that can be solved by using a multiplexer, and asked
him to write a program to do this. The results of this demo are replicated
[here](https://github.com/hmc-cs-jbearer/CSoundPlusPlus/blob/master/resources/examples/multiplexers.csp).
The effect which uses `average` was the example that I used to illustrate the concept. The sidechain
compression example is what Daniel produced.

_What works well? What are you particularly pleased with?_

Overall, the evaluations of the syntax were positive. Daniel said it was intuitive and unsurprising,
and I was pleased with how fast he was able to pick up the feel of programming in CSound++. This
seems to validate my belief that the component-chaining paradigm introduced in this language matches
up well with the way most people think about the domain.

I'm also proud of the programming environment I have been able to create. It's far from a powerful
IDE, but it manages to hide a lot of the complexity of the process, and lets users (who have a
sensible operating system that understands a shebang) run the programs they create as easily as if
they were native executables. No long command line invocations of an interpreter are needed. In
fact, it would be possible to write and run programs in CSound++ without ever knowing that they are
compiling to CSound!

_What could be improved? For example, how could the user's experience be better? How might your
implementation be simpler or more cohesive?_

There was one criticism of the syntax that did arise, which involves the `instr` keyword. While it
was a minor complete, the feeling is that instrument definitions seem inconsistent with source and
effect definitions. Daniel mentioned that he felt he wanted the ability to name his instruments. I
could address perhaps by combining the concept of instruments and sources, so that you can define a
named instrument and use it as a source later. This may be a more elegant solution to the problem
which is solved by the [[channel source|Built-Ins#channel-source]].

In addition, I still believe that the multiplexer syntax can be improved. I'm just not sure to
improve it. That being said, I was pleased with how well Daniel was able to solve the sidechain
compression problem, and so it might not be all that bad, just a little ugly.

_Re-visit your evaluation plan from the beginning of the project. Which tools have you used to
evaluate the quality of your design? What have you learned from these evaluations? Have you made any
significant changes as a result of these tools, the critiques, or user tests?_

From my original evaluation plan,
> The design of the language can be evaluated in two ways. First, by writing example programs in the
> language and comparing the difficulty of writing these programs to that of equivalent programs in
> CSound. Second, by finding beta users and obtaining their feedback about the usability of the
> language.

I have written several example programs which use all of the features of the language in various
ways. More than anything, these programs confirm in my opinion that CSound++ is much, much easier to
use than CSound, especially with regards to component chaining. This difference becomes even more
apparent if you compile a CSound++ program with the human-readable option (`-h`) and compare the
generated CSound code to the CSound++ code.

As I described above, I have received feedback from several of my classmates about the language, and
this feedback has been useful in validating many of my decisions and preventing me from getting off
track. This weekend I engaged in a more extensive demo and evaluation, as I discussed at length
above.

The only thing lacking from my original plan is testing on potential serious users. My target user
is someone with domain knowledge but not programming knowledge, and finding someone who fits that
description to evaluate my design is difficult.

_Where did you run into trouble and why? For example, did you come up with some syntax that you
found difficult to implement, given your host language choice? Did you want to support multiple
features, but you had trouble getting them to play well together?_

The biggest trouble I've had implementation-wise is not too interesting. The tokens produced by the
lexer were singleton objects, but they were annotated with a mutable location tag. This meant that,
for example, every `LPAREN` token in a program was tagged with the same location. This made error
reporting weird and, worse, completely messed up the parser when I went to a left recursive grammar
with packrat parsers. However, once I got that sorted out, the implementation has been more or less
smooth sailing.

Design wise, my biggest struggle is the still-undergoing what-do-I-do-about-multiplexers conundrum
that I described above. I just cannot think of an elegant way to express this concept that is
consistent with the serial chaining mechanism, but I don't want to compromise the serial chaining
syntax, because I believe it is very elegant. In fact, it may be the biggest advantage of the
language.

_What's left to accomplish before the end of the project?_

I think there is a bug in translation regarding amplitudes. I want all amplitudes in CSound++ to be
expressed on a 0 to 1 scale. CSound doesn't seem to be consistent on this. Some amplitudes are 0 to
1, some -infinity to 1, and some -2^16 to 2^16. I will need to carefully check each translation of
an amplitude

Design wise, I need to figure out multiplexers. That is the only core language feature left to
implement.

The language also needs a few more built-in components (either primitives or library functions) in
order to be useful. However, this is less important for achieving a prototype.
