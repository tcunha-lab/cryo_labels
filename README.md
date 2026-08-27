# Cryo Label Maker

[Cunha Lab](https://tcunha-lab.github.io) · Department of Biology, Loyola University Chicago

A single-page browser tool that turns spreadsheet data into a print-ready PDF for
**Diversified Biotech Cryo-Babies / Tough-Spot label sheets** — default geometry targets
[**CMBO-1000**](https://www.divbio.com/labels/cryo-tags-tough-spots/laser-cryo-tags-tough-spots/laser-cryo-babies-and-tough-spot-set):
68 sets per 8.5″ × 11″ sheet, 4 across × 17 down, each 1.28″ × 0.50″ label paired with its own
0.375″ Tough-Spot immediately to its right.

### ▶ [Open the label builder](https://tcunha-lab.github.io/cryo_labels/)

Nothing to install or log into, and no data leaves your browser.

## Use it

1. **Load data** — paste cells straight from Google Sheets (include the header row), or upload a CSV.
2. **Map columns** — four lines to start, up to eight via **+ add line**; hover a line and click the
   × to drop it. Columns named like *extraction ID*, *institution*, *voucher*, *specimen suffix*,
   *species*, and *date* are detected and composed automatically; change any of them.
3. **Set the cap spot** — same pattern rules, and the same **+ add line** button.
4. **Test print, then print.** The two buttons produce **different files**:
   - **Test print — plain paper** is your labels *plus guide outlines* around every label and
     spot. It exists to be held against a real sheet at a window. **Never put it through a
     label sheet** — you would print those rectangles and circles onto your labels. The file is
     named `cryo-labels-TEST-PLAIN-PAPER-ONLY.pdf` and carries a warning across the top.
   - **PDF for labels** is the clean file, no outlines. That is the only one that meets a label sheet.

## Printing correctly

1. **Scaling.** Print at **100% / "Actual size"**, never "Fit to page" — a few percent is enough
   to walk the text off the labels by the bottom of the sheet. The tell is that *every* margin
   looks too large at once: scaling shrinks the page about its centre, whereas a geometry error
   shifts the grid in one direction only.

   **Printer apps for cell phones are a common culprit** — some scale to the printable area with no
   visible setting. In this lab the HP Smart app shrank the page; the same PDF printed correctly from
   the phone's own Files app once the printer was set up, and from a computer. Print a test first.
2. **Sheet geometry.** The defaults come from Diversified Biotech's own `CMBO_template.xls`
   (see *Where the numbers come from* below), but no template survives contact with a real
   printer untested. Before committing a real sheet:
   - Click **Test print — plain paper** and print it at 100% on plain paper.
   - Hold it against a real label sheet up to a window.
   - If it is off by a consistent amount *in one direction*, set **Shift right / Shift down** in
     millimetres (negatives move left and up) and repeat — the preview updates as you type. If
     instead every margin is too large, that is scaling, not offset — see above.
   - If the *spacing* drifts as you go down or across the sheet, that is not a printer offset and
     shifting will not fix it — the sheet geometry itself would be wrong. Open an issue, or edit
     `DEFAULT_GEOM` in a fork.

These are laser label sheets — use a laser printer, and feed by the manual/bypass tray if you have
one. Do not run a partly-used sheet through more than a couple of times.

## Resuming a partly-used sheet

Positions are numbered 1-68, left to right and top to bottom. The numbers appear in the
on-screen preview and in the gutter beside every position on the **test print** — keep one
printed test sheet by the printer, hold it against the partly-used label sheet, and read off
the first free number. Enter that in **Start at set #** and the run begins there, leaving the
used positions blank.

## Composing a line from several columns

Each label line is a small pattern: `{Column}` is replaced by that row's value, anything else is
printed literally. The rule that makes this work for real collection data is that **literal text
sitting between two fields is emitted only when both fields have a value.**

So a single pattern handles every combination without producing stray punctuation:

| Pattern | Institution | Voucher | Suffix | Result |
|---|---|---|---|---|
| `{Institution} {Voucher}{Suffix}` | FMNH | 327965 | .1 | `FMNH 327965.1` |
| " | *(empty)* | 327911 | *(empty)* | `327911` |

The leading space before `{Voucher}` disappears with the institution; the suffix appends with no
separator at all. The same holds for any glue you choose — `{Genus} {Species}`, `{Plate}-{Well}`,
`{Voucher} ({Collector})`. A field named in a pattern but missing from your data is flagged in
red under the line rather than silently printing nothing.

A line whose fields are all empty is skipped, and the label shrinks to the lines that remain.

## Features

- Paste from a spreadsheet or upload a CSV
- Columns detected automatically; species italicised
- Up to 8 label lines and 4 spot lines, sized to fit
- Start at any position to resume a partly-used sheet
- Plain-paper test print with guide outlines and set numbers
- Fixed, measured geometry — identical output on every machine

## Running it offline, or from your own copy

Download `MakeCryoLabels.html` on its own and double-click it — it is entirely self-contained and
works with no network connection at all.

To host your own copy, fork this repo and turn on **Settings → Pages → Deploy from branch →
main / root**. Your version goes live at `https://<user>.github.io/<repo>/` within a minute or two.
The one-line `index.html` redirects to `MakeCryoLabels.html`, which is what makes the short folder
URL work.

## Where the numbers come from

Geometry comes from Diversified Biotech's `CMBO_template.xls`, corrected against a ruler and a
printed sheet.

**Vertical:** row pitch **0.625″ (5/8) with 0.25″ margins**, not the 0.63″ published for the
5-across LCRY-1700. The template's own row heights are quantised by Excel and add up to 11.05″ —
taller than the paper — so do not use them directly.

**Horizontal:** set pitch **1.9100″**, label left edge **0.4905″**, spot centre **1.5900″** from
the label's left edge. Two caveats about the template here. Its 0.4701″ margin is the *cell*
origin, and the 1.28″ label sits centred in its 1.3209″ column, so the label itself starts half a
millimetre further right. And its column widths are pixel-quantised just as its rows are: taken
literally they give a 1.9237″ pitch, which de-quantises to 1.9167″ and measures 1.910″ on the
sheet with a ruler.

Both axes come out symmetric, which is the check that the reading is right.

## Adapting to another label format

Fork the repo and edit the `DEFAULT_GEOM` object near the top of the script in
`MakeCryoLabels.html` — label size, counts, margins, pitch, and the spot's centre offset from its
label, all in inches.

Diversified Biotech publishes dimensions and Word templates for its laser products at
<https://www.divbio.com/help> — read *Where the numbers come from* first, because their
spreadsheet templates do not survive arithmetic.

## Technical notes

`MakeCryoLabels.html` is fully self-contained: no CDN, no dependencies, no build step. It includes a
small PDF writer (~130 lines) that places text at exact coordinates using embedded Helvetica AFM
metrics, so line breaking and centring are computed from real glyph widths rather than estimated.
Output is a plain PDF 1.4 using the base-14 fonts (Helvetica in roman, bold, oblique and bold-oblique),
so it renders identically everywhere and embeds nothing.

Files in this repo:

| File | What it is |
|---|---|
| `MakeCryoLabels.html` | the whole tool |
| `index.html` | one-line redirect so the bare GitHub Pages URL works |
| `example-samples.csv` | sample data to try it with |
| `CALIBRATION-testprint.pdf` | a pre-made outlines sheet for first-time calibration |
| `LICENSE` | MIT licence |

MIT © 2026 Cunha Lab.
