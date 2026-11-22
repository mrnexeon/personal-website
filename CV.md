# Generating the CV PDF

The PDF (`media/files/Arkhipov_CV.pdf`) is a print of `cv.html`. Edit the CV in `cv.html`, then regenerate the PDF.

## Steps

1. From the repo root, run:

   ```sh
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --headless=new --disable-gpu --no-pdf-header-footer \
     --virtual-time-budget=5000 \
     --print-to-pdf=media/files/Arkhipov_CV.pdf \
     "file://$PWD/cv.html"
   ```

2. Open the PDF and check it: `open media/files/Arkhipov_CV.pdf`
3. Commit `cv.html` together with the new PDF.

## Without the terminal

Open `cv.html` in Chrome → Print (Cmd+P) → Destination "Save as PDF" → under "More settings" untick "Headers and footers" → save over `media/files/Arkhipov_CV.pdf`.

## Notes

- The print layout is controlled by the `@media print` block at the end of `style.css`. It hides the site header, navigation, footer and PDF download box, and keeps each CV entry on one page.
- The photo is `media/me.jpg`; its size is set by `img.cv-photo` in `style.css`.
