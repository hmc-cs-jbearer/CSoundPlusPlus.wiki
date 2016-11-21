# Built-in Components

| Sources                       | Effects                        | Multiplexers                    |
|:-----------------------------:|:------------------------------:|:-------------------------------:|
| [channel](#channel-source)    | [adsr](#adsr-effect)           | [average](#average-mux)         |
| [fm](#fm-source)              | [compress](#compress-effect)   | [compress](#compress-mux)       |
| [foscil](#foscil-source)      |                                |                                 |
| [sine](#sine-source)          |                                |                                 |

## Sources

<a name="channel-source"></a>`channel( num )`

Output will be the output of a given MIDI channel.

`num`: the MIDI channel from which to echo output. Must be in [1, 16].

***

<a name="fm-source"></a>`fm( amplitude, frequency, ratio, index )`

Generate an audio signal using frequency modulation.

`amplitude`: the amplitude of the signal, on a 0 to 1 scale.

`frequency`: the fundamental frequency of the signal in Hz.

`ratio`: the ratio of the frequency of the carrier oscillator to that of the modulating oscillator.
As long as `ratio` is an integer, the perceived pitch of the source is guaranteed to be `frequency`.

`index`: the index of modulation. A higher index will result in a more complex timbre (more energy
in the upper harmonics). A typical or slightly high index would be around 10.

***

<a name="foscil-source"></a>`foscil( amplitude, fcar, fmod, index )`

A low-level frequency modulation source, which exposes direct access to the two oscillators.

`amplitude`: the amplitude of the signal, on a 0 to 1 scale.

`fcar`: the frequency of the carrier oscillator in Hz.

`fmod`: the frequency of the modulating oscillator in Hz.

`index`: the index of modulation.

***

<a name="sine-source"></a>`sine( amplitude, frequency )`

A simple sine wave oscillator.

`amplitude`: the amplitude of the signal, on a 0 to 1 scale.

`frequency`: the frequency of the signal in Hz.

## Effects

<a name="adsr-effect"></a>`adsr( attack, decay, sustain, release )`

An ADSR envelope. The amplitude of the input will be cut by a time varying amount determined by the
familiar ADSR function.

`attack`: the time in seconds during which the output amplitude rises from 0 to its maximum.

`decay`: the time in seconds during which the output amplitude falls from its maximum to its sustain
level.

`sustain`: the ratio of the steady-state amplitude to the maximum amplitude. Must be in [0, 1].

`release`: the time in seconds during which the output amplitude falls from its sustain level to 0.

***

<a name="compress-effect"></a>`compress( loknee, hiknee, ratio, attack, release )`

Compress the dynamic range of a signal. If the amplitude of the original signal is lower than
`loknee`, the signal passes through unchanged. For each 1dB increase above `hiknee` of the input
signal, the output signal increases by (1 / `ratio`)dB. Between `loknee` and `hiknee`, the effect of
the compressor is an interpolation between no compression and full compression.

`loknee`: the amplitude (0 to 1) at which to begin compression.

`hiknee`: the amplitude (0 to 1) at which the compressor first has its full
effect.

`ratio`: the denominator of the compression ratio.

`attack`: the time in seconds for which the input must exceed `loknee` in order for the compression
to take effect.

`release`: the time in seconds for which the input must fall below `loknee` in order for the
compression to stop.

Note: `compress` can also be used as a [multiplexer](#compress-mux) to achieve sidechain
compression.

## Multiplexers

<a name="average-mux"></a>`average`

Given any number of input signals, produce the signal which is the pointwise average if the inputs.
This means that at any instant in time, the amplitude of the output is the average of the amplitudes
of the inputs.

***

<a name="compress-mux"></a>`compress( loknee, hiknee, ratio, attack, release )` (2-way)

Perform sidechain compression given two input signals. The first signal is the signal to be
compressed. The second signal is used to trigger compression. Thus, the output will be the first
input signal, compressed whenever the amplitude of the second input signal exceeds the threshold.

The parameters have the same meaning as for the effect [`compress`](#compress-effect).
