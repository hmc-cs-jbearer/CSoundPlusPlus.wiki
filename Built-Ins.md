# Sources

`fm( amplitude, frequency, index )`

Generate an audio signal using frequency modulation.

`amplitude`: the amplitude of the signal, on a 0 to 1 scale.

`frequency`: the fundamental frequency of the signal in Hz.

`index`: the index of modulation. A higher index will result in a more complex
timbre (more energy in the upper harmonics). A typical or slightly high index
would be around 10.

***

`channel( num )`

Output will be the output of a given MIDI channel.

`num`: The MIDI channel from which to echo output. Must be in [1, 16].

# Effects

`compress( threshold, ratio )`<a name="compress-effect"></a>

Compress the dynamic range of a signal. If the amplitude of the original signal
is lower than threshold, the signal passes through unchanged. For each 1dB
increase above the threshold of the input signal, the output signal increase by
(1 / ratio)dB.

`threshold`: The amplitude in dB at which to begin compression.

`ratio`: The denominator of the compression ratio.

Note: `compress` can also be used as a [multiplexer](#compress-mux) to achieve
sidechain compression.

# Multiplexers

`average`

Given any number of input signals, produce the signal which is the pointwise
average if the inputs. This means that at any instant in time, the amplitude of
the output is the average of the amplitudes of the inputs.

***

`compress( threshold, ratio )` (2-way)<a name="compress-mux"></a>

Perform sidechain compression given two input signals. The first signal is the
signal to be compressed. The second signal is used to trigger compression.
Thus, the output will be the first input signal, compressed whenever the
amplitude of the second input signal exceeds the threshold.

The parameters have the same meaning as for the effect
[`compress`](#compress-effect).
