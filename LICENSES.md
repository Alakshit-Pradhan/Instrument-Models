# Licences

The exports, the quantisation, the sample generation and the testing in this
repository are mine. The separation networks underneath two of the releases
are not: they are MIT licensed, and MIT asks for one thing back - that the
copyright notice travels with the thing it covers.

So it does. Both notices are below, and the first of them is also inside the
`twostem-v1` and `fourstem-v1` archives as a `LICENSE` file, next to the
model. Without them the copies here would not be licensed at all, which is
the only reason this file exists.

Nothing here is relicensed by sitting in my repository.

## The separation networks

Covers the model in `twostem-v1`, `fourstem-v1`, and the two earlier releases
that hold the same weights under their old file names.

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

## The TensorFlow Lite conversion

Covers the `.tflite` file in `karaoke-v1`, the one the Android build runs.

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

## The piano model

No licence is published for the network behind `piano-v2`. There is no
`LICENSE` file and no licence field on its model card, so there is no
copyright line to copy and none of the permissions above apply to it.

The export and the quantisation are mine; the weights are not, and nothing
grants permission to redistribute them. I have asked for that permission. If
the authors ask for it to come down, it comes down.
