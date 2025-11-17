Slow Jazz with Strudel
======================

Summary
-------
This folder contains a ready-to-paste Strudel REPL snippet that produces a slow jazz ballad-style piece with brushed drums, upright bass, electric piano chords, and a soft sax lead.

Files
-----
- slow-jazz.txt — A code block you can paste directly into the Strudel REPL (https://strudel.cc/).

How to use
----------
1. Open https://strudel.cc/ in a Chromium-based browser (or a browser that supports the WebAudio features Strudel uses).
2. Open the REPL. Clear any code in the REPL, then copy & paste the contents of `slow-jazz.txt`.
3. Press play. You should hear the slow jazz groove. Adjust `setcpm(48)` for slower or faster groove (e.g., 40–60).

Tips & Tweaks
-------------
- Swap sounds: in the `sound()` or `.bank()` calls, use different GM sample names (see the REPL's `sounds` panel to find suitable replacements).
- Try a different key/scale: change `.scale("C:major")` to any other key, e.g. `D:minor`, `A:mixolydian`.
- Add swing: modify hi-hat `late()` values or create triplet-based patterns using `/` and `*` in the pattern strings.
- Reverb & space: tune `.room()` and `.rsize()` to adjust the ambience.

Recording / Exporting
---------------------
1. Use a loopback audio driver (on macOS: BlackHole) to capture Strudel audio into a DAW (Logic, Ableton). Set your browser to output audio via BlackHole and record on an audio track in the DAW. 
2. Or, use Strudel's OSC/MIDI features to direct patterns to SuperDirt/SuperCollider and then record audio there.
3. For offline/standalone behavior: install Strudel as a PWA or use `nativefier` to make a desktop app for local playback.

Further learning
----------------
- Strudel Workshop: https://strudel.cc/workshop/getting-started/
- Mini-Notation and Pattern Docs: https://strudel.cc/learn/mini-notation/
- Samples and Synths docs: https://strudel.cc/learn/samples/ and https://strudel.cc/learn/synths/

If you want, I can:
- Produce a tidy, polished Strudel program (with riff variations and more expressive melodies).
- Add a small Node + SuperCollider recipe to render this with SuperDirt offline to produce a wav file programmatically.

Have fun! 🎷
