# StitchMaker

A cross stitch pattern maker: turn any picture into a stitch chart matched to DMC thread, with a thread key, skein estimates, and PDF/PNG export. Everything runs in the browser; no server or build step.

## Files

- `index.html`: the whole app (thread colour data included)
- `apple-touch-icon.png`: home screen icon

## Put it on GitHub Pages

1. Create a new public repository (for example `stitchmaker`) and upload both files to the root.
2. In the repository, go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
3. After a minute the site is live at `https://<your-username>.github.io/stitchmaker/`.

## Add it to an iPhone home screen

Open the link in Safari, tap the Share button, then **Add to Home Screen**.

## Notes

- Settings, thread lists and swaps are saved in the browser on each device (localStorage).
- PDF export loads jsPDF from cdnjs on first use, so it needs an internet connection.
- Colour data: craft-color-codes by MakeBead (https://makebead.com/), CC BY 4.0.
