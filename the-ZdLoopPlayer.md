A special loopPlayer that automatically puts your loops in time by changing their pitch if the file name contains bpm information so if the file contains a pipe followed by the bpms like in```myDrumLoop|167.wav```.
The ZdSampler player reads .wav and .aif files and it has its core a ChucK ```SndBuf``` [Unit Generator](https://ccrma.stanford.edu/~spencer/ckdoc/ugen.html#SndBuf)
```smalltalk
breaks := ZdLoopPlayer folder: 'TurboSamples/breaks'.
breaks play.                 "loads the library and starts the master bus, then its own shred"

breaks gate: 1.              "starts the loop, synced to performanceBPM (174 by default)"
breaks bpm: 140.             "follows the new tempo"
breaks slice: 4.             "jump to the 5th sixteenth"
breaks reverse: true.        "turns around at the playhead"
breaks reverse: false; wholeLoop.
breaks note: 67.             "+7 semitones on top of the sync"
breaks gain: 0.6.
breaks gate: 0.              "release"

breaks code.                 "the ChucK program it runs"
breaks stop.                 "removes its shred; the master bus keeps running"
```