# PDF Color Inverter

Invert the colors of PDF files in your browser, so white-background documents become dark and easier to read.

**Live:** https://sujal-s-patil.github.io/invert-pdf-color/

## Why I built it

In college I read a lot of PDFs, almost all with white backgrounds, which strained my eyes. The sites I tried were slow, showed ads, increased file size or reduced quality. I wanted a fast tool that did one job well. I built it with AI assistance.

## Features

- Drag and drop, or click to select
- Processes multiple PDFs at once
- Files are processed in your browser and are never uploaded
- Pages are not rasterized: text stays selectable and sharp
- No ads, no sign-up

## Usage

1. Open the live site.
2. Drop one or more PDF files onto the box.
3. Click **Download** next to each result. `notes.pdf` is saved as `notes i.pdf`.

## How it works

For each page, the tool creates a new page with three layers:

1. A white rectangle, so transparent backgrounds invert correctly
2. The original page, embedded as vector content
3. A white rectangle using the `Difference` blend mode

`Difference` with white gives `1 - color` for each channel, so white becomes black and black becomes white.

## Tech stack

| Part | Used for |
|---|---|
| HTML and JavaScript (single page) | App logic |
| [pdf-lib](https://pdf-lib.js.org/) 1.17.1 | Reading and writing PDFs |
| [downloadjs](https://github.com/rndme/download) 1.4.7 | Saving files |
| Tailwind CSS (CDN) | Styling |
| Inter (Google Fonts) | Typography |
| GitHub Pages | Hosting |

## Run locally

```bash
git clone https://github.com/Sujal-s-patil/invert-pdf-color.git
cd invert-pdf-color
python3 -m http.server 8000
```

Open http://localhost:8000. An internet connection is needed because libraries load from CDNs.

## Known limitations

- Links, bookmarks, form fields and annotations are not carried over
- Page rotation is lost, so rotated pages may appear sideways
- Output can be larger than the input
- Images and photos are inverted too
- Password-protected PDFs are not supported
- Files that fail are skipped without an on-screen message
- Inversion relies on the PDF viewer supporting blend modes

## Privacy

PDF contents stay on your device. The site uses Google Analytics to collect visit statistics.
