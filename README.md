# Skrap

### [Download Skrap](https://github.com/keterbeats/Skrap/raw/HEAD/Skrap.zip)

Unpack the ZIP where you like and start `Skrap.exe`. If it does not start, take [the 32-bit one](https://github.com/keterbeats/Skrap/raw/HEAD/Skrap32.zip). Windows may warn you, because the program has no paid signature: **More info**, then **Run anyway**.

The smallest way from a beat to a finished mix. One file for Windows, 1.6 MB, nothing to install. The first start puts a shortcut on the desktop, once.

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
- **Voice FX**: what happens to the voice, for leads, doubles and adlibs: balance, compressor, de-esser, width, echo, reverb, cleaning. *Keep as default* makes it the start of every new song. *Save as preset* keeps the whole voice under a name, one for every person or style; a click on the name brings it back. What is marked *(all)*, the auto balance, the compressor and the de-esser, is one setting for leads, doubles and adlibs. Presets lie in `Skrap.voices` next to the program, so they can be copied to another computer.
- **Master FX**: six slots. Compressor, Limiter, De-esser, Parametric EQ and LUFS Meter are always there. *Find VST3* looks for your plugins, only when you click it. Waves plugins appear one by one, like all the others. Plugins in the folder `Plugins` next to Skrap are in the list by themselves (see Patcher). A star keeps a plugin on top of the list. Type to search. *Bypass Master FX* switches all of them off at once, for your ears and for the export.
- **EQ** on the beat: a parametric EQ for the beat alone.
- **Loop**: drag with the right button over the part you want, or right-click its start and then its end. Play repeats it, Export writes only it. A right-click removes it.
- **Move (V), Cut (C), Select (S)**, left of the ruler: drag a take or its edges; click where to cut; drag a frame around several. **Backspace** deletes, **Ctrl+C** copies, **Ctrl+V** puts it where the mouse is.
- Click **Lead** on a row to make it a Double or an Adlib, **M** mutes it, **S** plays only it.
- The ruler on top moves the playhead. **Space** plays and stops, twice goes back to the last place, three times to the start. **Ctrl+Z** undoes.
- Wheel: zoom. Wheel over the time line: sideways. Wheel over a slider: its value.
- **Save** writes one `.skrap` file with the beat, all takes and all settings. Everything Skrap writes stays in the folder where it lies. Skrap never asks before closing, so save what you want to keep.
- **Mic ...** chooses the microphone and the output and measures the delay. On Linux, on a phone and with Bluetooth do that once.

## Patcher

[Patcher](https://github.com/keterbeats/Patcher) makes plugins out of plugins: a chain of up to six, with your settings, behind one to four knobs, with a meter under them: loudness (LUFS) or gain reduction.

1. Drop a song into it, so that you hear what you do. Add plugins on the left, from top to bottom, and set them up in their own windows.
2. Click **Make a plugin**. Give it a name and a colour.
3. **Add a control to the knob**, then move a control in the window of a plugin: from where it should be at 0 % to where it should be at 100 %. As many controls as you like. **Add wet / dry** blends the whole chain. **Add a knob** makes another one, up to four.
4. **Save as VST3**. Saved into the folder `Plugins` next to Skrap, Esmera or Krumb, it is in their list at once.

The effects of Skrap go into the new plugin completely. Plugins of other makers do not: the new one starts them, so they must be installed, with their licence, on every computer it is used on. Without them it lets the sound through and says what is missing. A right-click on the face opens their windows.

**Take a snapshot** makes a plugin that needs none of them. Patcher plays noise and your song through the chain at five places of the knob and then turns a model of its own (a measured filter, four bands of dynamics, a compressor, a soft clipper and a limiter) until both say the same. No code of the other plugin is read or copied. With one knob it takes some minutes. Several knobs are measured in all their combinations (two knobs: 16 places, three: 27, four: 81), because one often changes what the other does, and that can take from ten minutes to hours, depending on the computer. Then **Original** and **Snapshot** compare the two by ear, and what is chosen there is what gets saved.

- The numbers say how far the snapshot is from the original, measured on a part of the song the model was not fitted to. -30 dB is close, -20 dB can be heard.
- Equalizers, clippers, limiters, compressors, de-essers, saturators, multiband compressors with up to four bands and width come out well. With more bands than four it is only roughly right. Reverb, echo, chorus, pitch and everything that moves by itself does not.
- Use a full mix with loud and quiet places, at the level the plugin will get later.
- For Skrap it becomes a folder with a 64-bit and a 32-bit plugin inside, so it works in Skrap32 too.
- Some licences forbid taking a plugin apart. Read the one of your plugin before you give a snapshot to others.

**Save** keeps the chain as a `.patch`. The same name made again replaces the old plugin in all projects.

## Where it runs

Windows 7, 10 and 11, Linux through Wine or Bottles, Macs through Windows in UTM. `Skrap.exe` is the 64-bit one and loads 64-bit VST3 plugins. `Skrap32.exe` is the same for 32-bit Windows and 32-bit plugins; it is built so that it can start on Windows XP too. Where VST3 does not work, the built-in effects still do.

Beats: MP3, WAV, FLAC, OGG. M4A works where Windows itself can read it.

The folder `math` holds exp, log, pow, sin and cos from musl (MIT). `build.sh` in `Skrap-src.zip` builds all three with MinGW-w64. License: GPL v3. Decoders: minimp3 (CC0), dr_flac and stb_vorbis (public domain). The folder `vst3` holds the VST3 interfaces of Steinberg, used under the GPL v3. VST is a trademark of Steinberg Media Technologies GmbH.
