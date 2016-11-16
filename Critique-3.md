Critique by: Anthony Romm

First off, I think your decision to first focus on the
`fm` feature before adding compress was a great idea!

The idea to create primitives similar to those found in
CSound is exciting a great idea. Not only does it make your
compiler easier to evaluate for correctness but also allows
all potential users to use CSound++ instead of CSound which I
think is so cool and powerful. 

The downside to this method will be the sacrifices made in time.
You will have to not only create the primitives but also
use the primitives to create higher-order sound features when before
you were just going to the the latter. Plus don't forget the idea
of a module/import system.. There is a bonus that you won't
have to spend as much time checking for code correctness though.

I think in order to accomplish this goal you should tackle it in
the following manner:

- First you should continue with your MVP of just the fm feature and maybe compress too
- Then you should add some primitives to your language, they shouldn't
  be too difficult to translate to CSound because they sound similar to the
  original language
- Maybe this is when you can look into a module/import system. A simple solution
  could be that the user defines the path to a file they want to import and your
  code just copy and pastes it into the CSound++ file before parsing/lexing.
- If the import system seems to be difficult to create, maybe you should just
  add some high level features like you originally planned and see what you can do.
  This means you don't need to create a standard library necessarily and thus
  there is no need for an import system.

I think the above schedule will help get the more important features done
quickly while leaving time for stretch goals to still be implemented. 
The problem will be that to do the above and your previously planned features
will be difficult but that's why stretch goals exist !!?!


It's looking great Jeb. Can't wait to see what you do this week. 