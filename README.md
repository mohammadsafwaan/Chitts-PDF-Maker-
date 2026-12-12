# Chitts-PDF-Maker-
Chitt Maker is a browser-based tool that arranges PDF pages on large sheets for printing and cutting. Merge files, set the grid, choose single or double-sided printing, make collated copies, add page numbers and cut lines, then preview and download a print-ready PDF. Your files are never uploaded to a server. Made by Mohammad Safwaan. :)
# Chitt Maker (N-Up Imposer)

## About
Chitt Maker is a browser-based tool that arranges PDF pages on large sheets for printing and cutting. Merge files, set the grid, choose single or double-sided printing, make collated copies, add page numbers and cut lines, then preview and download a print-ready PDF. Your files are never uploaded to a server. Made by Mohammad Safwaan.

## Features
- Merge several PDFs into one job
- Sheet presets (SRA1, A0 to A3) or a custom size
- Custom grid and cell size, with automatic maximum fit
- Single-sided or double-sided, with long-edge or short-edge flip
- 1 to 100 collated copies, optionally packed into empty slots
- Optional page numbers, cut lines and safe scale (95% to 100%)
- Live sheet preview and print-ready PDF download

## How to use
1. Open `nup-imposer.html` in a modern browser.
2. Drop in your PDF files.
3. Choose the sheet size, grid, sides and number of copies.
4. Check each sheet in the preview.
5. Click **Download Print-Ready PDF**.
6. Print at **Actual size (100%)**. For double-sided jobs, match the printer's flip setting to the one you chose in the app.

## Default setup
SRA1 (640 × 900 mm), 3 × 3 grid of A4 pages (210 × 297 mm), double-sided, long-edge flip. The cell size changes to match the first page of your first PDF.

## Requirements
An internet connection is needed to load the page's libraries: Tailwind CSS, pdf-lib and pdf.js.

## Limitations
- Password-protected PDFs may not open.
- Form fields and annotations are not carried into the output.
- Print one test sheet and check front/back alignment before a full run.
