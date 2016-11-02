Critique by: Anthony Romm

It was great being introduced to your project. We both seem to be creating some interesting compilers and I am excited to see how they end up. One aspect of our conversation that I wanted to bring up was testing, specifically, how to evaluate that the code you compile to is actually correct. We slightly discussed that it would be difficult to really test if a compression on some signal is supposed to sound the way your program says it does. 

One definite aspect of the solution is unit testing. With tests, you can check to make sure your syntax leads to the correct compiled csound code. But what if the csound code you compile too isn't correct? In my opinion it didn't seem like csound was the easiest language to understand or program in so I would definitely expect some logic errors at first. 

Some possible methods to help with csound logic errors could be:

- listen to the sound that was made and see if it makes sense for a compression (or any method) to sound that way.
- if you know someone that knows anything about sound design, they might be able to help you with that too!
- There might be some audio samples of basic compressions or equalizer sounds so you might be able to test those samples against the output of a csound program.
- If there are any programs with a GUI that can create compressions or basic sounds then maybe you can test your csound sounds against that.


I am not positive if any of these are feasible but they could be interesting to look into for testing your semantics - obviously an important yet challenging part to test in this case. 