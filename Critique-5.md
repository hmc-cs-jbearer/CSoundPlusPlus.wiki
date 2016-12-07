Critique by: Anthony Romm

Hey Jeb!
I am super glad my parallel syntax helped you. I think it
looks really nice and fluent in your language! I ironically
don't believe I will get a chance to use the parallel block
idea in my language but I am glad it got some good use :).

I also really like how you used the CSound API for C to write
some of your own features in CSound! The average function is
quite necessary for a parallel block. I am wondering if you
are thinking about adding any other features like `sum` or
even `subtract` (which I believe we said was either not possible
or very bizarre to do in the first place) since those could,
perhaps, be useful. 

I would like to say that I think your idea for input specification
is quite good. The arrow notation is fluent since it makes it look
like an input to the compression. I also think it would be cool if
a user could use either of the two ways you propose to describe
the inputs (if a user only provides one input description see if
you can figure out the rest and error asking for more info if not).
If you have to pick one (not much time left), the first one:
```
1-> comp1
3-> comp2
```
is more consistent and works in all cases so it should be prioritized.

Additionally, I wanted to pass a couple more syntax ideas by you
to broaden your options. 

First, continuing your arrow notation, maybe the user should be able
to write it the opposite:
```
comp1 <- 1
comp2 <- 3
```
which is more similar to Unix
```
echo < hi.txt
```

or perhaps just stating the number of inputs as such:
```
comp1 1 inputs
comp2 3 inputs
```

Personally, I think the arrow notation is better. I also think that
the order (-> before or after the command) is essentially the same
but I thought I would suggest them anyways. If you could add more than
one that might be cool but could also just add confusion and useless
syntactic sugar to the syntax. 