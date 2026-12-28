# Portfolio Marco Poggi

Live at https://marcopoggi.github.io/career/ (GitHub Pages, deployed from `main`).

## Structure

```
├── index.html            # The page: static HTML, inline CSS and JS, EN with an ES toggle
├── cv.html               # Printable CV (source of cv.pdf)
├── cv.pdf                # Rendered CV, parse-checked
├── llms.txt              # Plain-text profile for AI tools
├── sitemap.xml
├── favicon.svg, favicon-32.png, apple-touch-icon.png
└── img/                  # Portrait and link preview card
```

All the page text is in `index.html`; the Spanish copy sits next to each English line in `data-es`.
Keep `llms.txt` and the JSON-LD block in `index.html` in step with the CV by hand.

Rebuild the PDF after editing `cv.html`:

```bash
google-chrome --headless=new --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf=cv.pdf "file://$PWD/cv.html"
pdftotext cv.pdf - | less   # check order and content
```
