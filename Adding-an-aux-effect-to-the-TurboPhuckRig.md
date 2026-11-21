How to add a new effect on an **aux bus** of the TurboPhuckRig: one ChucK shred that every voice can send into, playing its output back into the master. `TurboDelay` is the first one and the one to copy from.

The example builds **TurboReverb**, a reverb with a low cut, a high cut and a return level. All Turbo classes live in package **PhuckFFI**, tag **TurboPhuck**; the UI side lives in **CoypuIDE**.

---

## 1. How an aux works

```
voice v ──► master                                  (dry, as always)
   └──► Gain toReverb ──► global Gain reverbBus ──► your effect ──► master
            (gain = <voice>ReverbSend)
```

An aux is made of one thing: a **Pharo subclass of `TurboAux`**. From it the rig builds:

1. **The aux shred** (`TurboAux>>code`), run once:

```chuck
200.0 => global float reverbLowCut;
6000.0 => global float reverbHighCut;
0.5 => global float reverbReturn;
global Gain master;
global Gain reverbBus;
reverbBus => Gain in;
in => HPF low => LPF high => NRev rev => Gain ret => master;     // your graphCode
1.0 => rev.mix;

while (1::ms => now)
{
    Math.max(20.0, Math.min(1000.0, reverbLowCut)) => low.freq;    // your tickCode
    ...
}
```

2. **One send per voice.** Every voice shred built by `TurboVoice>>code` gets, for every aux, without any change to the voice classes:

```chuck
0 => global float hooverReverbSend;
global Gain reverbBus;
v => Gain toReverb => reverbBus;
...
    hooverReverbSend => toReverb.gain;      // in the 1 ms loop
```

Things to know:

- The return goes into `master`, **not** into `dac`: the master pitch shift, high-pass and the `Dyno` limiter apply to the effect too.
- A send starts at **0**: adding an aux changes nothing to the sound until a send is turned up.
- Sends are **post-fader**: the voice's own `Gain` is applied before the send.
- `TurboAux all` is **every concrete subclass** of `TurboAux`, one `default` instance each. Defining the class is enough: no list to edit (unlike voices in `TurboPhuckRig>>buildVoices`).

---

## 2. The class

Use the fluid syntax:

```smalltalk
TurboAux << #TurboReverb
	tag: 'TurboPhuck';
	package: 'PhuckFFI'
```

---

## 3. The Pharo side (instance side)

Five methods are required.

```smalltalk
TurboReverb >> defaultName
	"the prefix of my globals (reverbLowCut ...), of my bus (reverbBus) and of the voice sends (hooverReverbSend)"
	^ 'reverb'

TurboReverb >> globals
	"suffix -> default: the values my shred starts with, and where my knobs start"
	^ {
		  ('LowCut' -> 200.0).
		  ('HighCut' -> 6000.0).
		  ('Return' -> 0.5) }

TurboReverb >> ranges
	"suffix -> { min. max. step }: the ranges of my knobs, also clamped in ChucK"
	^ Dictionary new
		  at: 'LowCut' put: #( 20.0 1000.0 1 );
		  at: 'HighCut' put: #( 1000.0 16000.0 10 );
		  at: 'Return' put: #( 0.0 1.0 0.01 );
		  yourself

TurboReverb >> graphCode
	"ChucK from in (my bus) into master"
	^ 'in => HPF low => LPF high => NRev rev => Gain ret => master;
1.0 => rev.mix;'

TurboReverb >> tickCode
	"ChucK lines run every ms: my globals, clamped to my ranges, into the UGens"
	^ (self clamped: 'LowCut') , ' => low.freq;
' , (self clamped: 'HighCut') , ' => high.freq;
' , (self clamped: 'Return') , ' => ret.gain;'
```

### `ranges` is the single source of truth

The same `{ min. max. step }` is used for:

- the **ChucK clamp**: `self clamped: 'LowCut'` writes `Math.max(20.0, Math.min(1000.0, reverbLowCut))`, so a value out of range sent from Pharo or Coypu is held at the edge;
- the **knobs** of `TurboPhuck>>displayMasterUI` and of the master section of `TurboPhuckDisplay`.

So the knobs can never ask for something the effect does not do. Use `self maxOf: 'Suffix'` / `self minOf: 'Suffix'` when the graph itself depends on a range, as `TurboDelay` does for the length of its delay line:

```smalltalk
' , (self maxOf: 'Time') printString , '::second => d.max;'
```

Every global in `globals` needs an entry in `ranges` (the knobs and `clamped:` look it up), and each default should be inside its range.

### Rules for graphCode and tickCode

- `graphCode` starts from **`in`** (the bus, already declared as `<name>Bus => Gain in;`) and ends in **`master`**.
- Wet only: the dry signal already goes to the master, so set any `mix` of the effect to `1.0` (`NRev`, `JCRev`, `PRCRev` ...).
- Local names (`in`, `low`, `rev`, `ret` ...) live in the aux shred only, they cannot clash with other shreds.
- `tickCode` runs 1000 times a second: only set values there; build the graph in `graphCode`.
- **Feedback:** if the effect feeds back into itself (a delay, a comb), clamp the feedback gain below 1 in `ranges` (`TurboDelay` stops at 0.95).
- Built-in UGens are enough most of the time. If you need your own `Chugraph`, give the class a class-side `chuckClass` (same rules as for synths: `class Name`, not `public`, a new class name); `TurboLibrary` picks it up because `TurboAux` is a `TurboModule`. A new or changed `chuckClass` needs the VM restart of section 6.

### Setters

`returnLevel:` is inherited (it sets `<name>Return`, so call your return global `Return`). Add one setter per other parameter:

```smalltalk
TurboReverb >> lowCut: aFrequency
	self set: 'LowCut' to: aFrequency

TurboReverb >> highCut: aFrequency
	self set: 'HighCut' to: aFrequency
```

To see the result: `TurboReverb default code`, and `TurboHoover new code` for a voice with its new send.

---

## 4. Choosing the name

`defaultName` builds three kinds of names: `reverbLowCut` (my globals), `reverbBus` (my bus), `hooverReverbSend` (each voice's send) and the local `toReverb` in each voice shred. So:

- it must be **new**: not `delay`, not `master`, and not another aux;
- it must **not start with a voice name** (`bell`, `kick`, `acid`, a `TurboSamples` folder ...). `TurboPhuckDisplay` puts a global under the voice whose name is its longest prefix, so `kickVerbTime` would show up in the kick panel instead of the master section;
- use a plain lowercase ChucK identifier.

---

## 5. What you get for free

Once the class exists:

| Where | What appears |
|---|---|
| Every voice shred (after it is sporked again) | `<voice>ReverbSend`, starting at 0 |
| Pharo | `(TurboPhuckRig default at: 'snare') send: 0.3 to: 'reverb'` |
| `TurboPhuckRig start` / `stop` / `reset` | spork, unspork and forget the reverb with the master |
| `TurboPhuckRig default auxAt: 'reverb'` | the aux, same as `TurboReverb default` |
| `TurboPhuck basicNew displayMasterUI` | one more row of knobs: Reverb LowCut, Reverb HighCut, Reverb Return |
| `TurboPhuckDisplay open` | the reverb globals in the master section, a `ReverbSend` knob (0 to 1) in every voice panel |

Knob labels are `<Name> <Suffix>` (`Reverb LowCut`). For other labels override `uiLabelFor:` in a `*CoypuIDE` extension method:

```smalltalk
TurboReverb >> uiLabelFor: aSuffix
	^ 'Verb ' , aSuffix
```

The rows of `displayMasterUI` come from `TurboAux>>uiKnobs`; the master section of `TurboPhuckDisplay` from `uiRanges`, `uiDefaults` and `uiLabels` (all in CoypuIDE, `TurboAux.extension.st`).

---

## 6. Load it into the running VM

The voices only get their new send when their shred is sporked again, so restart the rig:

```smalltalk
TurboPhuckRig stop; start.
```

That is enough when the aux uses built-in UGens only. With a new or changed **class-side `chuckClass`**, the VM must be fresh (a public ChucK class cannot be redefined):

```smalltalk
TurboPhuckRig stop.
PhuckVM reset.
TurboPhuckRig reset.
TurboPhuckRig start.
```

Then:

```smalltalk
(TurboPhuckRig default at: 'snare') send: 0.4 to: 'reverb'; trig.
TurboReverb default lowCut: 300; highCut: 5000; returnLevel: 0.7.
TurboPhuck basicNew displayMasterUI.
```

### Changing it later

| You change | Then |
|---|---|
| `graphCode`, `tickCode`, defaults in `globals`, `ranges` | `TurboReverb default spork`: only the aux shred is swapped, the voices keep playing |
| A new global | add it to `globals` and `ranges`, use it in `tickCode`, then `TurboReverb default spork` |
| `defaultName` | `TurboPhuckRig stop; start` (every voice's send changes name) |
| `chuckClass` | the full restart above |

Re-sporking a voice resets its globals to their defaults (its sends to 0), like any re-spork.

---

## 7. Check it

```smalltalk
TurboPhuckRigTest suite run.
TurboPhuckDisplayTest suite run.
```

Already covered for every aux, with no new test: each voice declares its send at 0, connects `v => Gain to<Name> => <name>Bus` and sets its gain every ms (`testEveryVoiceSendsIntoEachAux`), every voice compiles with all its sends (`testEveryVoiceCompiles`), `displayMasterUI` has one row per aux (`testMasterUIHasARowPerAux`).

Add one test that compiles the aux in an offline VM, like `testDelayCompiles`:

```smalltalk
TurboPhuckRigTest >> testReverbCompiles
	self loadLibrary.
	self compile: TurboReverb new code.
	#( 'reverbLowCut' 'reverbHighCut' 'reverbReturn' ) do: [ :each |
		self assert: (self vm globalTypeOf: each ifAbsent: [ nil ]) equals: #float ]
```

`testMasterUIWindowFitsItsRows` expects the widest row of `displayMasterUI` to have **4** knobs (the delay). An aux with more than 4 globals makes that row the widest: change the `4` in the test.

To hear the effect without the live VM, the generated code runs in the command-line ChucK too: write `TurboLibrary new code`, `TurboMaster new code` and `TurboReverb new code` to files and run them with a small harness that sends an `Impulse` into `reverbBus` (`chuck --silent ...`).


