# Adding a synth to the TurboPhuckRig

How to write a new instrument for the TurboPhuckRig: a ChucK class plus a small Pharo class, running as its own shred and played from Coypu like every other Turbo voice.

The example builds **TurboSquare**, a square-wave synth with a low-pass filter. All Turbo classes live in package **PhuckFFI**, tag **TurboPhuck**. `TurboFm2Op` is the shortest real synth to copy from.

---

## 1. How a voice works

A synth is made of two things:

- a **ChucK class** (a `Chugraph`) with a `tick` method that receives all its parameters as floats;
- a **Pharo subclass of `TurboVoice`** that holds that ChucK class and lists its parameters.

From the Pharo class the rig builds two ChucK programs:

1. **The library.** `TurboLibrary` gathers the class-side `chuckClass` of every `TurboModule` subclass, makes each class `public`, and compiles them once into the VM.
2. **The voice shred** (`TurboVoice>>code`), for example:

```chuck
60.0 => global float squareNote;
0.0 => global float squareGate;
0.4 => global float squareGain;
0.5 => global float squareCutoff;
global Gain master;
Square v => master;
TurboOsc event("square");

while (1::ms => now)
{
    v.tick(squareNote, squareGate, squareGain, squareCutoff);
    event.tick(squareGate, squareNote);
}
```

Every millisecond the shred passes the current global values to `tick`. Coypu, the knobs and your Pharo code only change those globals; the voice reads them on the next tick. Every gate change also sends `/squareEvent` over OSC to localhost:57120.

---

## 2. The class

Use the fluid syntax:

```smalltalk
TurboVoice << #TurboSquare
	tag: 'TurboPhuck';
	package: 'PhuckFFI'
```

---

## 3. The ChucK class (class side, `chuckClass`)

```smalltalk
TurboSquare class >> chuckClass
	"my ChucK class; TurboLibrary compiles it once as a public class"

	^ 'class Square extends Chugraph
{
    SqrOsc osc => LPF lpf => ADSR env => Gain out => outlet;
    0 => float lastGate;

    fun void tick(float note, float gate, float gain, float cutoff)
    {
        Std.mtof(note) => osc.freq;
        cutoff * 8000 + 100 => lpf.freq;
        gain => out.gain;
        if (gate == lastGate) return;
        if (gate > 0)
        {
            env.set(5::ms, 100::ms, 0.6, 200::ms);
            env.keyOn();
        }
        else env.keyOff();
        gate => lastGate;
    }
}'
```

Rules for the ChucK side:

- Write `class Name`, not `public class Name`. The library adds `public` itself.
- The class extends `Chugraph` and ends in `outlet`; the voice shred connects it to `master`.
- `tick` takes **only floats**, in the **same order** as `globals` (section 4).
- Set continuous values (frequency, filter, gain) on every tick. React only to **edges**, such as a gate change, by comparing with the last value (`lastGate`). `tick` runs 1000 times a second, so don't call `keyOn` on every tick.
- One `chuckClass` may hold several ChucK classes, for example a helper class followed by the voice class (see `TurboAcid`, `TurboKick99`).
- The ChucK class name must be **new**. The existing ones are `ZdFiles`, `ZdSampler`, `ZdLoopPlayer`, `ZdHighPass`, `AcidCubic`, `Acid`, `Hoover`, `Reese`, `Kick99Clip`, `Kick99`, `PsgPlus`, `Fm2Op`, `Chordy`, `ZdStk`, `TurboOsc`.

---

## 4. The Pharo side (instance side)

The three required methods:

```smalltalk
TurboSquare >> chuckType
	"the ChucK class to play"
	^ 'Square'

TurboSquare >> defaultName
	"the prefix of my globals (squareNote, squareGate ...) and my name in the rig"
	^ 'square'

TurboSquare >> globals
	"suffix -> default, in the order tick takes them"
	^ { 'Note' -> 60. 'Gate' -> 0. 'Gain' -> 0.4. 'Cutoff' -> 0.5 }
```

- Always keep `Note`, `Gate` and `Gain` first. The sequencer, the gate buttons and the OSC event rely on them.
- The defaults are the values the shred starts with, and the values the editor knobs start at.

Then add one setter per extra parameter:

```smalltalk
TurboSquare >> cutoff: aNumber
	"default 0.5"
	self set: 'Cutoff' to: aNumber
```

`note:`, `gain:`, `gate:`, `trig` and `trig:` are inherited from `TurboVoice`.

### Optional hooks

Override these only when the default doesn't fit:

| Method | Default | Override when |
|---|---|---|
| `tickArguments` | one `<name><Suffix>` per global | `tick` needs an expression, e.g. `TurboKick99` plays `kick99Note - 12` |
| `eventNote` | `<name>Note` | the OSC event should report another note (`TurboKick99`) |
| `declaration` | `<chuckType> v` | the player needs constructor arguments or another declaration |
| `setupCode` | empty | ChucK lines must run before `v` is declared |
| `sharedGlobals` | none | the voice reads globals owned by another shred, e.g. `performanceBPM`; they are declared without a value so they are not reset |

To see the result: `TurboSquare new code`.

---

## 5. Put it in the rig

The library finds the new ChucK class by itself, but the rig's list of synths has to be updated by hand. In `TurboPhuckRig>>buildVoices` add the class to the synth list:

```smalltalk
all addAll: ({
		 TurboHoover.
		 TurboAcid.
		 TurboReese.
		 TurboKick99.
		 TurboPsgPlus.
		 TurboFm2Op.
		 TurboChordy.
		 TurboSquare } collect: [ :each | each new ]).
```

The rig raises an error if two voices have the same name. Pick a `defaultName` that is not already a voice name or a `TurboSamples` folder name.

---

## 6. Load it into the running VM

A public ChucK class **cannot be redefined** in a running VM, so a new or changed `chuckClass` needs a fresh VM:

```smalltalk
TurboPhuckRig stop.
PhuckVM reset.
TurboPhuckRig reset.
TurboPhuckRig start.
```

