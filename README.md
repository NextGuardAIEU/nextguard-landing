# nextGuard landing page

The public marketing site for nextGuard at https://www.nextguardai.eu. It is plain static HTML: no build step, no JavaScript, no external fonts or trackers.

| Path | What it is |
|---|---|
| `index.html` | English page |
| `es/index.html` | Spanish page |
| `favicon.svg` | Logo tile used as the browser icon |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Hosting

GitHub Pages publishes the root of `main`. A merged change goes live within a few minutes. Changes reach `main` only through an approved pull request.

## Source

Both pages were exported from the claude.ai design canvas "nextGuard landing page" (artboards `Main.dc.html` and `Main-es.dc.html`). The page markup is unchanged from the canvas. The export added:

- standard `<head>` tags: viewport, description, favicon and `hreflang` links between the two languages;
- a link to the other language at the end of the footer links;
- one mobile CSS rule (narrower than 640px): a smaller heading and a rounded-rectangle header, because the canvas was only designed at 1440px wide.

From now on this repository is the source of truth. Edit the pages here, not in the canvas.

## Preview locally

```bash
python3 -m http.server 8790 --bind 127.0.0.1
```

Then open http://127.0.0.1:8790/ and http://127.0.0.1:8790/es/.

## Before launch

- Fill in the placeholders: `[Pilot terms: seats, duration, price]`, `[Company name]` and `[City]`, and their Spanish versions.
- Connect the early-access form. Its button does nothing yet, and no email address is sent anywhere.
- Align the two languages. The Spanish page differs from the English one in the problem statement, the network destinations card and the third example alert.

## Copy rules

- Claim only features the product has today. Mark unfinished ones as "In preview", "Coming soon" or "in development".
- No invented numbers, customer logos or testimonials. Label product mock-ups as illustrative.
- Keep "How it works" high level. Don't describe how the product is built.
- Privacy copy stays at: an EU-based company, and data stored and processed in the EU.
