# Print Studio

**A free, offline ID card crop and A4 print layout tool that runs in a single HTML file.**

Print Studio takes photos or PDFs of ID cards, lets you crop and straighten each card, cleans up the image, and arranges the cards on A4 pages ready for printing. No installation, no server, no account, no watermark. Open the file in your browser and start working. Your files never leave your computer.

---

## Features

### Input
- Upload **JPG, PNG and PDF** files, several at once
- **Drag and drop** support
- **Password-protected PDFs**: the tool asks for the password
- Every PDF page becomes its own card

### Crop and straighten
- **Four-corner manual crop**: drag the corner handles to match the card
- **Perspective correction**: skewed or tilted photos are straightened into a flat rectangle
- **Auto crop** (detects the card against a plain background), **Full image**, and **Rotate 90°**
- **Auto crop all** with one click

### Page layout
- **Front + Back mode**: two cards per row, up to 5 sets per A4 page
- **Single side mode**: automatic grid, as many cards per page as fit
- Card size presets: **ID / Aadhaar / PAN (85.6 × 54 mm)**, **PVC (86 × 54 mm)**, **Passport (35 × 45 mm)**, **A4 full page**, and **Custom** (any width and height in mm)
- Adjustable **margin** and **gap**
- **Multi-page** output with page navigation
- **A4 mirror** option for back-side or duplex printing
- Reorder cards with the up and down buttons, or delete a card

### Image adjustment (per card)
- Modes: **Original**, **Black & White**, **Magic B&W** (high contrast, makes text clearer)
- **Brightness**, **Contrast** and **Saturation** sliders
- **Apply to all** and **Reset**
- Optional **PVC border** with your own colour and thickness

### Export
- **Save JPG** at 300 DPI (2480 × 3508 px per A4 page)
- **Save PDF** (A4, one page per sheet)
- **Print** directly from the browser with exact A4 sizing and no margins

---

## Getting started

1. Download `PrintStudio.html`.
2. Open it in **Chrome**, **Edge** or **Firefox**.
3. Click **Files select karein** or drop your files in.
4. Click the scissors button on a card to crop it, then press **Done**.
5. Choose the card size and layout, adjust the image if needed.
6. Click **Save JPG**, **Save PDF** or **Print**.

For printing, set the printer scale to **100% / Actual size** and turn off "Fit to page" so the cards print at their real size.

---

## Requirements and limitations

- A modern desktop browser (Chrome, Edge or Firefox recommended). The brightness, contrast and saturation filters do not work in Safari.
- **Images work fully offline.** PDF import (`pdf.js`) and PDF export (`jsPDF`) are loaded from the cdnjs CDN, so they need an internet connection the first time. Without internet, you can still use **Print > Save as PDF** from the browser.
- Auto crop is a simple background-based detector, so you may need to nudge the corners on busy or coloured backgrounds.
- Very large PDFs or many high-resolution cards can use a lot of memory.

---

## Tech stack

- Plain **HTML, CSS and JavaScript** in a single file
- **Canvas API** for cropping, perspective warp (homography with bilinear sampling), filters and page rendering
- [pdf.js](https://mozilla.github.io/pdf.js/) for reading PDFs
- [jsPDF](https://github.com/parallax/jsPDF) for creating PDFs

## Privacy

Everything runs locally in your browser. No file is uploaded anywhere, and nothing is stored after you close the tab. The only network requests are for the two CDN scripts above.

## Responsible use

This is a layout and print utility. Use it only with documents that belong to you or that you are authorised to handle, and follow the laws and rules that apply to your documents in your country. The tool does not edit, alter or verify any identity information.

## Roadmap ideas

- Offline bundle of pdf.js and jsPDF
- Smarter auto crop
- Sharpen and warmth adjustments
- Desktop app (Electron or Python) with silent printing
- Save and load presets

## Contributing

Issues and pull requests are welcome. Please describe the problem or the change clearly and, for bugs, include your browser and version.

## License

MIT License. Add a `LICENSE` file to your repository.

---

## Hinglish me short guide

**Print Studio** ek free offline tool hai jisse ID card ki photo ya PDF ko crop karke A4 page par print layout banate hain. Bas `PrintStudio.html` ko Chrome me kholein, files daalein, cards crop karein, size aur layout chunein, aur JPG, PDF ya Print karein. Koi install, login ya watermark nahi hai, aur aapki files computer se bahar nahi jati.
