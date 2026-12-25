# A Little Surprise for Shwet 🎁

A responsive, single-page birthday surprise experience built with plain HTML, CSS and JavaScript. No framework, package install or build step is required.

## Included moments

1. Interactive gift box opening
2. Hand-drawn heart and typewriter birthday note
3. Birthday cake with a clickable candle
4. Swipe-like Polaroid memory deck with editable placeholders
5. Three scratch-to-reveal birthday coupons
6. Animated balloons and canvas fireworks finale
7. Optional original chime melody generated in the browser (no external music file)

## Preview locally

Open `index.html` in a modern browser. For the most reliable local testing, run a small static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish on GitHub Pages

1. Create a new **public** GitHub repository, for example `birthday-surprise`.
2. Upload the contents of this folder to the repository root. Keep `index.html`, `styles.css`, `script.js` and `favicon.svg` at the root.
3. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, and save.

## Publish on Vercel

Import the GitHub repository into Vercel. Choose **Other** as the framework preset and leave build, output and install commands blank. Deploy.

## Personalise the experience

- Name: search for `Shwet` in `index.html` and change each occurrence.
- Letter: edit the `letterText` value near the top of `script.js`.
- Coupons: edit the three `.coupon-reward` blocks in `index.html`.
- Memory photos: replace each `.memory-photo` placeholder with an `<img>` element and add your own photos to an `assets/` folder. Use your own photos or images you have permission to use.
- Music: the sound toggle currently plays a gentle original chime melody generated with the browser's Web Audio API. It does not use a copyrighted song file.

## Notes

This is an original implementation inspired by the general idea of a multi-stage interactive birthday greeting. It does not copy the reference site's source code or assets.
