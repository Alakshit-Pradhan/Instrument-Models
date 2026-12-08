# Licences

Licences for the work I redistribute here.

A copy of each project's source is in this repo under
[`upstream/`](upstream). Nothing is fetched from anywhere else, so the repo
works on its own.

The copyright lines below have to stay. That is the one thing MIT asks for,
and without them the copies here aren't licensed at all.

## Spleeter (Deezer SA)

In this repository: [`upstream/spleeter`](upstream/spleeter)

```
MIT License

Copyright (c) 2019-present, Deezer SA.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Spleeter TensorFlow Lite conversion (Jinay Patel)

In this repository: [`upstream/spleeter-tflite`](upstream/spleeter-tflite)

This is the work that produced `2stems.tflite`, the file the app actually
runs for karaoke.

```
MIT License

Copyright (c) 2020 Jinay Patel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Pop2Piano (Jongho Choi, Kyogu Lee)

In this repository: [`upstream/pop2piano`](upstream/pop2piano)

There's no licence published for this one. No `LICENSE` file in the repo and
nothing on the Hugging Face page, so there's no copyright line to copy and
none of the MIT permissions above apply.

So the ONNX export in `piano-v1` and the source copy are both here **without
permission**, which I've asked for. I keep them here so this repo doesn't
break if the original moves or goes away. Being here doesn't relicense
anything. If the authors ask, the release and the source copy both come
down.

## Verifying the copies

Each folder is a tarball unpacked with nothing added, removed or edited.
Here are the checksums if you want to check instead of trusting me:

| Tree | Taken from | SHA-256 of the tarball |
|---|---|---|
| `upstream/spleeter` | release tarball | `fbe3bfd6a7ad79ebe77c14e3f24df9ab7b502c2f47e41069ff00f99b4e50a576` |
| `upstream/spleeter-tflite` | release tarball | `4afdf8a0a2de988e7d848078bc203455ae789b460f934842a6f572cfd7cb7e87` |
| `upstream/pop2piano` | commit `f218c094c3e185d43fa700ed5724cc616be5608f` | `a70db6d90fe4c4186166d05b5af90da46b20db05d30a8b522909b136afab8a01` |

Pop2Piano has no releases, so that one is a commit tarball rather than a tag.
It's whatever `main` pointed at when I took the copy.
