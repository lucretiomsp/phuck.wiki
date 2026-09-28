# Phuck shim design (2026-09-24, build updated 2026-09-28)

- ChucK is C++ (`class ChucK`, core/chuck.h), so Pharo uFFI needs an `extern "C"` shim: libphuck.
- Model: src/host/chuck_main.cpp (ChucK + ChuckAudio/RtAudio, audio_cb calls `ChucK::run`) + src/host-web/chuck_emscripten.cpp (extern "C" globals API).
- Opaque handle `phuck_t*` -> FFIOpaqueObject in Pharo.
- Rule: no callbacks into Pharo. Getters are async in ChucK, so request -> poll ready -> read -> free (request pointer is the callbackID). Events: counter bumped by listener, Pharo polls. Console: chout/cherr buffered, Pharo drains.
- Two audio modes: shim owns device (phuck_audio_start) or Pharo drives phuck_run(in,out,frames).
- Default SAMPLE = float (check phuck_sample_size).
- ChuckAudio is a static singleton: one realtime VM per process.
- Raw FFI layer: plan is to generate it with pharo-cig from phuck.h; hand-written `Phuck` facade on top.

## Build
- CMakeLists.txt compiles phuck.cpp + ChucK core file list + host/chuck_audio.cpp + RtAudio.cpp into one shared lib (libphuck.so / libphuck.dylib / phuck.dll).
- Uses pre-generated parser (`chuck_yacc.c`, `-D__USE_CHUCK_YACC__`): no bison/flex.
- Bundled libsndfile (`util_sndfile.c`) on all OSes: no libsndfile dependency. Only WAV/AIFF-era formats. LGPL/GPL code, check licensing before commercial release.
- Linux: `-static-libstdc++ -static-libgcc`; runtime deps only libasound, libc, libm. Build deps: build-essential, cmake, libasound2-dev.
- macOS: Xcode CLT only; universal arm64+x86_64 via CMAKE_OSX_ARCHITECTURES.
- Windows: MSVC, DirectSound, static CRT.
- GitHub Actions (.github/workflows/build.yml): ubuntu-22.04, macos-14 universal, windows-2022; runs test_sine offline; uploads artifacts; tags `v*` create a release with zips.
- Verified on Linux (fresh ChucK clone, test_sine passes). macOS and Windows builds not yet run: first CI run will check them.