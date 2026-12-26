# Skrap

The smallest way from a beat to a finished mix. One file for Windows, 1.4 MB, nothing to install.

1. Drop a beat into the window.
2. **Record**, rap, **Stop**.
3. **Export**, give the track a name.

The voice is mixed by itself: noise, level, tone, sharp s sounds, compression and echo. There is no mastering: the export is a clean 24-bit WAV with 3 dB of room at the top, ready for any mastering service or another DAW. The mouse and its wheel do everything, there are no keys to learn.

## Buttons

- **Record** starts at the playhead, two seconds early when it stands inside the song. Recording over a take makes a new row.
- **Again** throws the take away and records it again from the same place.
- **Double** records a second voice over the selected take. Doubles are quieter and wide.
- **Hear me**: your own voice in the headphones all the time: before, during and after the recording. Do not use it with speakers.
- **Tune**: Off, Soft, Hard. The key is found in the beat, click it if it is wrong.
- **Beat, Voice, Space**: how loud the two are and how much echo the voice gets.
- **Listen**: how loud all of it is in your ears. Never changes the export.
- **Loop**: drag with the right button over the part you want, or right-click its start and then its end. Play repeats it, Export writes only it. A right-click removes it.
- **Cut, Delete, Undo, Redo**. Drag a take to move it, drag its edges to shorten it.
- Click **Lead** on a row to make it a Double or an Adlib, **M** mutes it.
- Wheel: zoom. Wheel over the time line: sideways. Wheel over a slider: its value.
- **Save** writes one `.skrap` file with the beat and all takes. Skrap never asks before closing, so save what you want to keep.
- **Mic ...** chooses the microphone and the output and measures the delay. On Linux, on a phone and with Bluetooth do that once.

## Where it runs

Windows 7, 10 and 11, Linux through Wine or Bottles, Macs through Windows in UTM. `Skrap.exe` is the 32-bit one and runs everywhere 32-bit programs do. If it does not start, take `Skrap64.exe`; the two are the same.

Beats: MP3, WAV, FLAC, OGG. M4A works where Windows itself can read it.

`build.sh` in `Skrap-src.zip` builds both with MinGW-w64. License: GPL v3. Decoders: minimp3 (CC0), dr_flac and stb_vorbis (public domain).
