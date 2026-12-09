# Changelog

## v2.0 (9 Dec 2026)
- **Hybrid margin: v1.7's letters with a slightly wider gap.** v1.7 (one «س» per side for Arabic, "SS" x 0.8 for English) was the closest to the editor's own typesetting but a little large; v1.9 ("AA") a little small. v2.0 keeps v1.7's letters with a 25% wider gap: `arMarginLetters` 1.25 (Hayah: 0.87 em per side; v1.7 0.70 em, v1.9 1.04 em) and `ssScale` 1.0 for English.
- Measured on the same 3 pages and 38 texts (Damn Reincarnation 87): text height 0.95x of v1.7 (0.92x-1.00x; v1.9 was 0.88x), same centres (0.5 px), 36 of 36 fitted, no crash.
- Keeps every v1.8 / v1.9 fix. `marginText: 'AA'` switches back to the v1.9 rule.

## v1.9 (9 Dec 2026)
- **Fix:** a joined bubble whose lobe map had fewer lobes than labels crashed the whole page ("Cannot read properties of undefined (reading 'peak')") and left every text unfitted. Missing lobes now count as peak 1, and one failing bubble is logged and skipped instead of stopping the page. On 4 HellLogin pages: 0 -> 53 texts fitted.

## v1.8 (9 Dec 2026)
- Margin letters are a setting: `marginText` / `marginScale` ("AA" = the width of "AA" at the text's own font and size, both languages). Every measured width is written to the log.

## v1.7 (20 Nov 2026)
- Arabic margin counted in «س» letters: `arMarginLetters` (1 = the width of one «س» at the text's own size). v1.6 used «سس» x 0.8.

## v1.6 (14 Nov 2026)
- **Centring first.** v1.5 could slide a text off the bubble's centre to fit a slightly bigger size (seen on a joined bubble: 22 px above centre). Now BubbleFit keeps the largest size that fits exactly on the centre, giving up to 12% of size for it (`centreGive`, 0 = old behaviour). Same bubble: 22 px off → 4 px off, size 57 → 56 px. On two test pages 23 texts were re-centred, most losing 0–2 px.

## v1.5 (14 Nov 2026)
- **Reader's view:** text that is too big or too small looks wrong to the reader. On one page the same font now keeps one size: the median of the page, within ±5% (`pageBand`). Measured on Grimoire 12 page 05: Hayah sizes went from 0.84–1.54× to 0.84–1.05× of the median; size vs the editor's own finished pages 0.99× and 0.91×.
- Big bubbles get the page size with more air instead of huge text. A bubble too small for the page size keeps the SS margin (the text is never squeezed) and the log says "shorten the lines or add tatweel".

## v1.4 (14 Nov 2026)
- SS margin calibrated on real finished pages: the editor's side gap is about 1.1 em, while "سس" in Hayah measures 1.39 em, so the imagined letters count at 80% (`ssScale`). Top/bottom gap 15% of it (`ssVert`, was 50%).

## v1.3 (14 Nov 2026)
- **SS / سس rule:** the margin right and left of every line is the width of "SS" (English) or "سس" (Arabic) in the text's own font and size. BubbleFit measures it in Photoshop with a temporary text layer, then lets the text grow until those imagined letters reach the bubble edge, never touching it. Top and bottom gap: half of that width (`ssVert`).
- **Works with any active tool** (Magic Wand, Marquee, brushes...): it switches to the Move tool while it runs, then gives your tool and your layer selection back.

## v1.2 (13 Nov 2026)
- Keeps each text in the lobe it already sits in (joined bubbles, no RTL swap).
- Centres on the real ink: tatweel, hand-shaped lines and the text box size don't matter. Tashkeel above the first line or below the last line is ignored.

## v1.0
- First version: fits TypeR text into speech bubbles (Arabic + English), one Ctrl+Z undoes it.
