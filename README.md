# ZEAT

A stencil typeface drawn in code from the ZEAT wordmark by [Malik Zhang](https://www.malikzhang.com).
Every letter is cut the way the wordmark is cut. Free for personal and commercial use under the
SIL Open Font License 1.1.

**[Download ZEAT](https://github.com/Malik1942/zeat-font/releases/latest/download/ZEAT.zip)** (zip, 3.2 MB)

![ZEAT: the wordmark, the capitals, lowercase, figures and marks, sizes and the rules every letter follows](specimens/zeat-specimen.png)

Every letter with a mark and every symbol: [letters](specimens/zeat-letters.png),
[symbols](specimens/zeat-symbols.png). Fractions and superiors: [features](specimens/zeat-features.png).

How it was drawn: [the ZEAT case study](https://www.malikzhang.com/work/zeat).

## What is inside

- `fonts/ttf/`: eight TrueType files for desktop apps (Figma, Adobe, Keynote).
  On a Mac, double-click a file and choose Install in Font Book.
- `fonts/web/`: the same eight as WOFF2, with `zeat.css` (@font-face).
- `tokens/zeat.tokens.json`: design tokens in the W3C design tokens format
  (font family, weights, italic angle, metrics, stems, cuts, the wordmark's
  color). `tokens/zeat-tokens.css` is the same as CSS variables.
- `specimens/`: the overview and the specimen, set in these files, the
  letters with marks and the symbols (`zeat-letters.png`, `zeat-symbols.png`),
  and the fractions and superiors (`zeat-features.png`).

## Styles

| Style | CSS weight | Stem | Cut |
|---|---|---|---|
| Light, Light Italic | 300 | 200 | 40 |
| Book, Book Italic | 350 | 270 | 46 |
| Regular, Italic | 400 | 340 | 52 |
| Bold, Bold Italic | 700 | 410 | 63 |

Each style has 376 glyphs and is kerned: A to Z and a to z with the letters
of Western, Central and Eastern European languages (Latin-1, Latin Extended-A,
and the Romanian Ș ș Ț ț), figures, punctuation, the curly quotes (made from
the comma), currency and math symbols, and arrows. Letters with marks kern as
their base letter; where a mark would run into the letter next to it, that
pair is opened. The space also answers for the no-break space, and the hyphen
for the soft hyphen. The italics are 14 degree obliques. In Figma and other
apps, Light and Book show as their own families (ZEAT Light, ZEAT Book);
Regular, Italic, Bold and Bold Italic form the ZEAT family.

Two OpenType features: `frac` sets a typed fraction such as 1/2 as the drawn
½ (a date such as 12/21/2026 stays as typed), and `sups` sets figures as
superiors (⁰ to ⁹ are also characters of their own). On the web:
`font-variant-numeric: diagonal-fractions` and `font-feature-settings: "sups"`.

## Versions

- 1.3 (2026-12-21): two OpenType features. `frac` sets a typed fraction such
  as 1/2 exactly as the drawn ½, and leaves dates such as 12/21/2026 as
  typed; `sups` sets figures as superiors. The superiors 0 and 4 to 9 are new
  characters (⁰ ⁴ ⁵ ⁶ ⁷ ⁸ ⁹): 376 glyphs per style, up from 359. No glyph
  of 1.2 changed.
- 1.2 (2026-12-21): in Bold the hyphen, dashes, minus, period, brackets,
  quotes and the other free strokes now grow with the weight, as they thin
  in Light: the hyphen is as thick as the letters' bars in every weight.
  Only Bold and Bold Italic change; Light, Book and Regular are as in 1.1.
- 1.1 (2026-12-21): 359 glyphs per style, up from 81. The letters of
  Western, Central and Eastern European languages (Latin-1, Latin
  Extended-A, Romanian Ș ș Ț ț) with marks drawn for each weight; the rest
  of ASCII; currency, math and typographic symbols, arrows, small figures
  and fractions. The 1.0 letters and their kerning are unchanged; the line
  spacing is unchanged.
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
