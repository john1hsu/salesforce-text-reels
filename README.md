# Salesforce Text Reels

A text-only reel reader for articles from [salesforce-knowledge-graph](https://github.com/john1hsu/salesforce-knowledge-graph).

**Live app:** https://john1hsu.github.io/salesforce-text-reels/

## How it works

- Picks a random article from the knowledge graph and shows it a few sentences at a time.
- Each piece stays on screen long enough to read at your chosen speed, then the next one appears on its own.
- **Reading speed:** tap the `wpm` button at the bottom to cycle 150–500 words per minute, or use the Up and Down arrow keys. Your choice is saved in your browser.
- When an article ends, a new random article starts.
- **Tap the screen or press Space** to skip to a new random article.
- Articles you have already seen are skipped until you have seen them all (remembered in your browser only).
- Works on a computer or a phone.

## Data

The app reads `graph/index.json` and the article Markdown files straight from the knowledge graph repo, so new articles show up with no build step. Footnote markers, the Sources list and the Connections section are left out; tables are shown one row at a time.

## Settings

Change these defaults at the top of the script in `index.html`:

| Setting | Default | What it does |
|---|---|---|
| `SPEEDS` | 150–500 | Speeds the wpm button cycles through |
| `DEFAULT_WPM` | 250 | Starting speed before you pick one |
| `MIN_MS` | 2500 | Shortest time a piece stays on screen (ms) |
| `MAX_WORDS` | 28 | Target number of words per piece |

## Hosting

Plain static site (one `index.html`), served by GitHub Pages from the `main` branch.
