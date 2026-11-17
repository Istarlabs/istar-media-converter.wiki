# istar-media-converter

Converters for Dolphin's context menu, one binary per job, in one Cargo workspace. The
[README](https://github.com/Istarlabs/istar-media-converter#readme) says how to build and install them; these pages
say what they do.

| Page | Binary | What it does |
| --- | --- | --- |
| [[AV1 convert\|AV1-convert]] | `av1-convert` | Video to AV1 on the GPU, with deinterlacing and cropping decided by analysis - and the specification the code cites as `spec §N` |
| [[Audio converter\|Audio-converter]] | `istar-audio-converter` | Audio to MP3, OGG, FLAC, WAV, M4A, Opus or ALAC, or the audio stream extracted as it is |
| [[Image to PDF\|Image-to-PDF]] | `image-to-pdf` | One image to a PDF, or several images to one PDF |

What the three share - the log, the dialogs and notifications, gettext, the config file, running ffmpeg - is the
`media-core` crate.
