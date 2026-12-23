# PDF editor

An advanced PDF editor that runs in the browser. Files are processed on your own device and are never uploaded.

- **Watermark:** text or image, diagonal by default, with angle, size, opacity, colour, font, position, repeat and page range
- **Lock text:** saves every page as a picture so text cannot be selected, with quality and black and white options
- **Edit:** add and replace text, highlight, underline, strike out, draw, arrow, box, circle, cover, link, image
- **Find on every page:** highlight, black out or replace a phrase, or all emails, phone numbers and long numbers
- **Pages:** rotate, reorder, duplicate, delete, merge, split, crop, blank pages, page numbers and footers
- **Details:** title, author, subject, keywords, software, created and modified dates with time zone, location and GPS, your own fields, a check for hidden data, and remove everything
- **Animate:** page transitions, auto-advance, step-by-step reveals, and video export with a moving watermark
- **Protect:** AES-256 passwords, block copying, printing or changes, and a personal watermarked copy for each name on a list
- **Save as:** PDF, PNG, JPG, text or video

## Run it

Open `index.html` in a browser. There is no build step. It loads [@cantoo/pdf-lib](https://github.com/cantoo-scribe/pdf-lib), [PDF.js](https://mozilla.github.io/pdf.js/) and [JSZip](https://stuk.github.io/jszip/) from public CDNs, so it needs a connection.

GitHub Pages serves `main`, so every push updates the site.

## Limits

- With Lock text off, covered or replaced text is still in the file underneath.
- Locked text can still be read back by text-recognition (OCR) software.
- Page transitions play only in full-screen mode in Acrobat and a few other readers.
- Replacing text retypes a line on top. It does not reflow paragraphs.
- No text recognition for scans, form building or certified digital signatures.
