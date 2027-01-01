# Game audio delivery: formats, loudness, loops, and checks

A sound effect is not finished when it sounds right in the editor. It is
finished when the delivered file matches the game's agreed specification,
survives import into the engine without surprises, and can be traced back to a
source you have the right to ship. This guide covers the delivery decisions
that sit between an Audacity session and a game build: format choices, peak
and loudness discipline, loop boundaries, naming, provenance, and the checks
that catch the common failures before players hear them.

## Agree the delivery specification first

Before exporting anything, write down the target specification with whoever
owns the game's audio integration: sample rate, channel count, bit depth or
codec, peak ceiling, naming convention, and destination folder. Most delivery
defects are specification defects — a stereo file where the engine expects
mono positional audio, a 48 kHz export resampled badly by a 44.1 kHz pipeline,
or a filename the build script silently skips. The starter example in this
cookbook delivers mono, 16-bit PCM at 44.1 kHz, which is a reasonable default
for short interface and feedback sounds, but it is an example contract, not a
universal standard. Voice, music, and ambience usually need different choices,
and the engine's import settings are part of the specification too: many
engines recompress audio on import, so the file you deliver and the audio the
player hears are related but not identical.

Prefer uncompressed WAV for short sound effects you hand to an engine that
does its own compression; delivering an already-compressed file invites a
second lossy pass. For longer music or ambience delivered directly to a web
build, a compressed format such as Ogg Vorbis or Opus keeps download size
sane, at the cost of encoder delay and padding that can disturb tight loops.
Whichever you choose, export once from the editable project, and never treat a
compressed delivery file as a new editing source.

## Peak headroom is not loudness

Two different measurements get confused constantly. Peak level is the largest
sample value in the file; it tells you how close you are to clipping, and
nothing about how loud the sound feels. Perceived loudness depends on
duration, spectrum, and envelope, and is better described by integrated
loudness measures such as LUFS for longer material. A 350 millisecond pulse
normalized to full scale and a sustained tone normalized to full scale have the
same peak and very different impact in a mix.

Practical discipline follows from that distinction. Leave digital headroom on
individual effects — the starter generator peaks well below full scale on
purpose — because effects sum in the engine, and a stack of full-scale sounds
clips the mix bus even when each file is individually legal. Do not normalize
every asset to the same peak; that destroys the relative balance you chose
while editing and makes quiet-by-design sounds such as distant ambience
inexplicably prominent. Set levels relative to a reference sound in the actual
game scene, check the result on headphones and a small speaker, and only then
consider a final limiter on the mix, which is an engine-side decision rather
than something to bake into every file.

## Loop boundaries and clicks

Loops fail at the seam. A music or ambience loop whose first and last samples
do not connect smoothly produces a click or a rhythmic hiccup once per cycle,
and lossy encoding makes this worse by adding padding at both ends. Build
loops in the editor by selecting a region that starts and ends at matching
points in the waveform — ideally zero crossings with similar slope — then use
Audacity's loop playback to listen to the seam repeatedly at full volume
before exporting. Short crossfades can hide a seam in ambience, but they
change the loop's length and can smear transients in rhythmic material, so
prefer a clean edit point when one exists.

Verify the exported file, not just the session. Re-import the delivery file,
loop it, and listen again; sample-rate conversion, dithering, and codec
padding all happen after the point where the session sounded correct. If the
engine supports loop points stored in file metadata, confirm the engine
actually reads them rather than assuming the metadata survived export.

## Naming, provenance, and licensing

Use filenames that sort and search well: a category prefix, a descriptive
name, and a variant suffix where needed, all lowercase with hyphens or
underscores used consistently. Avoid embedding version numbers in delivery
filenames unless the build system expects them, because stale references to
old versions are a recurring source of missing-sound bugs.

Keep raw source audio, editable Audacity projects, and delivery exports in
separate folders, and record for each delivered asset its source, license or
authorship, intended use, sample rate, channels, bit depth, and peak ceiling.
Original recordings and synthesized sounds are yours to ship; library sounds,
sample packs, and third-party plugins each carry their own terms, and some
licenses restrict redistribution of the raw sound even when use inside a game
is allowed. Voice recordings need explicit authorization from the speaker
before they are committed anywhere, and private or identifiable recordings do
not belong in a public repository. When provenance is unclear, the asset is
not deliverable, however good it sounds.

## Delivery checklist and failure modes

Before handing files over, confirm each item on the exported files
themselves: the format matches the agreed specification; the start is trimmed
without cutting the attack and the end decays or loops without a click; peak
level leaves the agreed headroom; mono and stereo files are what their names
claim; and the file plays correctly after engine import, in the scene, at game
volume. The automated contract in this repository checks encoding, duration,
non-silence, headroom, and determinism for the generated example only. It does
not assess loudness perception, timbre, loop quality, accessibility, or fit in
the mix, and continuous integration does not open Audacity. Those judgments
remain manual, and recording who listened, on what equipment, and with what
result is what turns a folder of WAV files into a defensible delivery.
