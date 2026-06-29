# Cat&rsquo;s Wordle

A cosy, phone-first Wordle. Guess five-letter words across four categories:

| Category | What the words are about |
| --- | --- |
| 🕯️ **Cosy** | books, tea, plants, cats, dogs, candles, blankets &amp; good vibes |
| 🚀 **Project Hail Mary** | Andy Weir &mdash; Grace, Rocky, the Blip-A, astrophage, space |
| 🍵 **A Psalm for the Wild-Built** | Becky Chambers &mdash; the tea monk, the robot, Panga, the wilds |
| 📖 **Boy Swallows Universe** | Trent Dalton &mdash; Eli, Tytus, Darra, Boggo Road, crime |

Each category has the same number of answers (24). Book categories use
characters, places, elements and themes &mdash; including proper nouns.

## Features

- Six guesses, real Wordle scoring (with correct duplicate-letter handling)
- Per-guess flower blooms and a full-screen flower finale on a win
- Light / dark (golden hour / dusk) sunset theme, remembered between visits
- Tracks found words per category, plus play stats and a shareable result grid
- Works offline once loaded; all progress is stored locally in the browser

## Play locally

It&rsquo;s a single static file &mdash; just open `index.html` in a browser, or:

```sh
npx http-server . -o
```

## Publishing on GitHub Pages

A workflow (`.github/workflows/pages.yml`) deploys the site on every push to
`main`. To turn it on once: **Settings &rarr; Pages &rarr; Build and deployment
&rarr; Source: GitHub Actions**. The game will then be served from the repo root.
