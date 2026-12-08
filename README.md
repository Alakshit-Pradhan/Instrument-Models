# Instrument Models

Models and sample packs for my music app, **WeTune**.

None of this ships inside the app. The app downloads what it needs the first
time you use a feature and unpacks it on your device, so the install stays
small and you only pay for the features you actually open.

I host all of it here on purpose. The karaoke model used to be downloaded
from someone else's repo. If that tag had ever been deleted or moved, karaoke
would have broken for everyone who already had the app installed. Now the app
downloads from here and nowhere else.

## Releases

| Tag | Files | Size | Used for |
|---|---|---|---|
| [`piano-v1`](../../releases/tag/piano-v1) | `pop2piano-int8.zip` | 56.43 MB | Piano cover |
| [`karaoke-v1`](../../releases/tag/karaoke-v1) | `2stems.tar.gz` | 146 MB | Karaoke on Android |
| [`karaoke-onnx-v1`](../../releases/tag/karaoke-onnx-v1) | `2stems-onnx.tar.gz` | 73 MB | Karaoke everywhere else |
| [`instruments-v1`](../../releases/tag/instruments-v1) | seven `*_pack.zip` | 0.50 - 4.45 MB each | Guitar, harp, music box, violin, cello, flute, organ |

## Piano cover

62.45 MB after unpacking. Five files:

| File | Size | What it is |
|---|---|---|
| `encoder_int8.onnx` | 24.4 MB | T5 encoder, ONNX, int8 |
| `decoder_int8.onnx` | 33.0 MB | T5 decoder, ONNX, int8, no KV cache |
| `piano_model.json` | 1.2 KB | token ids, decode limits, composer index |
| `piano_pack.json` | 4.1 KB | which pitch each sample was recorded at |
| `piano_pack.pcm` | 5.0 MB | the piano samples, 22.05 kHz mono |

The model is Pop2Piano, exported to ONNX and quantised to int8. I didn't train
it. What I did here is the export, the quantisation and the testing below.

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

### Licence

Pop2Piano doesn't publish a licence. There's no `LICENSE` file in its repo and
no licence on its Hugging Face page, so there's nothing granting permission to
redistribute it. The ONNX files and the copy of the source under
[`upstream/`](upstream) are both here without that permission, and I've asked
for it.

Nothing here is relicensed by sitting in my repo. If one of the authors wants
it gone, open an issue and I'll take the release and the source down together.

## Karaoke

The same separation, released twice, because one form of it only runs on
phones.

`karaoke-v1` is the Spleeter TensorFlow Lite archive at v2.3, unchanged, just
hosted here instead of pulled from upstream. The app reads
`models/2stems/2stems.tflite` out of it on Android.

### Why there is a second one

That `.tflite` works out its own spectrogram inside the model. Doing that
needs an extra set of TensorFlow operators which, in practice, you only get on
Android. So karaoke was an Android-only feature, not because the separation
needs a phone, but because of where the spectrogram was being worked out.

`karaoke-onnx-v1` moves that line. It is the separation network on its own,
converted to ONNX from the TensorFlow model that sits in the same `karaoke-v1`
archive, which is the model the `.tflite` was made from. The spectrogram is
worked out by the app instead, so the model runs anywhere. It is also 73 MB
against 146 MB, because the archive it came from carries the model twice and
this one carries it once.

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

Spleeter and the TensorFlow Lite conversion are both MIT licensed. Both
licences are in [`LICENSES.md`](LICENSES.md). The ONNX conversion is mine and
changes nothing about that: it is the same model, in a different file format.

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
come from.

| Folder | Project | Licence |
|---|---|---|
| [`spleeter`](upstream/spleeter) | Spleeter | MIT |
| [`spleeter-tflite`](upstream/spleeter-tflite) | Spleeter TensorFlow Lite conversion | MIT |
| [`pop2piano`](upstream/pop2piano) | Pop2Piano | none published |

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

MIT asks for one thing back, that the copyright notice stays with the code.
It does, in that file and in every folder under `upstream/`.
