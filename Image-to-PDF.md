# Image to PDF

`image-to-pdf` turns images into a PDF from Dolphin's context menu (*Image To PDF*), one page per image, through
ImageMagick.

## Usage

| Menu entry | Command | Result |
| --- | --- | --- |
| Convert to PDF | `image-to-pdf single FILE` | `FILE`'s name with `.pdf`, next to the image |
| Convert all to single PDF | `image-to-pdf multi FILE...` | one PDF with every image in the order given, next to the first one |

`multi` asks for the name of the PDF in a [kurodlg](https://github.com/Istarlabs/kurodlg) form; the default is
`merged`. Cancelling the form creates nothing.

## Nothing is overwritten

When `<name>.pdf` exists, the next free one of `<name>.2.pdf` ... `<name>.99.pdf` is used; a dangling symbolic link
counts as taken. If all of them exist, nothing is written and the reason is shown. The PDF is written under a
temporary name and moved into place only once ImageMagick succeeded.

The outcome - the file that was created, or why nothing was - is reported by notification, in the session's
language.

## Requirements

- ImageMagick 7 (`magick`)
- kurodlg for the name dialog of `multi`
- `notify-send` for the report
