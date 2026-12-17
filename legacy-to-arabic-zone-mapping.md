# Legacy Z52 → Arabic-zone mapping (for the "Zmongol RTL" macOS IME)

Built 17 Dec 2026. Source of the legacy inventory: the Paiza engine
(`src/core/z52_tables.h` `kZ52Codes` / `kZ52Punctuations`,
`src/core/z52_punctuation.h`, `src/core/z52_to_menk.h` `IsZ52Text`) plus a
codepoint audit of `data/dictionary.txt` (497,797 rows: the Z52 column uses
51 of the 52 letters — U+186E is in the engine's alphabet but not in the
lexicon — and nothing else: no punctuation, no spaces inside words).

Target font: `Z52OrdosTigRTL-Demo.ttf` (family "Z52 Ordos Tig RTL Demo") —
the owner's Ordos Tig RTL glyphs, byte-identical, plus the digit band.

## Letters — 52, by canonical element order

Element #n (the order of `kZ52Codes`, identical to the element numbering in
`z52-horizontal-font/mapping.json`) → **U+0692 + n** (U+0693–U+06C6).

Verification (raster IoU, Tsagaan Tig glyph vs Ordos Arabic-zone glyph):
the legacy glyphs must be rotated 180° to face the Ordos attitude (the
owner drew the Arabic-zone attitude face-up, i.e. the legacy drawing
turned 180°). With that fixed transform, the mean diagonal IoU over all
52 letters peaks sharply at this alignment: **0.256 at shift 0 vs
0.18–0.20 at every other shift** and vs 0.19–0.22 for every other fixed
transform (identity / flips / 90° rotations) — reproducing the demo
verification (0.269 by the same statistic). Per-letter argmax is noisy
(the two fonts are different hands and the elements share components:
bowls, teeth, tails), so the mount is verified by the offset peak plus
the six letters of the word "Mongol", which also match by visible
components (e.g. U+186D bowl-on-bar → U+069A; U+1871 two-part dot+wedge
→ U+069E):

| # | Legacy | New | # | Legacy | New | # | Legacy | New | # | Legacy | New |
|---|--------|-----|---|--------|-----|---|--------|-----|---|--------|-----|
| 1 | U+1865 | U+0693 | 14 | U+1873 | U+06A0 | 27 | U+188E | U+06AD | 40 | U+189D | U+06BA |
| 2 | U+1866 | U+0694 | 15 | U+1874 | U+06A1 | 28 | U+188F | U+06AE | 41 | U+189E | U+06BB |
| 3 | U+1867 | U+0695 | 16 | U+1875 | U+06A2 | 29 | U+1890 | U+06AF | 42 | U+189F | U+06BC |
| 4 | U+1868 | U+0696 | 17 | U+1876 | U+06A3 | 30 | U+1891 | U+06B0 | 43 | U+18A0 | U+06BD |
| 5 | U+186A | U+0697 | 18 | U+1877 | U+06A4 | 31 | U+1893 | U+06B1 | 44 | U+18A1 | U+06BE |
| 6 | U+186B | U+0698 | 19 | U+1878 | U+06A5 | 32 | U+1894 | U+06B2 | 45 | U+18A2 | U+06BF |
| 7 | U+186C | U+0699 | 20 | U+1887 | U+06A6 | 33 | U+1896 | U+06B3 | 46 | U+18A3 | U+06C0 |
| 8 | U+186D | U+069A | 21 | U+1888 | U+06A7 | 34 | U+1897 | U+06B4 | 47 | U+18A4 | U+06C1 |
| 9 | U+186E | U+069B | 22 | U+1889 | U+06A8 | 35 | U+1898 | U+06B5 | 48 | U+18A5 | U+06C2 |
| 10 | U+186F | U+069C | 23 | U+188A | U+06A9 | 36 | U+1899 | U+06B6 | 49 | U+18A6 | U+06C3 |
| 11 | U+1870 | U+069D | 24 | U+188B | U+06AA | 37 | U+189A | U+06B7 | 50 | U+18A7 | U+06C4 |
| 12 | U+1871 | U+069E | 25 | U+188C | U+06AB | 38 | U+189B | U+06B8 | 51 | U+18A8 | U+06C5 |
| 13 | U+1872 | U+069F | 26 | U+188D | U+06AC | 39 | U+189C | U+06B9 | 52 | U+18AA | U+06C6 |

Check word: legacy U+188C U+186D U+186A U+188A U+1871 U+1871 U+186D U+1890
("Mongol") → U+06AB U+069A U+0697 U+06A9 U+069E U+069E U+069A U+06AF. ✓

## Signs — 33 slots, U+0672–U+0692, in the owner's mount order

The owner's Arabic-zone sign mount is a single ordered inventory: the
shared Mongolian marks first (in Mongolian-block order), then the
Tsagaan symbol slots, then the Z52 punctuation block in code order.
Every anchor pair is confirmed by glyph identity (raster IoU in the
identity attitude — the sign glyphs were drawn directly in horizontal
attitude, unlike the letters; for all six bracket pairs the straight
pairing beats the crossed pairing, e.g. parens 0.91 vs 0.11 combined):

### Mongolian marks (emitted by the `z52_punctuation.h` keys and accepted by `IsZ52Text`)

| Legacy | Sign | New | IoU |
|--------|------|-----|-----|
| U+1801 | ellipsis | U+0672 | 0.969 |
| U+1802 | comma | U+0673 | 0.385 |
| U+1803 | full stop | U+0674 | 0.404 |
| U+1804 | colon | U+0675 | 0.644 |
| U+1805 | four dots | U+0676 | 0.938 |
| U+1808 | Manchu comma | U+0677 | 0.979 |
| U+1809 | Manchu full stop | U+0678 | 0.910 |

(1802/1803 IoU is low only because the marks are a few pixels — one vs
two teardrops, confirmed by eye on the contact sheets: 0673 = single
slanted drop, 0674 = two drops side by side, 0675 = two drops stacked.)

### Symbol slots (Tsagaan U+184A–U+184E)

| Legacy | Sign | New | Note |
|--------|------|-----|------|
| U+184A | @ | U+0679 | drawn @ in the zone |
| U+184B | # | U+067A | |
| U+184C | $ | U+067B | Ordos's own $ drawing. The digit band at U+0024 carries Tsagaan's $ drawing instead (IoU 0.986 vs 0.339) — the zone slot is used here because the new encoding's signs live in the zone; flagged for the owner as the one judgment call. |
| U+184D | € | U+067C | glyph identical to Tsagaan's (IoU 1.000) |
| U+184E | ₮ tugrik | **U+20AE** | per the owner's digit-band design; the identical glyph also sits at U+067D (IoU 1.000 both) |

### Z52 punctuation block (kZ52Punctuations, U+184F–U+1863) → U+067E–U+0692, in code order

184F→067E (·, IoU 0.978) · 1850→067F (⁈) · 1851→0680 (⁉) · 1852→0681
(!, 0.701) · 1853→0682 (?) · 1854→0683 (;, 0.704) · 1855→0684 ( ( ) ·
1856→0685 ( ) ) · 1857→0686 (〈) · 1858→0687 (〉) · 1859→0688 (〔) ·
185A→0689 (〕) · 185B→068A (《) · 185C→068B (》) · 185D→068C (『) ·
185E→068D (』) · 185F→068E (comma, 0.965) · 1860→068F (×, 0.973) ·
1861→0690 (※, 0.947) · 1862→0691 (hyphen — the short bar) ·
1863→0692 (bar — the long bar).

## Digits, Latin, space

- Digits U+0030–U+0039: **unchanged** (the new font draws the digit band
  at ASCII). Latin letters and all other unlisted codepoints pass
  through unchanged (the converter is fail-safe, like the Menk/UTN57
  converters).

## Format characters — explicit fates

None of these can occur in the engine's Z52 output (the format keys do
not compose in Z52 modes, the MVS fixup is skipped in Z52 modes, and
`IsZ52Text` excludes them all); the rulings are defensive, for stray
user-dictionary or cloud text that reaches the converter:

| Codepoint | Fate | Why |
|-----------|------|-----|
| U+202F NNBSP | → U+0020 space | Its only job is word/suffix separation, which the space does in this encoding; the new font has no U+202F glyph. |
| U+180B–U+180D, U+180F (FVS 1–4) | drop | Variation selectors of the Unicode model. Z52 stores written forms and the Arabic-zone characters carry their own joining behaviour — there is nothing for an FVS to select. |
| U+180E MVS | drop | Same: a shaping control of the Unicode model, meaningless in the written-form Arabic-zone encoding. |
| U+180A NIRUGU | drop | Shaping control of the Unicode model; word-initial form is the Arabic engine's job. |
| U+1800 BIRGA | drop | A text-initial ornament of the vertical tradition; the owner's Arabic-zone sign inventory has no birga slot. (Not emittable in Z52 modes anyway: `*` is the ※ punctuation key there.) |
| U+1806, U+1807 | drop | Todo/Sibe marks; not Z52 (`IsZ52Text` excludes them), no counterpart. |
| U+200C ZWNJ, U+200D ZWJ | drop | Never produced by this engine in any mode; joining in the new encoding is a property of the Arabic-zone characters themselves. |
| U+0020 space | keep | The word separator in both encodings. |

## Not mapped (unreachable)

- U+18B1–U+18D0 (Todo-family extension elements) and U+1864: font-only
  inventory of the legacy fonts ("not in converter core 52" —
  `z52-horizontal-font/mapping.json`). The engine cannot emit them and
  the Ordos font has no extension band, so no target exists; the
  converter passes them through unchanged if they ever appear.
- Menk/UTN57 text (U+1820–U+18A9 letters etc.): not Z52 input; passes
  through unchanged, exactly as with the other output converters.

## Totals

85 codepoints mapped (52 letters + 7 marks + 5 symbols + 21
punctuation), 1 codepoint re-targeted (U+202F → space), 11 dropped
defensively, digits/Latin/space unchanged.
