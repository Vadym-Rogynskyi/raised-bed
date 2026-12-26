# Raised Bed

Plan a vegetable garden square by square, with spacing, good and bad neighbors, sowing dates and what you will actually harvest.

**Live site:** https://vadym-rogynskyi.github.io/raised-bed/

![Screenshot of Raised Bed](cover.jpg)

## What it does

- Square-foot grid with correct plants per square
- Companion and conflict checks between neighbors
- Sowing calendar from your last frost date
- Harvest estimate and water needs
- Beds from 3 × 3 to 4 × 10 feet

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
