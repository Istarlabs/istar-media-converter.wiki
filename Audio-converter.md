# Audio converter

`istar-audio-converter` converts audio from Dolphin's context menu: right-click one or more audio or video files,
open *Audio Converter* and pick a format. It is a Rust port of SavageCore's
[dolphin-audio-converter](https://github.com/SavageCore/dolphin-audio-converter).

## What it does

- Converts to **MP3, OGG (Vorbis), FLAC, WAV, M4A (AAC), Opus or ALAC**, each with a quality of its own
- **Extracts** the audio stream without re-encoding, into a matching container (*Extract Audio*)
- **Extract and convert**: asks for a target format first, then converts
- Runs a batch on up to four parallel workers, with a progress dialog weighted by each file's duration and a
  Cancel button
- **Warns** before a conversion that loses quality: lossy to lossy, and lossy to lossless (which only makes the file
  bigger)
- Writes every outcome to `~/.local/state/istar-audio-converter/istar-audio-converter.log`

## Usage

```bash
istar-audio-converter --format mp3 song.wav other.flac   # with the configured quality for MP3
istar-audio-converter --extract video.mkv                 # the audio stream as it is
istar-audio-converter --extract-convert video.mkv         # pick a format, then convert
istar-audio-converter --configure                         # the quality per format
```

## Quality settings

`--configure` opens a dialog with one quality per format; it is also the last entry of the menu. The choices are
stored as `key=value` lines in `~/.config/istar-audio-converter/config.txt`:

```
mp3=V0
ogg=Q6
opus=128k
```

A value that is not in a format's quality table is ignored and the default is used. Use `--configure` rather than
editing the file by hand.

The menu entries show the configured quality in their names ("Convert to MP3 (V0)"), so the menu is written by the
binary itself rather than from a fixed file:

- `rust.py install` runs `istar-audio-converter --install-menu ~/.local/bin`, which writes
  `~/.local/share/kio/servicemenus/istar-audio-converter.desktop` with the configured qualities.
- The RPM ships `/usr/share/kio/servicemenus/istar-audio-converter.desktop` with the **default** qualities
  (`--install-menu /usr/bin --menu-file FILE`), so a package never carries the qualities of the machine it was built on.
- After a save, `--configure` writes the menu again - into the user's own directory, also when the menu came from the
  package. KDE prefers a user's menu over a system one of the same name.

## Requirements

- KDE Plasma 6 with `kdialog` and a D-Bus session, and `notify-send`
- `ffmpeg` and `ffprobe` on the `PATH`

## Known limitations

- Embedded cover art is dropped (`-vn` removes the attached picture stream); the tags are kept.
- ffmpeg is started with `-y`. The tool checks that the output does not exist first, but a file that appears in
  between is overwritten. AV1 convert's `.partial` file and no-overwrite placement ([[AV1 convert|AV1-convert]] §6)
  is the model for closing that.
