# How these programs were built

The programs and libraries are for Apple Silicon Macs and were built with [Homebrew](https://brew.sh).

## ffmpeg 9.0.2

Built from `sources/ffmpeg-9.0.2.tar.xz`. The settings match the [homebrew-ffmpeg recipe](https://github.com/homebrew-ffmpeg/homebrew-ffmpeg/blob/63d92839a6764d0802330ac7c38a91f29e24ce86/Formula/ffmpeg.rb) with its `--with-rubberband` option. These are the settings the program itself reports:

```
./configure \
  --prefix=/opt/homebrew/Cellar/ffmpeg/9.0.2 \
  --enable-shared \
  --cc=clang \
  --host-cflags= \
  --host-ldflags= \
  --enable-gpl \
  --enable-libaom \
  --enable-libdav1d \
  --enable-libharfbuzz \
  --enable-libmp3lame \
  --enable-libopus \
  --enable-libsnappy \
  --enable-libsvtav1 \
  --enable-libtheora \
  --enable-libvorbis \
  --enable-libvpx \
  --enable-libx264 \
  --enable-libx265 \
  --enable-libfontconfig \
  --enable-libfreetype \
  --enable-frei0r \
  --enable-libass \
  --enable-demuxer=dash \
  --enable-neon \
  --enable-opencl \
  --enable-audiotoolbox \
  --enable-videotoolbox \
  --disable-htmlpages \
  --enable-librubberband
make
make install
```

Some versions of that recipe include a fix for the OpenAPV library. This build doesn't use OpenAPV, so the fix changes nothing here. `frei0r-3.7.1.tar.gz` is included because its header file may be used while building; no frei0r code is bundled.

## Everything else

mp3gain and the libraries ffmpeg uses are Homebrew's own ready-made builds. The exact recipe for each is in [`build-recipes`](build-recipes). The recipes are Homebrew's work, under the [BSD 2-Clause license](build-recipes/LICENSE.txt).

Four libraries were patched before building:

| Library | Patch |
|---|---|
| GLib | `sources/glib-hardcoded-paths.diff` |
| libsamplerate | `sources/libsamplerate-e4a0ab46.patch`, `sources/libsamplerate-1abc6394.patch` |
| libvpx | At the end of `build-recipes/libvpx.rb` |
| Snappy | At the end of `build-recipes/snappy.rb` |

## Split Vocals tools

uv is the ready-made Apple Silicon version from [its authors](https://github.com/astral-sh/uv/releases/tag/0.14.0), unchanged. `sources/uv-0.14.0.tar.gz` is its source code, and `Cargo.lock` inside it lists the libraries built into it. Each library's source code is on [crates.io](https://crates.io).

Demucs, Dora and the ANTLR runtime were packed from the unchanged files in `sources` with `uv build --wheel`.

The other software Split Vocals uses, and the models, are not part of WaveEdit. WaveEdit downloads them from the places that publish them.

## Changes made for bundling

The programs' own code was not changed. For ffmpeg, mp3gain and their libraries, the library locations stored inside each file were rewritten with Apple's `install_name_tool` so that the files find each other inside the app, and the files were signed again with `codesign --sign -`.

To use your own build of any library, replace the file with the same name in `WaveEdit.app/Contents/Resources/ffmpeg-bin`, then run `codesign --force --sign - ` on that file and on the app.
