# nextGuard landing page

The public marketing site for nextGuard, meant for nextguardai.eu. It is plain static HTML: no build step, no JavaScript, no external fonts or trackers.

| Path | Page |
|---|---|
| `index.html` | English |
| `es/index.html` | Spanish |
| `favicon.svg` | Logo tile used as the browser icon |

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
- Choose hosting and point DNS at it. `nextguardai.eu` has no DNS record yet, and `www.nextguardai.eu` currently points to the dashboard server.

## Copy rules

- Claim only features the product has today. Mark unfinished ones as "In preview", "Coming soon" or "in development".
- No invented numbers, customer logos or testimonials. Label product mock-ups as illustrative.
- Keep "How it works" high level. Don't describe the implementation (languages, hooks, telemetry pipeline, models or infrastructure).
- Privacy copy stays at: an EU-based company, and data stored and processed in the EU.
