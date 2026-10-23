# Phuck: build ChucK patches in Pharo

Phuck lets you describe a ChucK patch with Pharo objects. `asPhuck` turns it into ChucK code, and the `PhuckVM` runs it.

A few words first:
- **UGen**: a unit generator (oscillator, gain, delay...). In Phuck they are classes with a `Ck` prefix: `CkSinOsc`, `CkSqrOsc`, `CkGain`, `CkDelay`.
- **Shred**: a running ChucK program.
- **Global**: a ChucK variable you can change from Pharo while the shred plays.

## Quick start

```smalltalk
ck := PhuckVM uniqueInstance.
shred := ck run: (CkSinOsc new => CkDac new) asPhuck.
shred remove.   "stop"
```

`asPhuck` answers this ChucK code:

```chuck
SinOsc sin1 => dac;
while (1) {
  1::ms => now;
}
```

## 1. Connect UGens with `=>`

`=>` works like in ChucK. `CkDac new` is the sound output.

```smalltalk
CkSqrOsc new => CkSqrOsc new => CkDac new
```

```chuck
SqrOsc sqr1 => SqrOsc sqr2 => dac;
```

Names are generated (`sqr1`, `sqr2`) and start again at 1 in every program. A UGen used twice is declared once, so feedback works:

```smalltalk
delay := CkDelay new.
delay => CkGain new => delay
```

```chuck
Delay delay1 => Gain gain1 => delay1;
```

## 2. Set parameters

Keyword messages set a parameter once, before the loop:

```smalltalk
(CkSqrOsc new freq: 330; gain: 0.2) => CkDac new
```

```chuck
SqrOsc sqr1 => dac;
330 => sqr1.freq;
0.2 => sqr1.gain;
```

- Integers stay integers, for int parameters like `sync`.
- Fractions become floats: `1/2` is written `0.5`.
- A value Phuck can't write (a Point, nil...) raises an error in `asPhuck`.

## 3. Play live with sliders

A `CkSlider` turns a parameter into a global that the loop reads every millisecond:

```smalltalk
osc := CkSqrOsc new gain: CkSlider new.
ck run: (osc => CkDac new) asPhuck.
ck setValue: 0.5 parameter: 'sqr1Gain'.
```

```chuck
global float sqr1Gain;
SqrOsc sqr1 => dac;
while (1) {
  sqr1Gain => sqr1.gain;
  1::ms => now;
}
```

- The global's name is the UGen's name plus the parameter: `sqr1Gain`.
- It starts at 0, so you hear nothing until you set it.
- Globals are shared by every shred on the VM.

## 4. Modulate with an LFO

**At audio rate.** Connect the LFO into an oscillator and set `sync: 2`: the LFO is added to the frequency, and its gain is the depth in Hz.

```smalltalk
lfo := CkSinOsc new freq: 0.5; gain: 200.
osc := CkSinOsc new freq: 440; sync: 2.
ck run: (lfo => osc => CkDac new) asPhuck.
```

The pitch sweeps between 240 and 640 Hz every 2 seconds.

**By reading a UGen.** `last` reads a UGen's current value. With `+ - * /` it becomes an expression that is computed again on every loop, so it works for any parameter, not only oscillators.

```smalltalk
lfo := CkSinOsc new freq: 0.5.
osc := CkSinOsc new freq: 440 + (lfo last * 200).
ck run: (osc => CkDac new) asPhuck.
```

```chuck
SinOsc sin1 => dac;
SinOsc sin2 => blackhole;
0.5 => sin2.freq;
while (1) {
  440 + (sin2.last() * 200) => sin1.freq;
  1::ms => now;
}
```

- A UGen that is only read, never heard, is connected to `blackhole`.
- Pharo reads operators left to right, so use parentheses: `440 + (lfo last * 200)`.

## 5. Shreds

Each `run:` starts a new shred, and all shreds play together.

```smalltalk
s1 := ck run: code.
s1 replace: newCode.   "swap the code, keep the same shred"
s1 remove.             "stop it"
s1 respork.            "start it again"
ck removeLastShred.    "stop the newest shred"
```

Running the same code twice plays two copies at once.

## How the code is generated

1. `=>` collects the UGens in a `CkChain`.
2. `asPhuck` gives the chain to a `CkGraphWriter`, which fills four parts: globals, connections, constants, loop.
3. Each parameter value decides where it goes: numbers to the constants, sliders to a global and the loop, expressions to the loop.
4. The parts are joined, ending with the loop.

## Coming next

- Several chains in one program, joined with `,` (one LFO for two oscillators).
- `every:` to change how often the loop runs.
- Slider start values, strings, random values.
- For Coypu: globals named after the sequencer key, Note and Gate.