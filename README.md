# PDF editor

A PDF editor that runs in the browser. Files are processed on your own device and are never uploaded.

- Watermark: text or image, diagonal by default, with angle, size, opacity, colour, font, position, repeat and page range
- Lock text: saves every page as a picture so text cannot be selected, with quality and black and white options
- Edit: add text, replace text, highlight, draw, box, cover, add image
- Pages: rotate, reorder, duplicate, delete, merge, split, insert blank

## Run it

Open `index.html` in a browser. There is no build step. It loads [pdf-lib](https://pdf-lib.js.org) and [PDF.js](https://mozilla.github.io/pdf.js/) from cdnjs, so it needs a connection.

## Put it online

In the repository: Settings, Pages, deploy from branch `main`, folder `/ (root)`.

## Limits

- Password-protected or restricted PDFs must be unlocked first.
- With Lock text off, covered or replaced text is still in the file underneath.
- Locked text can still be read back by text-recognition (OCR) software.
