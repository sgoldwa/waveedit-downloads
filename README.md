# Source code for the free software included with WaveEdit

WaveEdit for Mac comes with the free, separate programs **ffmpeg**, **mp3gain** and **uv**, and the libraries they use, including **Rubber Band**. This page has their complete source code, their licenses and notes on how they were built.

**To get everything at once:** choose **Code**, then **Download ZIP** (about 180 MB). You can also download single files below.

WaveEdit itself isn't open source, so its code isn't here.

## Which versions of WaveEdit this covers

| WaveEdit | Included software |
|---|---|
| Portable (1.0) | Everything below except mp3gain, mpg123 and the Split Vocals parts |
| 1.5, 1.7, 1.7.2 and 1.8 | Everything below except the Split Vocals parts |
| 1.9, 1.9.1 and 1.9.2 | Everything below |

The Split Vocals parts are uv, Demucs, Dora and the ANTLR runtime.

The source code will stay available here for at least three years after the last WaveEdit version that uses it.

## GPL and LGPL software

| Part | Version | License | Source code | What it does |
|---|---|---|---|---|
| ffmpeg | 9.0.2 | [GPL 2 or later (as built here)](licenses/ffmpeg%209.0.2.txt) | [ffmpeg-9.0.2.tar.xz](sources/ffmpeg-9.0.2.tar.xz) | Reads and saves audio formats |
| Rubber Band | 4.0.0 | [GPL 2 or later](licenses/Rubber%20Band%204.0.0.txt) | [rubberband-4.0.0.tar.bz2](sources/rubberband-4.0.0.tar.bz2) | Time Stretch, inside ffmpeg |
| mp3gain | 1.6.2 | [LGPL 2.1 or later](licenses/mp3gain%201.6.2.txt) | [mp3gain-1_6_2-src.zip](sources/mp3gain-1_6_2-src.zip) | MP3 volume |
| mpg123 | 1.33.7 | [LGPL 2.1](licenses/mpg123%201.33.7.txt) | [mpg123-1.33.7.tar.bz2](sources/mpg123-1.33.7.tar.bz2) | MP3 decoding for mp3gain |
| LAME | 4.0 | [LGPL 2 or later](licenses/LAME%204.0.txt) | [lame-4.0.tar.gz](sources/lame-4.0.tar.gz) | MP3 encoding |
| x264 | r3222 | [GPL 2 or later](licenses/x264%20r3222.txt) | [x264-r3222-b35605a.tar.gz](sources/x264-r3222-b35605a.tar.gz) | Video, part of ffmpeg |
| x265 | 4.3 | [GPL 2 or later](licenses/x265%204.3.txt) | [x265_4.3.tar.gz](sources/x265_4.3.tar.gz) | Video, part of ffmpeg |
| FriBidi | 1.0.18 | [LGPL 2.1 or later](licenses/FriBidi%201.0.18.txt) | [fribidi-1.0.18.tar.xz](sources/fribidi-1.0.18.tar.xz) | Text, part of ffmpeg |
| GLib | 2.90.1 | [LGPL 2.1 or later](licenses/GLib%202.90.1.txt) | [glib-2.90.1.tar.xz](sources/glib-2.90.1.tar.xz) | Used by HarfBuzz |
| gettext (libintl) | 1.0 | [LGPL 2.1 or later](licenses/gettext%201.0.txt) | [gettext-1.0.tar.gz](sources/gettext-1.0.tar.gz) | Used by GLib and Fontconfig |

## Other included software

| Part | Version | License | Source code | What it does |
|---|---|---|---|---|
| Graphite2 | 1.3.15 | [MIT, MPL 2, LGPL 2.1 or GPL 2 (your choice)](licenses/Graphite2%201.3.15.txt) | [graphite2-1.3.15.tgz](sources/graphite2-1.3.15.tgz) | Text, part of ffmpeg |
| AOM | 3.15.3 | [BSD 2-Clause](licenses/AOM%203.15.3.txt) | [aom-3.15.3.tar.gz](sources/aom-3.15.3.tar.gz) | Video, part of ffmpeg |
| Brotli | 1.2.1 | [MIT](licenses/Brotli%201.2.1.txt) | [brotli-1.2.1.tar.gz](sources/brotli-1.2.1.tar.gz) | Compression |
| dav1d | 1.5.5 | [BSD 2-Clause](licenses/dav1d%201.5.5.txt) | [dav1d-1.5.5.tar.bz2](sources/dav1d-1.5.5.tar.bz2) | Video, part of ffmpeg |
| Fontconfig | 2.18.4 | [MIT-style](licenses/Fontconfig%202.18.4.txt) | [fontconfig-2.18.4.tar.gz](sources/fontconfig-2.18.4.tar.gz) | Text, part of ffmpeg |
| FreeType | 2.15.0 | [FreeType License](licenses/FreeType%202.15.0.txt) | [freetype-2.15.0.tar.xz](sources/freetype-2.15.0.tar.xz) | Text, part of ffmpeg |
| HarfBuzz | 15.1.0 | [MIT-style](licenses/HarfBuzz%2015.1.0.txt) | [harfbuzz-15.1.0.tar.xz](sources/harfbuzz-15.1.0.tar.xz) | Text, part of ffmpeg |
| libass | 0.17.5 | [ISC](licenses/libass%200.17.5.txt) | [libass-0.17.5.tar.xz](sources/libass-0.17.5.tar.xz) | Text, part of ffmpeg |
| libogg | 1.3.6 | [BSD 3-Clause](licenses/libogg%201.3.6.txt) | [libogg-1.3.6.tar.gz](sources/libogg-1.3.6.tar.gz) | OGG files |
| libpng | 1.6.59 | [libpng License](licenses/libpng%201.6.59.txt) | [libpng-1.6.59.tar.xz](sources/libpng-1.6.59.tar.xz) | Pictures |
| libsamplerate | 0.2.2 | [BSD 2-Clause](licenses/libsamplerate%200.2.2.txt) | [libsamplerate-0.2.2.tar.xz](sources/libsamplerate-0.2.2.tar.xz) | Sample rate conversion |
| Theora | 1.2.0 | [BSD 3-Clause](licenses/Theora%201.2.0.txt) | [libtheora-1.2.0.tar.gz](sources/libtheora-1.2.0.tar.gz) | Video, part of ffmpeg |
| libunibreak | 8.0.1 | [zlib License](licenses/libunibreak%208.0.1.txt) | [libunibreak-8.0.1.tar.gz](sources/libunibreak-8.0.1.tar.gz) | Text, part of ffmpeg |
| libvmaf | 3.2.1 | [BSD 2-Clause plus Patent](licenses/libvmaf%203.2.1.txt) | [libvmaf-3.2.1.tar.gz](sources/libvmaf-3.2.1.tar.gz) | Video, part of ffmpeg |
| libvorbis | 1.3.7 | [BSD 3-Clause](licenses/libvorbis%201.3.7.txt) | [libvorbis-1.3.7.tar.xz](sources/libvorbis-1.3.7.tar.xz) | OGG encoding |
| libvpx | 1.17.0 | [BSD 3-Clause](licenses/libvpx%201.17.0.txt) | [libvpx-1.17.0.tar.gz](sources/libvpx-1.17.0.tar.gz) | Video, part of ffmpeg |
| libX11 | 1.8.14 | [MIT-style](licenses/libX11%201.8.14.txt) | [libX11-1.8.14.tar.gz](sources/libX11-1.8.14.tar.gz) | Part of ffmpeg |
| libXau | 1.0.12 | [MIT-style](licenses/libXau%201.0.12.txt) | [libXau-1.0.12.tar.xz](sources/libXau-1.0.12.tar.xz) | Part of ffmpeg |
| libxcb | 1.17.0 | [MIT-style](licenses/libxcb%201.17.0.txt) | [libxcb-1.17.0.tar.xz](sources/libxcb-1.17.0.tar.xz) | Part of ffmpeg |
| libXdmcp | 1.1.5 | [MIT-style](licenses/libXdmcp%201.1.5.txt) | [libXdmcp-1.1.5.tar.xz](sources/libXdmcp-1.1.5.tar.xz) | Part of ffmpeg |
| Opus | 1.6.1 | [BSD 3-Clause](licenses/Opus%201.6.1.txt) | [opus-1.6.1.tar.gz](sources/opus-1.6.1.tar.gz) | Opus audio |
| PCRE2 | 10.49 | [BSD 3-Clause](licenses/PCRE2%2010.49.txt) | [pcre2-10.49.tar.bz2](sources/pcre2-10.49.tar.bz2) | Used by GLib |
| Snappy | 1.3.1 | [BSD 3-Clause](licenses/Snappy%201.3.1.txt) | [snappy-1.3.1.tar.gz](sources/snappy-1.3.1.tar.gz) | Compression |
| SVT-AV1 | 4.3.0 | [BSD 3-Clause Clear](licenses/SVT-AV1%204.3.0.txt) | [SVT-AV1-v4.3.0.tar.bz2](sources/SVT-AV1-v4.3.0.tar.bz2) | Video, part of ffmpeg |
| uv | 0.14.0 | [MIT or Apache 2.0 (your choice)](licenses/uv%200.14.0.txt) | [uv-0.14.0.tar.gz](sources/uv-0.14.0.tar.gz) | Sets up Split Vocals |
| Demucs | 4.0.1 | [MIT](licenses/Demucs%204.0.1.txt) | [demucs-4.0.1.tar.gz](sources/demucs-4.0.1.tar.gz) | Split Vocals (the program, not its model) |
| Dora | 0.1.12 | [MIT](licenses/Dora%200.1.12.txt) | [dora_search-0.1.12.tar.gz](sources/dora_search-0.1.12.tar.gz) | Used by Demucs |
| ANTLR runtime | 4.9.3 | [BSD 3-Clause](licenses/ANTLR%20runtime%204.9.3.txt) | [antlr4-python3-runtime-4.9.3.tar.gz](sources/antlr4-python3-runtime-4.9.3.tar.gz) | Used by Demucs |
| XZ Utils (liblzma) | 5.8.4 | [0BSD](licenses/XZ%20Utils%205.8.4.txt) | [xz-5.8.4.tar.gz](sources/xz-5.8.4.tar.gz) | Compression |

## Building it yourself

See [BUILDING.md](BUILDING.md). [SHA256SUMS.txt](SHA256SUMS.txt) lists a checksum for every source file.

## Your rights

You may use, copy, change and share this software under the licenses above. It comes with no warranty. It belongs to its authors, who don't endorse WaveEdit.

Is something missing or wrong? Open an issue on this page.
