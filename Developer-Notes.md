There's a handful of subtle gotchas that should probably be written down somewhere.

First of all, there's some annoying transposing in Signatory v1.0. Basically, the Python interface uses the convention of `(batch, stream, channel)`, as that's what's most common. Meanwhile the C++ uses the convention of `(stream, batch, channel)`, for speed.