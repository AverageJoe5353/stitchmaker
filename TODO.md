# StitchMaker to-do

## Import a pattern from a screenshot

Turn a screenshot of an existing cross stitch chart into a StitchMaker pattern, with each square of the chart becoming exactly one stitch.

- [x] **Pictures of stitched patterns:** done. The app detects the stitch spacing and offset and samples one colour per stitch ("Match its stitches")
- [ ] **Colour charts (first version):** coloured squares, with or without symbols
  - Detect the chart's grid lines (evenly spaced lines, bolder every 10)
  - Read the main colour in each square, ignoring the symbol, and match it to DMC threads
  - Show the detected grid as an overlay she can drag and stretch to line up exactly (fallback for cropped edges, row numbers, blurry zoom)
- [x] **Backstitch:** a backstitch layer with a drawing tool, and detection of thin lettering and lines in matched charts
- [ ] **Better backstitch detection:** strokes through the middle of squares (letter crossbars) and lines over stitched areas
- [ ] **Black-and-white symbol charts (later):** group squares with matching symbols, then tap each group to assign a thread from the pattern's key
- [ ] **Multi-page charts (later):** stitch several screenshots together
- Out of scope for now: photos of paper patterns (tilted and curved grids)
- Note: converting a bought pattern is fine for personal stitching; converted patterns shouldn't be shared on
