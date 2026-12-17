# Z52 RTL — Face-Up and Standing Digits

**A right-to-left presentation of written Mongolian, on the direction infrastructure the world's text engines already have.**

Chuck Namujila （朝克那木吉拉）, Zmongol
17 December 2026 — Version 1.0
Companion to SEW/26-150, *The Mongolian encoding model in production* (submitted 7 December 2026).

---

## 1. The problem

Traditional Mongolian is a cursive, joining script written in vertical columns. The digital text stack — Unicode shaping engines, browsers, office suites, phone keyboards — was built horizontal-first, and its vertical support was built for the square, non-joining scripts of East Asia. The result, three decades on:

- Mainstream applications cannot lay out a Mongolian column correctly; every serious Mongolian application ships its own private text engine.
- The Unicode Mongolian model stores abstract letters and computes written forms through variation selectors; implementations disagree, and text degrades as it moves between systems.
- Digits — left-to-right items inside the text — flip, reorder and scatter in vertical flow. Prices, dates and phone numbers, the most common hard content in real documents, are the first casualties.

The script's ancestors, the Sogdian and Old Uyghur line, ran horizontally, right-to-left, like Arabic. The vertical turn came later, under Chinese influence. Z52 RTL returns the written forms to the direction the world's engines finished building — and recovers the column with a quarter-turn.

## 2. The model

Z52 stores **written forms**: 52 element-level codes whose combinations are the letters as written, not abstract letters awaiting computation. Storage and presentation are separate. The same stored text has two presentations:

- **The RTL line** — the written forms laid out right-to-left, shaped by the Arabic text engine present in every operating system.
- **The column** — the same line rotated 90° counter-clockwise, the traditional vertical presentation.

Neither presentation is a conversion. The bytes never change; only the layout turns.

## 2.1 Canonical storage — one written form, one code

The abstract-letter model admits many encodings for one written word: positional variants and variation selectors let the same visible text be stored as different code sequences. In data management this is **code duplication** — the same content entered many ways — and it silently breaks the operations data depends on: search misses, deduplication fails, sorting and record matching disagree with what the eye sees.

Z52 stores written forms as combinations of its 52 element codes, and each written form has exactly one encoding. The mapping between Z52 and the Unicode Mongolian model is bijective under the disciplined model — 100% in both directions across the 496,174-entry lexicon. Identical text is identical data: search, dedupe, sort and match are exact operations, not approximations. For a script whose digital life is documents and records, this property is worth as much as the layout — and it belongs to the storage model, independent of which presentation displays the text.

Two laws govern the presentations. Both are properties of the design, not of any one renderer.

## 3. First law — Face-Up

*The glyph keeps its face up.*

Every letter is mounted in the attitude in which it stands in the column: rotated about its advance-cell centre so that it stands on the line's spine as on a bottom baseline. When the line turns into the column, no glyph is upside down and none needs re-drawing; the reader turns the page, or the page turns, and the text is already correct.

Face-Up is the author's long-standing design, drawn into his Ordos Tig RTL and Hara Tig RTL fonts years before this document: in those fonts the Mongolian forms sit on Arabic code points, in the face-up attitude, shaped by the Arabic engine. Z52 RTL generalises that mount into a complete, specified encoding.

## 4. Second law — Standing Digits

*Digits are not letters, and are not stored as letters.*

The failure of digits in Mongolian text was the remaining unsolved problem, and its solution, completed on 17 December 2026, is the second law. Digits live in **their own band**, outside the joining letter stream, with four properties:

1. **Own block.** Digits are not mounted in the letter block and inherit no letter behaviour.
2. **Number direction (Bidi class EN).** Inside a right-to-left line, a digit run keeps its internal order, exactly as numbers behave in Arabic text: 2026 reads 2026; 50,000 reads fifty thousand.
3. **Non-joining, fixed advance.** A digit never joins to the cursive words beside it, and every digit occupies the same advance, so figures register in a straight column.
4. **Upright alternates.** Each digit carries a pre-rotated alternate form. When the line turns into the column, the letters rotate and the digits **stand** — upright, stacked, in order, the comma centred in its interval between its neighbours.

Prices, dates and amounts — the content that broke first in every previous digital Mongolian system — are correct in both presentations by construction.

## 5. The encoding, as implemented today

The production mount places the written forms in the Arabic zone, whose characters carry the required direction and joining behaviour natively. **This mount is a temporary home, by design** — see §7.

| Inventory | Legacy Z52 | Arabic-zone mount |
|---|---|---|
| 52 letters, canonical element order #1–#52 | U+1865–U+18AA (per element table) | U+0693–U+06C6 (U+0692 + n) |
| 7 Mongolian marks (ellipsis, comma, full stop, colon, four dots, Manchu comma, Manchu full stop) | U+1801–U+1809 | U+0672–U+0678 |
| 4 symbols (@ # $ €) | U+184A–U+184D | U+0679–U+067C |
| Tugrik sign ₮ | U+184E | U+20AE (with the digit band) |
| 21 punctuation marks | U+184F–U+1863 | U+067E–U+0692 |
| Narrow no-break space (suffix separator) | U+202F | U+0020 |
| Digits, Latin | unchanged | the digit band, §4 |

85 code points are mapped; 11 shaping controls of the abstract-letter model (FVS 1–4, MVS, NIRUGU, BIRGA, Todo/Sibe marks, ZWNJ, ZWJ) have no counterpart and are dropped, because the written-form encoding has nothing for them to select. The mapping is **lossless for written text**: on a 2,025-character passage supplied by the author, conversion is 2,025 characters in, 2,025 out, zero unmapped, zero dropped.

**Guests.** Text is mixed in life. Chinese characters stand upright, one per row, in the column and inline in the line. Latin words turn the opposite way in the column, so they too read top-to-bottom. Neither requires special support beyond what the engines already do.

## 6. Working implementations (17 December 2026)

- **Fonts.** *Z52 Ordos Tig RTL Demo* and *Z52 Tsagaan Tig RTL Demo* — single fonts carrying the full Arabic-zone mount plus the digit band, the digits drawn to the letters' body band, with vertical metrics and upright digit alternates. The author's original Ordos glyphs are byte-identical in the mount.
- **Input method.** *Zmongol RTL* for macOS: the production Z52 engine internally, the Arabic-zone mapping applied at the commit boundary, candidates rendered in the bundled font. The committed text is ordinary text — it pastes into Word, browsers, chats and email intact, direction, joining and number order preserved.
- **Demonstration.** A public-style demo page showing one text in both layouts — the author's own passage as RTL lines and as columns — with digits, Chinese and Latin guests, in both fonts.

## 7. The Unicode proposal

The Arabic-zone mount is a working deployment, not the end state: text in it is, to a computer, Arabic.

> **A temporary home, stated plainly.** We are squatting in the Arabic block because its engines work, and we say so openly. The mount is interim by design. When Unicode grants the dedicated block, the encoding **moves house**: the private-use prototype already mirrors the proposed block slot-for-slot, so text migrates by one constant shift and fonts re-mount by table. Face-Up and Standing Digits do not change; only the address does. Nothing a user has written is rebuilt or lost.

The end state is a **dedicated block** whose characters carry these properties natively:

- **Proposed range:** U+1EA00–U+1EAFF (SMP, the RTL zone). A private-use prototype at U+F0000–U+F00FF already mirrors the proposed block slot-for-slot; migration is one constant shift.
- **Proposed block name:** *Z52 Mongolian* (script code `Zgmt`) — the one naming item still open at this version.
- **Letters:** Bidi class R/AL, dual-joining — the Face-Up mount of §3 as drawn forms.
- **Digits:** Bidi class EN, non-joining, fixed advance, with upright alternates specified — the Standing Digits design of §4, which is, to the author's knowledge, the first time a Mongolian encoding has specified digit behaviour as a designed property rather than an accident of the host system.
- **Evidence:** two production fonts, a shipping input method, a lossless mapping from the deployed Z52 corpus (496,174-entry lexicon), and continuous public use through the Zmongol application fleet.

## 8. Authorship

Z52, the Face-Up mount and the Standing Digits design are the work of **Chuck Namujila** of Singapore, creator of the Zmongol family of fonts, input methods and applications for traditional Mongolian script. This document is the dated public record of the design. Contact: chuck.namujila@gmail.com · zmongol.com
