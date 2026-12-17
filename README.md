# Z52 RTL — Mongolian, Face-Up, with Standing Digits

**A right-to-left presentation of written Mongolian, on the direction infrastructure the world's text engines already have.**

Chuck Namujila （朝克那木吉拉）, Zmongol · Singapore · 17 December 2026

![One text, two layouts: the same Mongolian passage as a horizontal RTL line and as vertical columns, with the digits standing upright in both](z52-rtl-two-layouts.png)

For thirty years, digital Mongolian has waited for the world's software to finish supporting vertical text. It never finished. So we stopped waiting.

Z52 RTL presents written Mongolian right-to-left, in the direction its ancestors ran, on the Arabic text infrastructure that every phone, browser and office suite already has. The same stored text shows two ways: as a horizontal line, or — turn it ninety degrees — as the traditional column. A printed book works the same way: print the line, turn the book, read the column.

Two laws govern it. **Face-Up**: every glyph keeps its face up, so the turn never turns a letter upside down — a design drawn into the author's RTL fonts years ago. **Standing Digits**: the numbers live in their own band, keep their order inside the line, and stand upright inside the column — 2026 over 50,000₮, correct in both layouts, by construction. Numbers were always where Mongolian text broke. Now they don't.

Underneath the layout sits the older Z52 property: written forms, stored once. In the abstract-letter model, the same word can be encoded many different ways — duplicates hiding in the data, breaking search and matching. In Z52, one written form has exactly one code. Identical text is identical data.

It is not a mock-up. The fonts exist (Ordos Tig and Tsagaan Tig), the macOS input method exists, and the conversion from Z52 is lossless — a 2,025-character passage converts character for character.

One honesty, stated plainly: today the letters live in the Arabic block — a borrowed house, used openly and temporarily, because its engines work. When Unicode grants this script its own block with these properties, we move house. The furniture moves with us — fonts, input method and every written text, by a single constant shift. Nothing is rebuilt; only the address changes.

The script turned once, eight centuries ago. The machines didn't follow. Now the text turns back — and the machines are already there.

## In this repository

- **[DESIGN.md](DESIGN.md)** — the full specification: the model, Face-Up, Standing Digits, the encoding table, the implementations, and the Unicode block proposal. Companion to SEW/26-150, *The Mongolian encoding model in production* (submitted 7 December 2026).
- **[demo.html](demo.html)** — the two-layout demo as a single self-contained page (fonts embedded): one text as a line and as columns, in both fonts. Live version: <https://zmongol.com/z52-rtl-demo.html>
- **[legacy-to-arabic-zone-mapping.md](legacy-to-arabic-zone-mapping.md)** — the 85-point mapping from legacy Z52 to the Arabic-zone mount.
- **[CALL-FOR-COLLABORATORS.md](CALL-FOR-COLLABORATORS.md)** — collaborators sought for the Todo (Oirat Clear Script) and Xibe extension tables.

## Links

- Announcement (English · 中文 · Монгол): <https://zmongol.com/z52-rtl.html>
- Design document (web): <https://zmongol.com/z52-rtl-design.html>
- Why Z52: <https://zmongol.com/why-z52.html>

## Contact

chuck.namujila@gmail.com · Facebook Page: **Zmongol** · WeChat: **ZcodeTech**
