# Instrument Models

Models and sample packs for my music app, **WeTune**.

None of this ships inside the app. The app downloads what it needs the first
time you use a feature and unpacks it on your device, so the install stays
small and you only pay for the features you actually open.

I host all of it here on purpose. The karaoke model used to be downloaded from
someone else's repo. If that tag had ever been deleted or moved, karaoke would
have broken for everyone who already had the app installed. Now the app
downloads from here and nowhere else.

## Releases

| Tag | Files | Size | Used for |
|---|---|---|---|
| [`piano-v2`](../../releases/tag/piano-v2) | `piano-cover-int8.zip` | 56.43 MB | Piano cover |
| [`piano-v1`](../../releases/tag/piano-v1) | the same files, earlier archive name | 56.43 MB | Piano cover, for builds released before `piano-v2` |
| [`karaoke-v1`](../../releases/tag/karaoke-v1) | `2stems.tar.gz` | 146 MB | Karaoke on Android |
| [`twostem-v1`](../../releases/tag/twostem-v1) | `twostem-onnx.tar.gz` | 73 MB | Karaoke everywhere else |
| [`karaoke-onnx-v1`](../../releases/tag/karaoke-onnx-v1) | the same model, earlier file name | 73 MB | Karaoke elsewhere, for builds released before `twostem-v1` |
| [`fourstem-v1`](../../releases/tag/fourstem-v1) | `fourstem-onnx.tar.gz` | 139 MB | Four stems with a fader on each |
| [`karaoke-4stem-v1`](../../releases/tag/karaoke-4stem-v1) | `4stems-onnx.tar.gz` | 139 MB | The same four stems, for builds released before `fourstem-v1` |
| [`instruments-v1`](../../releases/tag/instruments-v1) | seven `*_pack.zip` | 0.50 - 4.45 MB each | Guitar, harp, music box, violin, cello, flute, organ |
| [`instruments-v2`](../../releases/tag/instruments-v2) | fifteen `*_pack.zip` | - | Fifteen more instruments |
| [`percussion-v1`](../../releases/tag/percussion-v1) | `*_pack.zip` | - | Percussion |
| [`percussion-v2`](../../releases/tag/percussion-v2) | three `*_pack.zip` | 0.37 - 1.80 MB each | Tabla, dholak, drums |

Nothing here is ever deleted, only superseded. An app that is already on
somebody's phone downloads from the tag it was built against, and a tag that
disappears breaks it.

## Piano cover

62.45 MB after unpacking. Five files:

| File | Size | What it is |
|---|---|---|
| `encoder_int8.onnx` | 24.4 MB | T5 encoder, ONNX, int8 |
| `decoder_int8.onnx` | 33.0 MB | T5 decoder, ONNX, int8, no KV cache |
| `piano_model.json` | 1.2 KB | token ids, decode limits, composer index |
| `piano_pack.json` | 4.1 KB | which pitch each sample was recorded at |
| `piano_pack.pcm` | 5.0 MB | the piano samples, 22.05 kHz mono |

The model turns a song into a piano arrangement. I didn't train it. What I did
here is the export to ONNX, the quantisation and the testing below.

### Why int8 per-channel

I tested both kinds of int8 against the full fp32 model on the same 34 pieces
of real music:

| Version | Pieces that came out identical | Notes matching | Size |
|---|---|---|---|
| fp32 | 34 / 34 | 100% | 225.8 MiB |
| **int8, per-channel** | **28 / 34** | **94.8%** | **57.4 MiB** |
| int8, one scale per tensor | 22 / 34 | 81.0% | 57.0 MiB |

Per-channel is 0.45 MiB bigger than per-tensor and gets 14% more notes right,
so that's the one I shipped. Both are a quarter the size of fp32.

### The piano sound

`piano_pack.pcm` is not recorded from a real piano. I generate every note with
a struck-string model, so there's no sample library in here and no sample
licence to worry about.

`piano-v2` holds the same five files under an archive name of this project's
own. The names inside did not change, so an install made from `piano-v1` is
already complete and nothing re-downloads.

### Licence

This model publishes no licence. There's no `LICENSE` file in its repository
and none on its model page, so there's nothing granting permission to
redistribute it. The ONNX files and the copy of the source under
[`upstream/`](upstream) are both here without that permission, and I've asked
for it. Its authors are named in `piano_model.json` inside the archive and in
[`LICENSES.md`](LICENSES.md), because a model nobody has licensed is the last
thing that should look like mine.

Nothing here is relicensed by sitting in my repo. If one of the authors wants
it gone, open an issue and I'll take the release and the source down together.

## Karaoke

The same separation, released twice, because one form of it only runs on
phones.

`karaoke-v1` is a TensorFlow Lite archive, unchanged, just hosted here instead
of pulled from upstream. The app reads `models/2stems/2stems.tflite` out of it
on Android.

### Why there is a second one

That `.tflite` works out its own spectrogram inside the model. Doing that
needs an extra set of TensorFlow operators which, in practice, you only get on
Android. So karaoke was an Android-only feature, not because the separation
needs a phone, but because of where the spectrogram was being worked out.

`twostem-v1` moves that line. It is the separation network on its own,
converted to ONNX from the TensorFlow model that sits in the same `karaoke-v1`
archive, which is the model the `.tflite` was made from. The spectrogram is
worked out by the app instead, so the model runs anywhere. It is also 73 MB
against 146 MB, because the archive it came from carries the model twice and
this one carries it once.

`karaoke-onnx-v1` is the same model under its previous file name, kept for
builds released before `twostem-v1`. Same length, same sha256; only the name,
the manifest's `format` string and the added `LICENSE` differ.

`manifest.json` ships beside it with everything the app needs either side of
the model: the window length and hop, the 1024 bins the network is given, the
512-frame block it works in, and the mask formula with its two constants.
Written down there rather than typed into the app, so the two can't drift
apart.

### What I checked

Not "it converted, ship it". Against the TensorFlow model on the same input:

| Compared | Largest difference |
|---|---|
| Vocal mask | 1.3e-06 |
| Accompaniment mask | 2.4e-07 |
| Whole chain, 20 s of audio | 3.6e-07 of signal level, about -129 dB |

Those are float32 rounding, not a change in behaviour. It is the same
separation.

Both releases are float32. I did not quantise this one. Quantising the piano
model was worth it because I could measure what it cost in notes, and the
answer was small. Here the model's whole job is to decide how much of each
frequency is voice, and the download is already no bigger than the one it
replaces, so there is nothing to buy with the risk.

### Licence

MIT, for the network and for the TensorFlow Lite conversion it came through.
Both notices, with their copyright lines, are in [`LICENSES.md`](LICENSES.md),
and the first of them is inside the `twostem-v1` archive as well, next to the
model, so the notice travels with the thing it covers. The ONNX conversion is
mine and changes nothing about that: it is the same model, in a different file
format.

## Four stems

`fourstem-v1` is a four-stem network - vocals, drums, bass and everything else
- converted to ONNX the same way the two-stem one was, so there is a level on
each instead of a voice and a backing. `karaoke-4stem-v1` is the same network
under its previous file name, kept for builds released before this one.

### Why this one and not a better model

I measured both. MUSDB18's 7-second sample set, sixteen tracks with real
ground-truth stems, on a 16-thread desktop CPU:

| model | vocals | drums | bass | other | mean | realtime factor |
|---|---|---|---|---|---|---|
| this one | 5.41 | 4.86 | 4.56 | 3.88 | **4.68 dB** | **0.055** |
| htdemucs | 8.78 | 8.68 | 9.96 | 6.55 | **8.49 dB** | 1.158 |

htdemucs is better by 3.8 dB and slower by 14 to 21 times. On a 30-second
excerpt, where its own 7.8-second segment is not mostly padding, it measured
0.757 against this network's 0.030. A phone is several times slower than that
desktop again, which puts a four-minute song somewhere between twelve and
twenty-four minutes. The two-stem karaoke takes a minute and a half and that
is already the slowest thing in the app.

So this is the one that ships, and htdemucs stays a candidate for desktops.

### Why four and not five

I tried five-stem before and took it out: its "other" came back as a smear.
That is not a general fact about this family of networks, it is specific to
five - five splits a piano head off and "other" is left holding whatever that
head failed to claim. There is no piano head in four, and the four scores
above are within 1.5 dB of each other.

### One thing worth knowing before you use it

The drums stem is a *kit* drum stem. On a controlled tabla-and-piano mix at
equal level, almost none of the tabla arrived in it - it went to "other".
htdemucs split it better, about a third into drums, but neither model treats a
tabla as a drum, because neither was trained on one. If you are separating
Indian music, the fourth stem is where the percussion is.

### What is in it

The U-Net stack on its own: a magnitude spectrogram in at `[1, 512, 1024, 2]`,
four sigmoid masks out. The transform is left to whoever calls it, which is
why this runs everywhere rather than on Android only - the reason the two-stem
model needed two releases is in the section above.

The mask covers the lowest 1024 of 2049 bins, so everything above about 11 kHz
is gone from every stem. Four stems at full level do not add back up to the
original recording.

### What I checked

Against the TensorFlow checkpoint on the same input, the largest absolute
difference across all four masks is **1.4e-05**. That is float32 rounding. The
conversion script checks it every run and refuses to pack a model that fails,
because a graph this size can convert without any error and still be wrong in
one branch.

`fourstem-v1` and `karaoke-4stem-v1` hold the same weights. Same file length,
and six differing bytes, all of them inside the ONNX `doc_string` - a
description field no runtime reads.

I also built float16 and int8 and am shipping neither:

| build | size | mean SDR | realtime factor |
|---|---|---|---|
| float32 | 157.2 MB | 4.68 dB | 0.075 |
| float16 | 78.6 MB | 4.68 dB | 0.175 |
| int8 | 104.9 MB | 4.40 dB | 0.183 |

float16 costs nothing in quality - identical to two decimal places on every
stem - and is exactly half the size, but it is 2.3x slower, because ONNX
Runtime's CPU provider casts back to float32 at every operator. If a phone
runs out of memory rather than patience, that is the build to ask me for. int8
is both worse and bigger than float16, because the decoder is `ConvTranspose`
and dynamic quantisation leaves those alone.

### Licence

MIT. The notice, with its copyright line, is in [`LICENSES.md`](LICENSES.md).
`fourstem-v1` carries a copy of it inside the archive as well, next to the
model, so the notice travels with the thing it covers rather than staying on a
web page. The ONNX conversion is mine and changes nothing about that: same
model, different file format.

## The other instruments

One zip per instrument. Each has a block of audio and a table saying which
pitch every note was recorded at and where its loop is.

| File | Download | On disk | Range | Notes at once |
|---|---|---|---|---|
| `guitar_pack.zip` | 2.56 MB | 2.86 MB | E2 - E6 | 6 |
| `harp_pack.zip` | 4.45 MB | 4.71 MB | C1 - G7 | 6 |
| `musicbox_pack.zip` | 2.12 MB | 2.19 MB | C4 - C7 | 3 |
| `violin_pack.zip` | 1.14 MB | 2.69 MB | G3 - E7 | 1 |
| `cello_pack.zip` | 0.73 MB | 2.69 MB | C2 - A5 | 1 |
| `organ_pack.zip` | 0.59 MB | 3.54 MB | C2 - C7 | 8 |
| `flute_pack.zip` | 0.50 MB | 2.19 MB | C4 - C7 | 1 |

The last column isn't just information. The app's arranger is bound by it. A
violin can only play one note at a time, which is why its part comes out as a
line instead of a piano part moved onto a violin.

None of these are recorded from real instruments either. I generate every
note, so again there's no sample library in here.

## `upstream/`

[`upstream/`](upstream) holds the full source of the projects these models
come from, one folder each, together with their licences and copyright lines.

Same reason as the releases: if one of those repos disappears, everything
needed to explain and rebuild what I release here is still here. A link only
works for as long as someone else keeps it working.

These are reference copies. The app never reads them and nothing here is built
from them.

Each folder is an unmodified tarball, unpacked with nothing added, removed or
edited. The checksums are in [`LICENSES.md`](LICENSES.md) if you want to check
a copy instead of trusting it.

## Credits and licences

The releases here are my work: the ONNX exports, the quantisation, the sample
generation and the testing. The models underneath them are not, and the
licences, with the copyright lines, are in [`LICENSES.md`](LICENSES.md).

MIT asks for one thing back, that the copyright notice stays with the code. It
does, in that file, in every folder under `upstream/`, and inside the
`twostem-v1` and `fourstem-v1` archives themselves.
