# LO-CARB website 2027

The whole website is one self-contained file: `index.html` (fonts and images are embedded).

Pages are in-file views, opened with a hash:
- Home: `index.html`
- Our story `#story` · Certificates `#certificates`
- Solutions: `#ifrs` · `#carboncal` · `#issb` · `#carbonscout` · `#reporting`
- Portfolio `#portfolio` · Articles `#articles` · Article detail `#news`
- Contact `#contact-us`

`Main.dc.html` only redirects to `index.html` (kept so old links still work).

## Deploy on GitHub Pages
Upload `index.html`, `Main.dc.html` and this README to the root of the branch, then in Settings → Pages choose "Deploy from a branch" with `/ (root)`.
