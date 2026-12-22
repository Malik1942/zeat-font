# ZEAT

A stencil typeface drawn in code from the ZEAT wordmark by [Malik Zhang](https://www.malikzhang.com).
Every letter is cut the way the wordmark is cut. Free for personal and commercial use under the
SIL Open Font License 1.1.

**[Download ZEAT](https://github.com/Malik1942/zeat-font/releases/latest/download/ZEAT.zip)** (zip, 1.4 MB)

![ZEAT: the wordmark, the full character set, sizes and the rules every letter follows](specimens/zeat-specimen.png)

How it was drawn: [the ZEAT case study](https://www.malikzhang.com/work/zeat).

## What is inside

- `fonts/ttf/`: eight TrueType files for desktop apps (Figma, Adobe, Keynote).
  On a Mac, double-click a file and choose Install in Font Book.
- `fonts/web/`: the same eight as WOFF2, with `zeat.css` (@font-face).
- `tokens/zeat.tokens.json`: design tokens in the W3C design tokens format
  (font family, weights, italic angle, metrics, stems, cuts, the wordmark's
  color). `tokens/zeat-tokens.css` is the same as CSS variables.
- `specimens/`: the overview and the specimen, set in these files.

## Styles

| Style | CSS weight | Stem | Cut |
|---|---|---|---|
| Light, Light Italic | 300 | 200 | 40 |
| Book, Book Italic | 350 | 270 | 46 |
| Regular, Italic | 400 | 340 | 52 |
| Bold, Bold Italic | 700 | 410 | 63 |

Each style has 81 glyphs: A to Z, a to z, 0 to 9, . , : ; ! ? ' " - / ( ) &
and the curly quotes ‘ ’ “ ” (made from the comma), and is kerned. The space
also answers for the no-break space. The italics are 14 degree obliques. In Figma and other
apps, Light and Book show as their own families (ZEAT Light, ZEAT Book);
Regular, Italic, Bold and Bold Italic form the ZEAT family.

## Versions

- 1.0 (2026-12-21): curly quotes and the apostrophe, so smart quotes in
  Keynote, Word and Google Docs stay in ZEAT; the no-break space; the same
  line spacing on Mac, Windows and the web; underline and strikeout
  positions; listed with Latin fonts on Windows. Letters, figures and
  kerning are unchanged from 0.2.
- 0.2 (2026-12-21): first public files.

## Using it on the web

```css
@import 'fonts/web/zeat.css';
h1 { font-family: 'ZEAT', sans-serif; font-weight: 700; }
```

## License

Copyright 2026 Malik Zhang (https://www.malikzhang.com), with Reserved Font Name "ZEAT".

Licensed under the SIL Open Font License, Version 1.1 (`OFL.txt`). You may
use it in anything, including commercial work, and embed it in apps, PDFs
and websites. You may not sell the fonts by themselves. A modified version
must not use the name "ZEAT".
