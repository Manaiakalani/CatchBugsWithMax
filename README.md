<div align="center">
  <img src="docs/assets/logo.svg" alt="CatchBugsWithMax logo" width="96" />
  <h1>CatchBugsWithMax</h1>
  <p><strong>Drift through a lofi garden, hover to scoop up critters with your net, and keep those corporate Sev 1 bombs out of production.</strong></p>
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/Manaiakalani/CatchBugsWithMax" alt="MIT License" /></a>
    <a href="https://github.com/Manaiakalani/CatchBugsWithMax/actions/workflows/pages.yml"><img src="https://github.com/Manaiakalani/CatchBugsWithMax/actions/workflows/pages.yml/badge.svg" alt="Deploy GitHub Pages" /></a>
  </p>
  <img src="docs/assets/gameplay.webp" alt="CatchBugsWithMax gameplay" width="800" />
</div>

**Play:** [CatchBugsWithMax on GitHub Pages](https://manaiakalani.github.io/CatchBugsWithMax/) or open [`index.html`](index.html) in any modern browser. No build, no account, no `npm install`.

**How to play:** move your cursor to guide the net (🥅) · hover a bug to catch it · hover a bomb (💣) and the garden becomes a Sev 1 incident.

<img src="docs/assets/hero.png" alt="CatchBugsWithMax screenshot" width="800" />

## What / Why / Try it

| | |
| --- | --- |
| **What** | A cozy, zero-install bug catching game that lives in a single HTML page. Hover to catch. No clicks required. |
| **Why** | A tiny peaceful break: glassmorphism skies, fluttering emoji bugs, and work-life satire when a 💣 slips through the net. |
| **Try it** | [Play on GitHub Pages](https://manaiakalani.github.io/CatchBugsWithMax/) or open [`index.html`](index.html) in any modern browser. No build, no account, no `npm install`. |

The game is a static HTML5 page. The Pages workflow copies `index.html` and `script.js` into `_site/` and deploys it to GitHub Pages on pushes to `main` (and manual dispatch).

## How to Play

1. **Guide the net**: your cursor *is* the net.
2. **Hover bugs** to catch them. Commons are 1 point, rares are 5, and ultra-rares are 10.
3. **Avoid bombs** (💣) or the session ends with a dreaded Sev 1 IcM.
4. **Grab power-ups** if they drift by: 🥇 golden net (2× points for 10s), 🧲 magnet (better rare/ultra-rare odds for 15s), 🛡️ shield (blocks bombs for 12s).
5. **Open the hamburger menu** (top-right) for dark mode, stats, and the source link. Dark mode persists in `localStorage` and adds fireflies.

There is also a hidden **Konami mode**: enter `↑↑↓↓←→←→BA` for a 30-second rainbow sparkle state.

## Features

- **Hover-first controls**: move the mouse to steer the net; bugs and power-ups are caught on `mouseenter`, and bombs trigger a game-over screen with a restart button.
- **Rarity tiers and scoring**: common (🐛 🦗 🐜 🐞 🕷️), rare (🦋 🐝 🦂 🐢), and ultra-rare (🦄 🐲 🦚 🐳) bugs with different point values and spawn weights; magnet shifts the odds toward rare types.
- **Catch streaks and stats**: live score, current streak, and best streak tracking, with game stats (games played, total bugs, highest score, longest streak, rare/ultra-rare catches, play time) saved to `localStorage` under `catchingBugsStats`.
- **Dark mode**: toggles a `dark-mode` body class, saves the preference, and enables drifting fireflies after dusk.
- **Living garden**: procedurally placed trees and flowers, drifting clouds, falling leaves, sparkles, and a glassmorphism HUD.
- **Corporate humor**: one bomb ends the run with a mock Sev 1 incident alert and a restart button.
- **Pure web stack**: no frameworks, no dependencies, runs offline; all art is emoji and CSS.

## Technologies

- **HTML5**: single-page game shell with embedded CSS
- **CSS3**: animations, `backdrop-filter` glassmorphism, light/dark themes
- **JavaScript**: vanilla game loop, no libraries
- **Emojis** for the whole art set ✨

## Getting Started

Open `index.html` in any modern browser. That's the whole setup.

For a local server (optional):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or play the hosted copy at [https://manaiakalani.github.io/CatchBugsWithMax/](https://manaiakalani.github.io/CatchBugsWithMax/).

## Project Structure

```
/
├── index.html            # Game UI, embedded CSS, stats panel, flyout menu
├── script.js             # Game loop, spawning, power-ups, scoring, stats, menu
├── robots.txt            # Points crawlers at the sitemap
├── sitemap.xml           # Lists the game page on GitHub Pages
├── docs/assets/          # Logo, screenshots, and gameplay WebP
├── .github/workflows/
│   └── pages.yml         # Copies the site to _site and deploys Pages
├── LICENSE               # MIT License
└── README.md             # You are here
```

### How it works

`script.js` initializes on `window.load`: it loads saved stats, builds the tree/flower backdrop, registers `mousemove` and `keydown` listeners, and starts several timers for bugs (every 2.5s), bombs (60% chance every 4s), power-ups (30% chance every 10s), fireflies (3s in dark mode), and falling leaves (5s). A `requestAnimationFrame` loop updates power-up timers and statistics, while a one-second loop tracks play time. Each bug/power-up/bomb is a DOM element positioned in `#gameArea` with CSS animations; hover handlers update score, streak, effects, and power-up state.

## Testing and CI

There is no automated test suite or CI check job. The only workflow, [`.github/workflows/pages.yml`](.github/workflows/pages.yml), deploys the two runtime files to GitHub Pages on pushes to `main` and `workflow_dispatch`. To verify changes locally, open `index.html`, catch several bugs, collect each power-up, trigger a bomb, toggle dark mode, and check that stats persist after reload.

## Troubleshooting and limitations

- **Mouse or trackpad required**: the game listens to `mousemove` and `mouseenter`; touch devices do not have hover input, so the net will not follow a finger.
- **Stats panel toggle**: the visible stats panel has `id="stats-panel"`, while the toggle handler looks for `id="statistics"`; if the panel does not open, this mismatch is why. Saved statistics still accumulate in `localStorage`.
- **Bombs end the run quickly**: bombs have a 60% spawn chance every 4 seconds, and touching one ends the game after a short delay; use a shield or steer around them.
- **Restart reloads the page**: the game-over button calls `location.reload()`, which also clears in-memory score/streak (saved stats remain).
- **No sound**: the page has no audio.

---

## Contributing

Bug reports and pull requests are welcome — open an issue or fork and branch away. Keep it dependency-free and cozy.

## License

MIT. See [LICENSE](LICENSE).
