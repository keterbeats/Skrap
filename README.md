# Skrap

The smallest way from a beat to a finished mix. One file for Windows, 1.6 MB, nothing to install.

1. Drop a beat into the window.
2. **Record**, rap, **Stop**.
3. **Export**, give the track a name.

The voice is mixed by itself: noise, level, tone, sharp s sounds, compression and echo. Without effects on the master the export is a clean 24-bit WAV with 3 dB of room at the top, ready for any mastering service or another DAW. The mouse and its wheel do everything.

## Buttons

- **Record** starts at the playhead, two seconds early when it stands inside the song. Recording over a take makes a new row: the first one becomes a double, the ones after it adlibs.
- **Hear me**: your own voice in the headphones all the time: before, during and after the recording. Do not use it with speakers. The master effects rest while it is on and while you record, so nothing delays you.
- **Tune**: Off, Soft, Hard. The key is found in the beat, click it if it is wrong.
- **Beat, Voice, Space**: how loud the two are and how much echo the voice gets.
- **Listen**: how loud all of it is in your ears. Never changes the export.
- **Voice FX**: what happens to the voice, for leads, doubles and adlibs: balance, compressor, de-esser, width, echo, reverb, cleaning. *Keep as default* makes it the start of every new song.
- **Master FX**: six slots. Compressor, Limiter, De-esser, Parametric EQ and LUFS Meter are always there. *Find VST3* looks for your plugins, only when you click it. Waves plugins appear one by one, like all the others. A star keeps a plugin on top of the list. Type to search. *Bypass Master FX* switches all of them off at once, for your ears and for the export.
- **EQ** on the beat: a parametric EQ for the beat alone.
- **Loop**: drag with the right button over the part you want, or right-click its start and then its end. Play repeats it, Export writes only it. A right-click removes it.
- **Move (V), Cut (C), Select (S)**, left of the ruler: drag a take or its edges; click where to cut; drag a frame around several. **Backspace** deletes, **Ctrl+C** copies, **Ctrl+V** puts it where the mouse is.
- Click **Lead** on a row to make it a Double or an Adlib, **M** mutes it, **S** plays only it.
- The ruler on top moves the playhead. **Space** plays and stops, twice goes back to the last place, three times to the start. **Ctrl+Z** undoes.
- Wheel: zoom. Wheel over the time line: sideways. Wheel over a slider: its value.
- **Save** writes one `.skrap` file with the beat, all takes and all settings. Everything Skrap writes stays in the folder where it lies. Skrap never asks before closing, so save what you want to keep.
- **Mic ...** chooses the microphone and the output and measures the delay. On Linux, on a phone and with Bluetooth do that once.

## Where it runs

Windows 7, 10 and 11, Linux through Wine or Bottles, Macs through Windows in UTM. `Skrap.exe` is the 64-bit one and loads 64-bit VST3 plugins. `Skrap32.exe` is the same for 32-bit Windows and 32-bit plugins; it is built so that it can start on Windows XP too. Where VST3 does not work, the built-in effects still do.

Beats: MP3, WAV, FLAC, OGG. M4A works where Windows itself can read it.

The folder `math` holds exp, log, pow, sin and cos from musl (MIT). `build.sh` in `Skrap-src.zip` builds both with MinGW-w64. License: GPL v3. Decoders: minimp3 (CC0), dr_flac and stb_vorbis (public domain). The folder `vst3` holds the VST3 interfaces of Steinberg, used under the GPL v3. VST is a trademark of Steinberg Media Technologies GmbH.
