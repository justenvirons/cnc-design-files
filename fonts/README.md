# Kindle Scribe handwriting → single-line font for Carbide Create

## What Carbide Create can and can't do

- Carbide Create only lists installed **outline** fonts (TTF/OTF). True
  single-line (open-stroke) fonts don't render in its Text tool, so a font
  file in the usual sense won't work there.
  ([Carbide 3D forum](https://community.carbide3d.com/t/single-line-font-in-cc/79016))
- Carbide Create **does** cut imported open vectors with a **Contour**
  toolpath set to **No Offset**. This is the standard workaround for
  Hershey and other single-stroke text.
  ([Engraving open contours](https://community.carbide3d.com/t/engraving-open-contours/29860))

So the pipeline turns your handwriting into a glyph library, then writes any
text you want as an **open-path SVG** to import into Carbide Create. It also
writes an SVG font for Inkscape's Hershey Text extension, in case you'd
rather type and lay out text in Inkscape.

## Files

| File | What it is |
|---|---|
| `scribe_font.qmd` | The whole pipeline in R inside a Quarto document |
| `scribe_font_template.pdf` | 2-page writing template sized for the Scribe (6.2 × 8.27 in, 3:4) |
| `example_output/` | Results from a synthetic test PDF, so you can see what to expect |

## Workflow

1. **Get the template onto the Scribe.** Send `scribe_font_template.pdf`
   with Send to Kindle and write directly on it with the pen. Write one
   character per box: sit it on the solid baseline, take capitals to the top
   line and lowercase to the dashed x-height line. Leave a clear gap between
   characters.
2. **Export it as PDF** with Share → email, or Google Drive / OneDrive on
   2025 models.
   - If the exported PDF is missing your writing (Amazon says some on-page
     markups stay on the device), use a Scribe **notebook** instead. Pick a
     lined or blank page and write the same rows in the same order: one row
     per line, gaps between characters, the rows shown in the template.
     The script doesn't need the template's boxes; it finds rows and
     characters from the ink alone.
3. **Run the script.**

   ```bash
   quarto render scribe_font.qmd -P scribe_pdf:my_alphabet.pdf
   ```

   Use `-P pdf_pages:[2,3]` if your writing is on other pages of the PDF.
   Required: R, the packages `xml2`, `pdftools`, `jsonlite` and `png`
   (installed automatically), and Poppler's `pdftocairo`
   (`brew install poppler` on Mac; it comes with `pdftools` on Windows).
4. **Check `output/segmentation_page*.png`.** Every red box should carry the
   right character label. If a row is off, see Troubleshooting.
5. **Make text for a job.** At the end of the document, or in the R console
   after a render:

   ```r
   text_to_svg("Smith Family\nEst. 2026", "output/text_sign.svg",
               glyphs, metrics, cap_mm = 25)
   ```

6. **In Carbide Create:** Import SVG, select the vectors, then add a Contour
   toolpath with **No Offset** and a V-bit or small end mill at a shallow
   depth. Don't use Join on them, because it closes open strokes with a
   straight line.

## What gets automated

- **Splitting glyphs:** Rows come from horizontal ink profiles and characters
  from vertical profiles. The expected count per row comes from the layout,
  so `i` dots and the two marks of `"` merge back into one character.
  Characters that touch are split at their thinnest point, with a warning.
- **Character assignment:** By position in the layout table at the top of
  the `.qmd`. Edit that table to change the character set, then render with
  `-P make_template:true` to regenerate the template.
- **Baseline:** The median bottom of the letters in each row that sit on the
  line. Descenders such as g, y and the comma are ignored.
- **Size:** Each row is rescaled so its capitals, ascenders and x-height
  letters match the whole-alphabet medians. Output units: cap height = 1.
- **Single-line strokes:** If the Scribe saved the pen as stroked vector
  paths, they are used as-is, keeping your stroke order. If it saved filled
  outlines or images, the ink is thinned to a 1-pixel skeleton, traced,
  de-spurred, smoothed, and joined across junctions to cut pen lifts.
  Dots become small circles so they engrave.

## Troubleshooting

- **Row or letter labels are shifted.** A character was skipped or two
  characters touch. Rewrite that row with clearer gaps, or edit `layout` to
  match what you wrote.
- **No ink found / gray pen.** Raise `ink_threshold`, for example
  `-P ink_threshold:0.6`. Template guides are light blue or gray, so stay
  below about 0.65.
- **Wobbly strokes.** In `extract_glyphs()`, raise the smoothing window
  (`smooth_line(xy, 3)`) or the simplification tolerance
  (`simplify_dp(xy, 1.0)`).

## Status

The pipeline was tested end to end on synthetic handwriting in both ink
formats (stroked vectors and filled outlines). It hasn't been run on a real
Scribe export yet. The first real export will show which ink format the
Scribe uses, and may need the threshold or smoothing tuned.
