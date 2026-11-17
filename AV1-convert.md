# AV1 convert

Right-click a video file in Dolphin, choose "Convert to AV1", and a small Rust tool analyzes the file with ffmpeg, picks sensible settings automatically (deinterlacing, cropping) and encodes with the GPU (NVENC AV1).

This page is the specification of `av1-convert`: what it detects, the thresholds, the ffmpeg command lines, the
safety rules and the measurements the thresholds come from. The code cites it by section, as `spec §N`.

## 1. Requirements

- Linux with KDE Plasma 6 and Dolphin
- An NVIDIA GPU with AV1 encoding in NVENC (RTX 40 series or newer) and its driver
- ffmpeg 8 with `av1_nvenc` (and `libopus` for `--audio opus`), and `ffprobe`
- [kurodlg](https://github.com/Istarlabs/kurodlg) for the progress window and the `--ask` form - optional, see §7
- Installed as `/usr/bin/av1-convert` by the RPM, or `~/.local/bin/av1-convert` by `rust.py install` (a Dolphin
  session does not reliably have `~/.cargo/bin` in its PATH)

The speeds quoted in §10 come from one desktop GPU and are only indicative.

## 2. Typical input

MKV files from DVDs (file names like `A1_t00.mkv`):
MPEG-2, 720x576, PAL 25 fps, SAR 64:45 (anamorphic 16:9), often flagged "interlaced, top field first" although the content is progressive. Often letterboxed (2.39:1 inside 16:9). Audio DTS 5.1 (768 kb/s) or AC3 5.1 (448 kb/s), chapters, sometimes subtitles. Other video files should also work.

## 3. CLI

```
av1-convert [OPTIONS] <FILE>...
  --analyze-only     print the plan (detected values + resulting ffmpeg command), do not encode
  --dry-run          alias of --analyze-only
  --cq <N>           NVENC constant quality, default 28
  --audio <MODE>     copy (default) or opus: transcode the audio to Opus at 256 kb/s
  --10bit            encode 10 bit (p010le) instead of 8
  --crop-anyway      crop although the file has subtitles; they then sit misplaced
  --audio-langs <L>  which audio tracks to keep: "deu,eng" (ISO 639-2) or "all" (default)
  --subtitle-langs <L>  "deu,eng", "all", "none", or "auto" (default): none once the audio is
                        down to one language, all otherwise
  --ask              pick the settings in a kurodlg form before starting
  --verbose          print raw ffmpeg commands and parsed values
  --notify           send desktop notifications (default on when stdout is not a TTY)
```

`--ask` shows one `kurodlg --form` window: a *Preset* combo, the quality as a number (1-63 - `av1_nvenc` takes `-cq` from 0 to 63, and 0 means "automatic"), and checkboxes for Opus and 10 bit. A preset is a template, not a decision: picking one fills in the three fields through `kurodlg --preset`, and they stay open to adjust. Changing a field moves the combo to whichever preset the fields now hold, or to *Custom*. The fields start from the settings the run already has - defaults, config file, flags - so the combo opens on the preset those amount to. Only the three fields are read back; the preset's name is not.

Cancel ends the run without converting and without an error. A form that does not come up - kurodlg missing, or too old for `--preset` - is an error, reported by notification, and nothing is converted. kurodlg exits 1 both on Cancel and when Qt's option parser meets an option it does not know; only the latter writes to stderr, and that is how the two are told apart.

| Preset | cq | audio | depth |
| --- | --- | --- | --- |
| DVD film | 28 | copy | 8 |
| Camera or noisy footage | 20 | copy | 8 |
| Archive | 20 | copy | 10 |
| Save space | 32 | Opus | 8 |

Until 2026/09/23 `--ask` walked kdialog's one-value dialogs - a radiolist of presets, then a combobox and a checklist behind "Custom settings" - because kdialog has **no form dialog**. The presets were born of that constraint and outlived it as templates.

`kurodlg --form` prints one `NAME=value` line per field (`cq=28`, `opus=off`) and exits 0; Cancel prints nothing and exits 1. The translated preset names and field labels travel inside kurodlg's `:`- and `|`-separated arguments, so no translation may contain either character.

- Multiple files (Dolphin passes `%F`) are processed **sequentially**.
- Exit code non-zero if any file failed; continue with the remaining files.

### 3.1 Config file

`$XDG_CONFIG_HOME/av1-convert/config.toml` (`~/.config/av1-convert/config.toml`), TOML, read with the `toml` crate into a serde struct. `AV1_CONVERT_CONFIG` overrides the path. **The keys are the long options without their dashes**, so the file and `--help` speak one vocabulary:

```toml
cq             = 28
audio          = "copy"      # or "opus"
audio-langs    = "deu"       # or "deu,eng", or "all"
subtitle-langs = "auto"      # or "all", "none", or "deu,eng"
10bit          = false
crop-anyway    = false
```

Order: an option typed on the command line beats the file, the file beats the built-in default. The `--ask` dialog is a typed answer and beats both.

TOML rather than the hand-parsed `config.txt` it replaced on 2026-09-23, for the reason ffprobe's output is read as JSON: a tested parser instead of one more that can be wrong, and typed values. **A file that does not parse is ignored as a whole** - a key the struct does not know (`deny_unknown_fields`, so `10-bit` is an error rather than a silent no-op), a value of the wrong kind (`cq = "plenty"`, `audio = "flac"`, a bare `deu` without quotes), or broken syntax. The run goes on with the built-in defaults, because a broken config must not stop a conversion, and the reason - `line 2: unknown field ...` - goes into the log and the progress window.

### 3.2 Audio track selection

`--audio-langs` keeps the tracks whose `language` tag matches, in the file's own order, as explicit `-map 0:a:<n>` arguments; `all` keeps everything as `-map 0:a?`. Two rules that are not obvious:

- **ISO 639-2 has two codes per language** and rips use both: the DVD of *Film D* tags German `ger`, the first Blu-ray tags it `deu`. A wish for one matches the other. The pairs are `deu/ger`, `fra/fre`, `nld/dut`, `ces/cze`, `isl/ice`, `ell/gre`, `zho/chi`, `ron/rum`, `slk/slo` — the ones that have actually turned up.
- **A wish that matches nothing keeps everything** and logs a warning. A file that comes out silent is worse than a file that comes out large, and "no German track" is a normal property of a disc, not an error.

### 3.3 Subtitle track selection

`--subtitle-langs` takes the same list, plus `none`, plus the default `auto`. **`auto` follows the audio**: once the audio is down to a single language the film is being kept in one language, and the disc's fifteen other subtitle tracks are not what it is being kept for. Two German audio tracks still count as one language; a selection that fell back to everything does not count as one, whatever the file happens to hold.

A subtitle wish that matches nothing keeps **none**, and unlike the audio that is harmless: subtitles are optional, silence is not.

This is also the one lever that gives the crop back. §4.2 rule 7 blocks cropping over the subtitles that are *kept*, so `auto` on a one-language rip drops them and the rectangle applies after all — measured on Blu-ray 1, where that is `1918:820:0:128`, a quarter of the frame.

## 4. Analysis stage

Get basic info with `ffprobe -v error -show_entries stream=...:format=duration -of json`: codec, width, height, sample_aspect_ratio, r_frame_rate, field_order, duration, stream counts.

JSON, not `-of default`, because the flat key=value output has no separator between streams - a parser of it has to guess where one ends, and `serde_json` removes the guess. What the shape costs instead is three surprises, all of them on the real files in §10:

```json
{
    "streams": [
        {
            "codec_name": "mpeg2video",
            "codec_type": "video",
            "width": 720,
            "height": 576,
            "sample_aspect_ratio": "64:45",
            "field_order": "tt",
            "r_frame_rate": "25/1",
            "tags": { "language": "eng" },
            "side_data_list": [ {} ]
        },
        {
            "codec_name": "ac3",
            "codec_type": "audio",
            "r_frame_rate": "0/0",
            "tags": { "language": "ger" }
        }
    ],
    "format": { "duration": "5471.800000" }
}
```

- `width` and `height` are numbers, but `duration` and `sample_aspect_ratio` are **strings**
- a stream that carries no metadata has no `tags` object at all, and a container with no duration reports `"N/A"` - both are `und` and `0.0`, not an error
- a video stream may carry a `language` tag of its own, which belongs to no audio track

ffprobe exits 0 having written nothing often enough that empty output must be an **error**, not an empty `MediaInfo`: a silent zero here would reach §6's post-encode check as "no streams, as expected".

Skip a file with a notice if it has no video stream or the video codec is already `av1`.

Sample positions: 5 to 6 points spread between 10 % and 90 % of the duration (avoid intro logos and credits). Always seek with `-ss <t>` **before** `-i`, and always pass `-nostdin -hide_banner`.

### 4.1 Interlace detection

Per sample point (about 1000 frames each):

```
ffmpeg -nostdin -hide_banner -ss <t> -i IN -vf idet -frames:v 1000 -an -f null -
```

ffmpeg writes to **stderr**. Parse the line containing `Multi frame detection:` (use the multi-frame line, not the single-frame line):

```
[Parsed_idet_0 @ 0x...] Multi frame detection: TFF:   105 BFF:    11 Progressive:  1859 Undetermined:    26
[Parsed_idet_0 @ 0x...] Repeated Fields: Neither:  1993 Top:     0 Bottom:     8
```

Sum TFF, BFF, Progressive over all samples.

- `interlaced_ratio = (TFF + BFF) / (TFF + BFF + Progressive)`
- `interlaced_ratio >= 0.30` -> deinterlace with `bwdif=mode=send_field:deint=interlaced`, one frame per field: 25i becomes 50p. Material that measures interlaced came off a sensor and carries 50 distinct fields a second; `send_frame` would throw half of that motion away. Film on a PAL DVD is not affected - it measures progressive and is not deinterlaced at all.
- otherwise -> **no** deinterlacing (the `field_order` flag from ffprobe is NOT trusted on its own)
- If no idet line could be parsed: assume progressive and log a warning.

Each ffmpeg run prints the idet summary **twice**: an all-zero block from the filter instance that never received a frame, then the real one. Summing both is harmless.

### 4.1.1 Telecine

`(RepeatedTop + RepeatedBottom) / frames >= 0.15` **and** a frame rate of 30000/1001 -> inverse telecine instead of deinterlacing. Repeated fields decide *before* the interlaced share, because telecined material reads as fully interlaced (measured: TFF 1001 of 1001 at 40 % repeats) and bwdif would halve its vertical resolution instead of rebuilding the original frames.

Repeated fields outside NTSC are not 3:2 pulldown; those fall back to the interlaced share and log a warning.

### 4.2 Crop detection

Per sample point (about 250 frames each), `limit=24` and `reset=0` as they come, but **`round=2`, not the default 16**:

```
ffmpeg -nostdin -hide_banner -ss <t> -i IN -vf cropdetect=round=2 -frames:v 250 -an -f null -
```

`round` is not cosmetic. cropdetect rounds the rectangle it reports to a multiple of it and takes the difference off the *picture*, so the default of 16 discards up to 15 rows and columns of image. Measured on *Film H*, whose picture occupies rows 76 to 499: `round=16` reports `720:416:0:80` and cuts four rows of film at each end, `round=2` reports `720:424:0:76`, which is exactly the picture. yuv420p needs even numbers, not multiples of 16, and the finer rounding costs no stability — see §10.2.

Parse `crop=W:H:X:Y` at the end of each cropdetect line. Ignore the first 10 outputs of each sample (detector still stabilizing). Then:

1. Count occurrences of each distinct crop rectangle over all samples.
2. **Rectangles within 4 px of each other on every edge are one rectangle.** cropdetect puts the edge of an MPEG-2 letterbox a pixel or two apart from sample to sample - ringing around the bar moves the first non-black row - and counted separately the vote splits over rectangles that are all the same bar. Measured on *Film E* (§10): one 2.39:1 letterbox arrived as `702:434:10:70` (36.8 %), `702:436:10:70` (35.1 %), `700:434:10:72` (17.4 %) and `702:432:10:70` (8.0 %), so no rectangle cleared rule 3 and 140 rows of black went into the encode. Together they are 97 %. The **largest** rectangle of the group is the one used, so the jitter is left on the picture rather than taken out of it.
3. Take the **most frequent** rectangle (mode), NOT the last line. Dark scenes produce wrong, too narrow rectangles (see reference data).
4. Accept only if the mode has a share of **>= 50 %** of all measurements; otherwise no crop plus a warning.
5. If the mode equals the full frame, or removes fewer than 8 lines/columns in total, no crop.
6. Width, height, x and y must all be even. Keep the SAR unchanged (crop does this automatically).
7. **A file that keeps subtitle streams is not cropped at all** - the ones that survive §3.3, not the ones the source happens to hold. DVD subtitles are bitmaps at absolute coordinates in the uncropped frame, and nothing carries that placement over: measured on *Film D* (`crop=688:432:18:72`), mpv squeezes the subtitle plane into the cropped picture so the line lands on top of the image, and ffmpeg's own renderer cuts it off entirely. The crop is an optimisation, the subtitles are content. Log why the crop was dropped.

   `--crop-anyway` overrides it for the case the rule is too blunt for, and warns instead: that same
   film's German track holds **nine** events, all between 6414 s and 6438 s, translating the closing
   text cards and nothing else (`DISPOSITION:default=1`, `forced=0`, so a player switches it on and
   then shows nothing for 106 minutes). Twenty-four seconds of misplaced credits against 28 % of the
   pixels over two hours is a trade only the person watching can make - which is why it is a flag and
   not a heuristic counting subtitle events.

## 5. Encode stage

Filter chain order: fields first, crop second (only the filters that are needed; no `-vf` at all if neither applies). The field filter is either the deinterlacer or the inverse telecine, never both:

```
bwdif=mode=send_field:deint=interlaced        interlaced: 25i -> 50p
fieldmatch,yadif=deint=interlaced,decimate    telecined (§4.1.1): 29.97i -> 23.976p
```

```
ffmpeg -nostdin -hide_banner -i IN \
  -vf "[<field filter>,][crop=W:H:X:Y]" \
  -map 0:v:0 -map 0:a? -map 0:s? -map_chapters 0 \
  -c:v av1_nvenc -preset p7 -tune hq -rc vbr -cq 28 -b:v 0 \
  [-pix_fmt p010le] \
  -c:a copy -c:s copy \
  -f matroska \
  -progress pipe:1 -nostats \
  OUT.av1.mkv.partial
```

`--audio opus` replaces `-c:a copy` with:

```
-c:a libopus -b:a 256k -af "aformat=channel_layouts=7.1|5.1|stereo|mono"
```

Notes:
- `-b:v 0` is required, otherwise a default bitrate limit interferes with `-cq`.
- `-f matroska` is required as well: ffmpeg picks the muxer from the extension, and the output is
  written as `.partial`, which it cannot guess ("Unable to choose an output format", exit 234).
- The `aformat` filter is not optional for Opus: DVD audio arrives as `5.1(side)` and libopus
  refuses it ("Invalid channel layout 5.1(side) for specified mapping family"). `-mapping_family 1`
  does not help; the layout itself has to be mapped.
- Subtitles are copied unchanged, chapters are preserved.
- The message "Reconfiguring filter graph because video parameters changed to yuv420p(tv, smpte170m)" appears on MKV files from DVDs and is harmless. Do not treat it as an error.
- Parse `-progress` output (`out_time_us=...`) against the duration to compute the percentage.

## 6. Output and safety

- Output next to the source: `<stem>.av1.mkv`. If it exists, use `<stem>.av1.2.mkv`, and so on. **Never** pass `-y`, never overwrite anything.
- Write to `<stem>.av1.mkv.partial` first, move it into place only after ffmpeg exited with 0. Remove the partial file on failure (and on Ctrl-C/SIGTERM if practical).
- That move must not be `rename(2)`: it replaces an existing file without a word, and a minute or more of encoding sits between picking the name and using it. `link(2)` (`fs::hard_link`) fails with "file exists" instead; the partial is removed afterwards. Same directory, so always the same filesystem.
- After the encode: check that the output duration equals the input duration within 1 s, and that the number of audio **and subtitle** streams matches. Otherwise mark the job as failed and keep the source.
- If the output is larger than the input: keep both, but warn.
- **Never delete or modify the source file.**

## 7. Feedback and logging

Launched from Dolphin there is no terminal:
- **One `kurodlg --progress` window for the whole selection**, opened before the first file is probed and driven over D-Bus whenever notifications are on. Every outcome - start, skip, done (`Film A: 4.27 GiB -> 1.23 GiB (-71 %)`), cancelled, failed - and every warning the analysis produced goes into its details area, which is expanded from the start. A warning is what explains an odd result afterwards, so it belongs where the result is.
- When the run is over the window **stays up** under a *Close* button (`setFinished()`), because what it collected is only worth collecting if it is still there to be read. The program exits; the dialog is a process of its own.
- `notify-send` (fallback: `kdialog --passivepopup`) **only when there is no window** - it could not be started, or the binary is missing. The interrupt handler notifies too: it runs on the signal thread, where the bus connection is out of reach.
- Log file: `~/.local/state/av1-convert/av1-convert.log` with the chosen plan, the full ffmpeg command line and, on failure, the last 30 lines of ffmpeg stderr.

**The log is English, the window is the session's language** (§7.1). The same outcome is therefore written twice: `notify::report` takes the logged line and the shown line side by side, and a warning carries both spellings as a `text::Message` from where it is produced.

`kurodlg --progress "label" 100` prints **two** fields on one line, the bus name and the object path: `net.kurokyuu.kurodlg-118245 /ProgressDialog`. The interface `net.kurokyuu.kurodlg.ProgressDialog` carries the properties `value`, `maximum`, `autoClose` and the methods `close()`, `setLabelText()`, `showCancelButton(bool)`, `wasCancelled()` - kdialog's interface member for member, plus `setHeader()`, `appendDetail()`, `setDetailsVisible()` and `setFinished()`, which kdialog has no equivalent for.

[`kurodlg`](https://github.com/Istarlabs/kurodlg) rather than `kdialog --progressbar` since 2026/09/21: kdialog's progress window is a `QProgressDialog`, which sizes itself and carries no details area. **It is not a hard dependency.** `progress_open` returns `None` when the binary is missing, and the conversion runs without a progress window rather than failing. The `--ask` form is kurodlg too (§3) and does need it; the passive popup fallback is the one thing left on kdialog.

Only `wasCancelled()` returning true counts as a cancel. A call that *fails* means the dialog is gone - closed, crashed, or a hiccup on the bus - and throwing away a running encode over that is how a working conversion gets lost. On a real cancel: kill ffmpeg, remove the partial, and stop with the rest of the selection unconverted.

### 7.1 Translation

The dialogs are translated with gettext, the same way kurodlg is:

- Every string the user reads is a **literal inside `gettext()`** (`ngettext()` where something is counted). `po/av1-convert.pot` is generated, `po/de/av1-convert.po` is the translation, and `python3 Scripts/rust.py install` compiles the `.mo` into `~/.local/share/locale/de/LC_MESSAGES/`.
- The domain is bound to `<the binary's prefix>/share/locale`, derived from `current_exe()` - the same reasoning that finds `kurodlg` next to the binary. A `cargo run` out of `target/` finds no catalogue and stays English.
- **The log file, the CLI output and `--analyze-only` stay English.** They are read next to the source and by `Scripts/logs.py`, and a log that changes language with the desktop cannot be grepped.
- Placeholders are `{name}`, filled by `text::fill` *after* the lookup: `format!` needs a literal, and German reorders the pieces.
- The technical plan line (`deinterlace, crop 704x448, cq 28, audio copied`) is **not** translated. It is the same string in the log and in the window, and its vocabulary is ffmpeg's.

`python3 Scripts/i18n.py update` after touching any string, `status` before committing - a fuzzy entry silently falls back to English.

## 8. KDE service menu

The menu is described in `dolphin/av1-convert.menu.toml` (devscripts' `servicemenu.py` has the definition format). `python3 Scripts/rust.py install` writes `~/.local/share/kio/servicemenus/av1-convert.desktop` from it, marks it executable and rebuilds the KDE cache; the RPM ships it as `/usr/share/kio/servicemenus/av1-convert.desktop` with `/usr/bin` in its `Exec` lines. No finished `.desktop` file is kept in the repository, so there is no second copy to fall out of step.

The file `rust.py install` writes follows this layout (KonqPopupMenu needs the KDE extension `X-KDE...`):

```ini
[Desktop Entry]
Type=Service
X-KDE-ServiceTypes=KonqPopupMenu/Plugin
MimeType=video/*;
Actions=convertToAv1;convertToAv1Custom;analyzeForAv1;separator1;editAv1Defaults;
X-KDE-Priority=TopLevel
X-KDE-Submenu=Video Converter
X-KDE-Submenu[de]=Video-Konverter

[Desktop Action convertToAv1]
Name=Convert to AV1
Name[de]=Zu AV1 konvertieren
Icon=video-x-generic
Exec=/home/USER/.local/bin/av1-convert --notify %F

[Desktop Action convertToAv1Custom]
Name=Convert to AV1 (custom settings)
Name[de]=Zu AV1 konvertieren (benutzerdefiniert)
Icon=configure
Exec=/home/USER/.local/bin/av1-convert --ask --notify %F

[Desktop Action analyzeForAv1]
Name=Show AV1 settings (analyze only)
Name[de]=AV1-Einstellungen anzeigen (nur Analyse)
Icon=dialog-information
Exec=konsole --hold -e /home/USER/.local/bin/av1-convert --analyze-only %F

[Desktop Action separator1]
Name=

[Desktop Action editAv1Defaults]
Name=Default settings…
Name[de]=Standardeinstellungen…
Icon=document-edit
Exec=/home/USER/.local/bin/av1-convert --configure
```

The last entry is `av1-convert --configure`: a `kurodlg --form` over the config file (§3.1) with every setting as a field, prefilled from the built-in defaults overlaid with the file. OK writes the whole file from a fixed template with the values chosen - through a `.partial` and a rename, so a missing file is simply created and a failed write leaves no half file - and Cancel leaves it alone. An emptied text field means the built-in default. Comments written into the file by hand do not survive a save. A file that is there but does not parse is reported and **not** overwritten. `--configure` takes no files, and the flag name is the one `istar-audio-converter` uses too.

It used to be a script outside the binary, so the form needed no second copy of the keys in the Rust code - and that was the flaw: every new setting had to be added in two languages and two places. The keys, their defaults and the template are in `defaults.rs` next to `config.rs`, and `defaults.rs` has a test that what it writes reads back as the same settings, so a key added to `Config` and forgotten in the template fails the tests instead of being dropped at the next save.

## 9. Suggested code structure

```
The repository is a Cargo workspace; `av1-convert` is the crate under `crates/`. Paths below are relative to `crates/av1-convert/`.

src/main.rs      CLI parsing, loop over files, exit code
src/config.rs    the settings config.toml may override (the serde struct and how it is applied)
src/defaults.rs  --configure: the form over config.toml, the template the file is written from
src/probe.rs     ffprobe call + JSON parser
src/analyze.rs   idet + cropdetect runs, parsers, decision logic
src/plan.rs      EncodePlan (filters, cq, output path) + ffmpeg argument builder
src/encode.rs    the video side of an encode: build the run, post-checks against the source
```

What is not about video lives in `crates/media-core`, which the other converters use as well:

```
src/app.rs       which tool is running: name, environment prefix, notification title and icon
src/config.rs    where config.toml is, reading it, the line number in a parse error, writing it whole
src/ffmpeg.rs    run ffmpeg, parse -progress, stderr tail, partial file handling, placing the result
src/notify.rs    the kurodlg progress window and form, notify-send / kdialog popup, log file
src/text.rs      gettext: bind the catalogue, fill {name} placeholders
```

The parsers (idet line, cropdetect line, ffprobe JSON) and the decision logic must be pure functions with unit tests, using the sample lines from this document.

## 10. Reference data for tests (real measurements)

**Film A** (DVD, PAL, 2.39:1 letterbox, 99 min)
- idet multi-frame, first 2000 frames: TFF 105, BFF 11, Progressive 1859, Undetermined 26 -> ratio about 6 % -> **no deinterlace**
- cropdetect, 500 frames at 2400 s: `crop=720:416:0:80` x392, `crop=672:416:44:82` x93 (dark scenes), rest scattered -> expected crop **720:416:0:80**
- Encode: 4.27 GiB -> about 1.23 GiB (video about 717 MiB, DTS about 536 MiB), 1 min 23 s at about 72x speed with av1_nvenc p7 / cq 28

**Film B** (PAL, 106 min, AC3 448 kb/s)
- idet multi-frame: TFF 0, BFF 9, Progressive 1988, Undetermined 4 -> **no deinterlace**
- cropdetect: `crop=720:576:0:0` x457, `crop=720:560:0:8` x21, `crop=704:560:8:8` x18 -> **no crop**

**Film C** (DVD, PAL, 86 min, AC3 5.1 448 kb/s, flagged `field_order=tt`)
- idet multi-frame over 5 x 1000 frames: TFF 0, BFF 0, Progressive 5004 -> ratio 0 % -> **no
  deinterlace**, although the file calls itself top field first. Each ffmpeg run prints the idet
  summary twice: an all-zero block from the filter instance that never saw a frame, then the real
  one. Summing both is harmless.
- cropdetect, 5 x 250 frames minus the warm-up: `crop=688:544:20:16` x925 of 1194 (77 %),
  `crop=640:480:72:78` x120, `crop=624:480:82:78` x76, rest scattered -> expected crop
  **688:544:20:16**
- Encode: 3.56 GiB -> 1.31 GiB (-63 %), 1 min 25 s at about 61x speed with av1_nvenc p7 / cq 28;
  19 chapters, the AC3 track and the duration (5189.80 s) come through unchanged.

- With `--audio opus --10bit`: 3.56 GiB -> 1.19 GiB (-67 %), same 1 min 25 s. The AC3 5.1 track
  becomes Opus 5.1 at about 254 kb/s.

**Camera recording** (camera recording on DVD-VR, PAL 4:3, SAR 16:15, 49 min, AC3 stereo, no subtitles)
- idet: TFF 4994, BFF 0, Progressive 11 -> 99.8 % -> **deinterlace**. The first genuinely
  interlaced source measured here, and the one that settles the bwdif mode: it came off a sensor,
  so its 50 fields a second are 50 distinct moments. Out at 50p.
- cropdetect: `crop=688:560:16:10` at 100 % - the black edge a DVD recorder leaves, not letterbox.
- Encode: 3.12 GiB -> 1.09 GiB (-65 %), 1 min 29 s at cq 28.
- The hand-made reference for this file was `ffmpeg -vf bwdif=mode=1 -c:v av1_nvenc -cq 20`,
  `mode=1` being `send_field`: 720x576 at 50 fps, 2.78 GiB. Same frame rate, and the size gap is
  cq 28 against cq 20 plus the crop.

**Film D** (DVD, PAL, 112 min, AC3 5.1, **DVD subtitles**)
- idet: TFF 14, BFF 0, Progressive 4984 -> 0.3 % -> no deinterlace.
- cropdetect: `crop=688:432:18:72` at 94 % - and **dropped again**, because the file has a subtitle
  stream (§4.2 rule 7).
- Encode with the crop still applied: 5.02 GiB -> 991 MiB (-81 %), 18 chapters and the subtitle
  stream carried over. That run is what the subtitle measurement above was taken from.

**Film E** (DVD, PAL, 102 min, DTS 5.1, one German subtitle stream, flagged
`field_order=bb`) - the file that settles the cluster tolerance
- idet over 5 x 1000 frames: TFF 0, BFF 0, Progressive 5005 -> 0 % -> **no deinterlace**, although
  the container calls itself bottom field first. The second file after Film C where the flag
  says interlaced and the content is not.
- cropdetect, 5 x 250 frames minus the warm-up, 1195 measurements: `crop=702:434:10:70` x440
  (36.8 %), `crop=702:436:10:70` x420 (35.1 %), `crop=700:434:10:72` x208 (17.4 %),
  `crop=702:432:10:70` x96 (8.0 %), `crop=692:434:10:72` x20, `crop=690:434:10:72` x11.
- **One 2.39:1 letterbox, reported four ways two pixels apart.** Counted exactly, the mode is 36.8 %
  and the crop is refused as "the sampled crop rectangles disagree"; the encode then carries 140
  rows of black, a quarter of the frame. Counted within CROP_CLUSTER_TOLERANCE they are 97 %, and
  the largest of them wins: expected crop **702:436:10:70**.
- The boundary is right, not merely agreed on: over 200 frames the two rows immediately above the
  cut average YAVG 16.9 at most, where video black is 16, and the two rows immediately inside reach
  63.
- Encode without the crop: 4.81 GiB -> 1.55 GiB (-68 %), 1 min 47 s.

**Film F** (DVD, PAL, 98 min, AC3, no subtitles, flagged `field_order=tt`) - the
control for the above
- idet: TFF 0, BFF 0, Progressive 4972 -> **no deinterlace**.
- cropdetect, 1195 measurements: `crop=716:436:2:70` x1183 (99.0 %), `crop=714:436:2:70` x12.
- The exact mode already clears CROP_MODE_SHARE here, so this is the case the clustering must
  **not** change - and does not: same rectangle either way, expected crop **716:436:2:70** at
  100 %. A tolerance that quietly widened a rectangle on a file that was already right would be
  worse than the bug it fixes.

**Film G** (DVD, PAL, 91 min, one AC3 `ger`, no subtitles, flagged
`field_order=tt`) - the ffprobe JSON sample in §4 is this file
- idet: TFF 0, BFF 0, Progressive 4426 -> **no deinterlace**. The third file after Film C and
  Film E where the container flag says interlaced and the content is not.
- cropdetect: `crop=702:556:8:12` at 100 %.
- Encode: 4.69 GiB -> 1.14 GiB (-76 %).
- Its **video** stream carries `TAG:language=eng` while its only audio track is `ger`. A stream
  language is not the file's language, and counting it as one would invent an audio track.
- The AV1 output of this run is flagged `field_order=tb`, although idet reads 500 of 501 frames
  progressive. Matroska carries an interlace flag that AV1 cannot express; it is cosmetic, and it is
  the reason §4.1 does not trust `field_order` on its own even when the file was written here.

### 10.3 Blu-ray, where the audio is the file

Three 1080p h264 files from Blu-rays, SAR 1:1, progressive at 24000/1001 — so no deinterlace, and the NTSC guard
keeps 23.976 fps away from the telecine branch:

| File | Size | Audio tracks | Subtitle tracks | cropdetect |
| --- | --- | --- | --- | --- |
| Blu-ray 1 | 33.31 GiB, 125 min | 5 | 8 | `1918:820:0:128` (2.35:1) |
| Blu-ray 2 | 36.01 GiB, 120 min | 15 | 41 | `1920:1036:0:22` |
| Blu-ray 3 | 31.37 GiB, 105 min | 12 | 30 | — |

All three carry PGS subtitles, so §4.2 rule 7 drops the crop.

One minute stream-copied out of each, at 50:00, to see what the file is actually made of:

| | Video | Audio | Audio tracks |
| --- | --- | --- | --- |
| Blu-ray 1 | 208 MiB/min | 72 MiB/min | 5 |
| Blu-ray 2 | 213 MiB/min | 90 MiB/min | 15 |

Extrapolated over the film that lands within 3 % of the real file size, so the sample is
representative. And it settles what matters for a Blu-ray:

| Blu-ray 1, 125 min | Video | Audio | Total | Against 33.3 GiB |
| --- | --- | --- | --- | --- |
| cq 28, audio copied | 4.4 GiB | 8.8 GiB | 13.2 GiB | -60 % |
| cq 28, `--audio-langs deu` | 4.4 GiB | 1.8 GiB | 6.2 GiB | -81 % |
| cq 28, `--audio opus` | 4.4 GiB | 1.1 GiB | 5.5 GiB | -84 % |

With every track copied, two thirds of the output is audio — the video encoder is working against
ballast it never touches. Thirteen of Blu-ray 2's fifteen tracks are languages most viewers never
play.

`av1_nvenc` at 1080p, one minute of Blu-ray 1 at 62:30, source 190.7 MiB (26 660 kb/s):

| cq | MiB/min | kb/s | Against the source |
| --- | --- | --- | --- |
| 20 | 94.7 | 13 243 | -50 % |
| 24 | 57.5 | 8 034 | -70 % |
| 28 | 35.6 | 4 974 | -81 % |
| 32 | 22.1 | 3 087 | -88 % |

About 12x real time at p7, so a two-hour film is roughly ten minutes of video encoding.

### 10.2 What cropdetect's rounding costs

Both settings over the same five sample points per file, warm-up dropped. The share is the winning
rectangle's part of all measurements — identical in every case, so the finer rounding does not split
the vote, and the offsets stay even:

| File | `round=16` | `round=2` | Picture lost to the default | Share |
| --- | --- | --- | --- | --- |
| Film H | `720:416:0:80` | `720:424:0:76` | 8 rows | 99.5 % both |
| Film C | `688:544:20:16` | `696:550:16:12` | 8 columns, 6 rows | 77 % both |
| Camera recording | `688:560:16:10` | `700:570:10:4` | 12 columns, 10 rows | 100 % both |

The true rectangle was confirmed independently of cropdetect by scaling each frame to one pixel wide
— every byte is then one row's average brightness — and reading off the first and last row above a
threshold. For Film H that is rows 76 and 499 at four of five sample points; the fifth is a dark
scene that starts at row 204, which is exactly why the decision takes the most frequent rectangle
and not the last one.

### 10.1 Field handling, measured on generated sources

ffmpeg builds all three; 1000 frames of idet each, and they are what the telecine decision is tested
against:

| Source | `r_frame_rate` | Multi frame | Repeated fields | Expected |
| --- | --- | --- | --- | --- |
| `testsrc2 -vf telecine` (24p pulled down) | 30000/1001 | TFF 1001, Prog 0 | Top 200, Bottom 200 (40 %) | **inverse telecine** |
| `testsrc2 -vf interlace=scan=tff` | 25/1 | TFF 1001, Prog 0 | none | **bwdif** |
| `testsrc2` at 30000/1001, progressive | 30000/1001 | TFF 403, BFF 418, Prog 180 | none | bwdif |

The third row is the warning in this table, not the rule: idet reads a *synthetic* moving pattern as
82 % interlaced although it is progressive. On film material the share stays near zero (the three
rips above), which is why the interlaced share may decide by itself but a generated clip must never
be used to calibrate its threshold. The repeated-field count separates telecine from plain
interlacing cleanly in all three: 40 % against 0 %.

Result of the real run: 29.97i telecined in, 23.976p out, duration 60.019 s against 60.000 s in - so
the 1 s check of §6 holds across an inverse telecine.

Extra tests to do with real files: a genuinely telecined NTSC *film* (the generated clip only covers
the pulldown pattern), a file that is already AV1 (expect skip - done, it skips), and a file name
with spaces and umlauts.

## 11. Still open (ideas)

- CQ tuning per resolution (only SD 576p at cq 28 has been validated so far)
- Multiple menu entries with different quality presets
- Opus for stereo at a lower bitrate than 5.1 gets; one rate for every layout is a compromise
