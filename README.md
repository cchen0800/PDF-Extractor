# PDF-Extractor

Batch PDF splitting, coordinate-based text extraction, and file organization utilities built with Python (`PyMuPDF` / `fitz` and `PyPDF2`).

## Problem it solved

Large multi-hundred-page PDF packets (e.g., rosters and timesheet bundles) often break naive text-order regex extraction because columns or headers extract out of order. This toolkit solves that in two ways:

1. **Visual coordinate calibration (`1Extract_Machine.ipynb`):**
   - Overlays a labeled coordinate grid (`draw_grid_on_pdf`) or bounding box (`draw_rectangle_on_pdf`) onto a sample page so you can pinpoint exact `(x1, y1, x2, y2)` regions.
   - Extracts text strictly within those bounding coordinates on every page, splits the packet into individual single-page PDFs named by the extracted identifier, exports metadata to CSV, and sorts output files into alphabetical folders.
2. **Regex extraction prototype (`AAAA_Extract_Machine.ipynb`):**
   - Earlier `PyPDF2` + regex iteration that parses identifiers from full-page text and logs pages with missing matches for manual review.

## Contents

- `1Extract_Machine.ipynb` — Coordinate-grid calibration, bounding-box text extraction, per-page PDF splitting, CSV export, and alphabetical folder organization (`PyMuPDF`).
- `AAAA_Extract_Machine.ipynb` — Regex-based page parsing and missing-match audit (`PyPDF2`).
- `requirements.txt` — Python dependencies.

## Setup

```bash
pip install -r requirements.txt
```
