# Installation and first verification

This guide sets up the two tools this cookbook uses: Audacity for manual
waveform inspection, listening review, and editing, and Python 3.11 or newer
for the deterministic example generator and its standard-library tests. The
repository does not claim that a specific Audacity version was tested, so
record the exact version you install in your own project notes before you rely
on a menu path, effect name, or export dialog described anywhere in this
cookbook. Audacity's interface and effect set change between releases, and a
step that works in one version may be renamed or moved in another.

## Install Audacity

Download Audacity from the official Audacity website
(<https://www.audacityteam.org/>) rather than a third-party mirror, and choose
the build for your operating system. Where the download page offers a checksum
or signature for the installer, verify it before running the installer; that
check confirms the file you received matches the file the project published,
which matters because audio editors are a common target for bundled adware on
unofficial sites. Install with default options unless your studio has a
documented reason to change them, then launch Audacity once and confirm it
opens to an empty project without error dialogs.

Audacity is free and open-source software, but that license covers the editor,
not the audio you put through it. Keep the distinction in mind from the first
session: sounds you record yourself, sounds you synthesize with the example
generator, and sounds you import from a library each carry different rights,
and the export step does not clear any of them. The delivery guide in this
cookbook covers how to record provenance alongside each asset.

## Install Python

The example generator and tests need Python 3.11 or newer and no third-party
packages. Check what you have before installing anything:

```sh
python --version
```

On systems where `python` points at an older interpreter, try `python3
--version` and use whichever command reports 3.11 or newer in the commands
below. If neither does, install a current Python from
<https://www.python.org/> or your operating system's package manager, then
re-run the version check in a fresh terminal so the updated path takes effect.

## Generate and test the example

From the repository root, generate the deterministic starter sound and run the
contract tests:

```sh
python examples/01-first-sfx/generate.py --output build/soft-pulse.wav
python -m unittest discover -s tests -v
```

The generator writes a mono, 16-bit PCM WAV file at 44.1 kHz lasting about
0.35 seconds: a short descending-pitch pulse with a decaying envelope and
deliberate digital headroom. The tests confirm the encoding, duration,
non-silence, headroom, and byte-for-byte determinism of that file. Determinism
is the point of the fixture — two runs on any machine produce identical bytes,
so a changed file always means changed code or changed parameters, never
editor state. If a test fails, read which property failed before regenerating:
a duration failure and a headroom failure point at different mistakes.

## Open the result in Audacity

Open `build/soft-pulse.wav` in Audacity and inspect it before you listen. The
waveform should show a brief burst that decays smoothly to silence, with no
flat-topped clipping, no visible DC offset shifting the waveform away from the
center line, and no abrupt vertical edge at the end that would click on
playback. Then listen on headphones and on a representative speaker at a
conservative volume. The automated tests cannot hear a click, judge whether
the pitch sweep reads as friendly or alarming, or tell you whether the sound
fits your game's mix; that judgment is the manual step this cookbook keeps
separate from file checks.

If you edit the sound, save an editable Audacity project separately from the
delivery WAV, and keep the generated original untouched so you can always
regenerate or compare against it. Export edited work using the target game's
agreed sample rate, channel count, bit depth, and filename convention, then
re-run file checks on the exported result rather than assuming the export
preserved the properties the tests verified.

## What this setup does not prove

A green test run proves measurable properties of one generated WAV file. It
does not prove the file was opened in Audacity, passed a listening review,
loops seamlessly, meets a loudness target, or suits any particular game. The
continuous integration workflow for this repository generates the WAV and runs
the same standard-library tests; it does not launch Audacity. Treat editor
inspection and listening as required manual gates, and write down the Audacity
version, export settings, and listening result for each asset you ship.
