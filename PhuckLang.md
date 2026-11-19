# PhuckLang in 5 steps

PhuckLang builds ChucK programs from Pharo objects: connect UGens with `=>`,
set parameters with ordinary messages, and `asPhuck` gives you the ChucK
source. The full reference is in [PhuckLang.md](PhuckLang.md).

Every example below runs with:

```smalltalk
vm := PhuckVM uniqueInstance.
shred := vm run: program asPhuck.   "and later: shred remove."
```

> ⚠ Pharo precedence: wrap chains in parentheses before sending a unary
> message: `(a => b) asPhuck`, not `a => b asPhuck`.

---

## 1. A sine wave

```smalltalk
program := (CkSinOsc new freq: 440; gain: 0.2) => CkDac new.
```

Numbers are constants: they are set once, when the program starts.

---

## 2. Live control from Pharo: sliders

```smalltalk
program := ((CkSqrOsc new label: 'osc') freq: (CkSlider label: 'pitch'); gain: 0.1)
	=> ((CkLPF new label: 'filter') freq: 800; q: 3)
	=> CkDac new.

vm setValue: 220 parameter: 'pitch'.
vm setValue: 330 parameter: 'pitch'.
```

`label:` gives a UGen its ChucK name. A `CkSlider` becomes a ChucK
`global float` that you set from Pharo while the program plays. Sliders start
at 0, so set them after `run:`.

---

## 3. One UGen driving another: expressions

```smalltalk
lfo := (CkSinOsc new label: 'lfo') freq: 0.25.
program := ((CkSinOsc new label: 'carrier')
		freq: 330 + (lfo last * 20);
		gain: 0.2)
	=> CkDac new
	every: 10 milliSeconds.
```

`lfo last` is the LFO's last sample. Arithmetic on it builds a ChucK
expression that the main loop recalculates every 10 ms (`every:`). The LFO
is not connected to the dac, so PhuckLang runs it on `blackhole`.

---

## 4. Patterns in ChucK time: sequences

FM synthesis, with the modulator's frequency changing every second and the
carrier's gain making a rhythm:

```smalltalk
m := (CkSinOsc new label: 'm')
	freq: (#(10 5 20 2.5) ckEvery: 1 second);
	gain: 200;                       "FM depth"
	yourself.
c := (CkSinOsc new label: 'c')
	freq: 220;
	sync: 2;                         "2 = frequency modulation"
	gain: (#(0.1 0 0.1 0.05) ckEvery: 250 milliSeconds);
	yourself.
program := m => c => CkDac new.
```

`ckEvery:` works with any setter. Each sequence becomes a ChucK shred
that steps through an array, so its timing is sample-accurate and
needs no Pharo process. Sequences in one program start together and stay in
phase. For tempo: `(60 / 4 / bpm) seconds` is one 16th note.

---

## 5. Everything together: a Chugen, any ChucK UGen, a melody shred

```smalltalk
lead := (CkTriOsc new label: 'lead') gain: 0.2; yourself.
program := (lead
		=> (CkChugen tick: [ :in | in * in * in ])          "per-sample distortion"
		=> ((CkChugraphRef ugenClass: 'NRev') param: #mix put: 0.1; yourself)
		=> CkDac new)
	, (CkShred loop: [ :t |
		#(262 311 392 466) do: [ :f |
			lead freq: f.
			t wait: 150 milliSeconds ] ]).
```

- `CkChugen tick:` turns a Pharo block into a ChucK `Chugen` class.
- `CkChugraphRef` uses any ChucK UGen PhuckLang has no class for (`NRev`,
  `JCRev`, chugins, …), set with `param:put:`.
- `CkShred loop:` runs its block **once in Pharo** and records the steps.
  The `do:` is unrolled into a fixed loop that ChucK repeats forever.
- `,` combines chains and shreds into one program.

Swap the code while it plays, keeping the same shred: `shred replace: program asPhuck`.