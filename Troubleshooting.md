# Troubleshooting

Work down the list; most problems are in the first three.

## "Page frame not found" / "timing track not found"

- The whole black frame must be in the scan, with some white around it. Rescan with a larger area.
- Remove strong shadows or dark backgrounds touching the frame (scanner lid open, book gutter).
- Check that the scan isn't heavily cropped or rotated by more than a few degrees.

## "Color (damaged)" or no header found

1. **Was it printed at 100 %?** "Fit to page" or a scaled PDF is the most common cause. Reprint from Inkhue's print panel with *Actual size*.
2. **Scan resolution**: use 1200 dpi (at least 900) in grayscale.
3. **Scanner processing**: turn off sharpening, descreen/moiré removal, auto-enhance and text modes.
4. **Printer**: use 600 dpi, highest quality, plain paper; switch off toner saving and photo enhancement.
5. **Print bigger**: larger prints repeat the color more often and tolerate more damage.

## The color comes back noisy

- Turn on **Neural refiner** in the app (it's on by default when the model is present).
- Laser prints give cleaner results than inkjet.

## Printing problems

- A shared printer shows "not responding": the computer sharing it may be asleep. Basic options are offered and the job can still be queued.
- The page "doesn't fit": choose larger paper, smaller margins, fewer pages per sheet, or a smaller print width.

## The app doesn't open

- **macOS**: System Settings → Privacy & Security → **Open Anyway** (once).
- **Windows**: SmartScreen → **More info → Run anyway**.
- **Linux**: install `libxcb-cursor0` and `libegl1` if Qt reports missing libraries.

Still stuck? Open a [bug report](https://github.com/TonyD365/Inkhue/issues/new/choose) with your system, Inkhue version and what the LCD said.
