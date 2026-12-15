<div align="center">

🇬🇧 **English** | [🇮🇷 فارسی](README_FA.md)

# nomoreidea

**Source of [nomoreidea.ir](https://nomoreidea.ir) — the personal site and lab notebook of Mahbod BemaniCham**
Electrical Engineering (Control Systems) · Amirkabir University of Technology, Tehran

[![Live](https://img.shields.io/badge/live-nomoreidea.ir-3b82f6?style=for-the-badge)](https://nomoreidea.ir/)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=for-the-badge)](LICENSE)
[![Quality audit](https://img.shields.io/github/actions/workflow/status/Mahbodbe/nomoreidea/quality.yml?branch=main&label=quality%20audit&style=for-the-badge)](https://github.com/Mahbodbe/nomoreidea/actions/workflows/quality.yml)
[![Stack](https://img.shields.io/badge/stack-vanilla%20HTML%2FCSS%2FJS-181717?style=for-the-badge)](#tech-stack)

</div>

---

## What is this?

A hand-built, static, bilingual (EN / فارسی) portfolio. No framework, no bundler, no trackers, no stock photos, and no invented numbers: every project card comes from a real repository you can open.

The site is presented as a component datasheet for an imaginary part, the **MB-1384** (pinout, ratings, notes, lab log), instead of the usual "hero → three cards → CTA" template.

| View | Path | Description |
|---|---|---|
| Lab datasheet | [`/`](https://nomoreidea.ir/) · [`/lab/`](https://nomoreidea.ir/lab/) | The MB-1384 interactive datasheet and lab notebook |
| Workbench view | [`/classic/`](https://nomoreidea.ir/classic/) | Dark matte workbench with a live oscilloscope |
| Persian | `/fa/`, `/fa/lab/`, `/classic/fa/` | Full RTL mirror of every page |

## Features

- **Living project index.** The projects section is wired to GitHub. Push a repo and its card appears, summarized from the top of that repo's README.
- **Four themes.** Cobalt Night (default), Paper, CRT and Ember. Cycle with the `◑` button or `T`. The choice is validated and persisted, and `theme-color` / `color-scheme` are set before first paint to avoid a flash.
- **Fully bilingual.** English and Persian with real RTL layout (`L` or the language toggle).
- **Command palette.** `Ctrl+K` / `⌘K` jumps to sections, repos, theme and language.
- **Interactive terminal.** Press `~` for `ls`, `cat <repo>`, `stats`, `theme`, `goto`, and more.
- **Filter and sort.** `/` to search, topic chips, sort by pushed / stars / name.
- **Keyboard-first.** Shortcut map under `?`, scroll-spy navigation, reduced-motion respected.
- **Résumé download** (EN + FA PDFs in [`resume/`](resume/)).
- **Installable.** Web manifest, favicons, Open Graph image, `sitemap.xml`, `robots.txt`.

## How the project index stays fresh

1. **Nightly sync.** [`sync-projects.yml`](.github/workflows/sync-projects.yml) runs [`tools/sync_projects.py`](tools/sync_projects.py), which regenerates `data/projects.json` (repo list and README summaries) and commits it.
2. **Snapshot first.** The page renders from the committed snapshot, so it never shows an empty index, even if GitHub is unreachable or rate-limited.
3. **Lazy excerpts and cache.** Extra card text is fetched per visible card via `IntersectionObserver` and cached in `localStorage`.

Pin or hide repositories in [`content/site.json`](content/site.json).

## Tech stack

```
HTML5 · CSS3 (custom properties, OKLCH colour, Grid)
Vanilla ES2020 JavaScript — no framework, no build step at runtime, no trackers
Python 3 (stdlib) for content build + GitHub sync
GitHub Actions (nightly sync, quality audit) · GitHub Pages hosting
```

## Repository layout

```
nomoreidea/
├── content/                 # Source of truth for all copy
│   ├── en.json  fa.json     #   UI strings (EN / FA)
│   ├── projects.json        #   featured project pages
│   └── site.json            #   pinned / hidden repositories
├── src/template.html        # Page skeleton
├── tools/
│   ├── build.py             # content + template → generated pages
│   ├── sync_projects.py     # GitHub → data/projects.json
│   ├── audit.py             # headless-Chromium responsive + contrast audit
│   └── audit-ci.py          # CI variant
├── css/  tokens.css site.css
├── js/   app.js data.js i18n.en.js i18n.fa.js site-config.js
├── data/projects.json       # generated snapshot (auto-committed nightly)
├── images/  fonts/  icons/  resume/
├── index.html  lab/  classic/  fa/  404.html  sitemap.xml   # generated
└── .github/workflows/       # quality.yml · sync-projects.yml
```

> **Pages are generated.** Don't edit `index.html`, `fa/`, `lab/`, `classic/`, `projects/` or `sitemap.xml` by hand. Edit `content/*` or `src/template.html`, then rebuild.

## Develop locally

```bash
git clone https://github.com/Mahbodbe/nomoreidea.git
cd nomoreidea

python tools/sync_projects.py   # optional: refresh data/projects.json (uses the GitHub API)
python tools/build.py           # regenerate all pages

python -m http.server 8000      # then open http://127.0.0.1:8000
```

## Quality gate

[`tools/audit.py`](tools/audit.py) drives headless Chromium over the Chrome DevTools Protocol, loads each page at six widths (320 → 1920 px) and fails on:

- horizontal overflow at any viewport
- tap targets under 44 × 44 px
- clickable text wrapping onto two lines
- WCAG AA contrast failures on text nodes

```bash
pip install websockets
python tools/audit.py http://127.0.0.1:8000/index.html
```

The same check runs in CI on every push and pull request ([`quality.yml`](.github/workflows/quality.yml)).

## Design notes

- **Locked tokens.** Every colour and font comes from named custom properties in `css/tokens.css`; no stray hex values in `site.css`.
- **Honest copy.** No fabricated stats, and repo data comes from the GitHub API.
- **No faked chrome.** No fake browser bars, phone frames or IDE windows; screenshots are real, in `<figure>` elements.
- **Accessibility.** Visible focus rings, full keyboard navigation, reduced-motion support.

## License

[MIT](LICENSE). Reuse the design system if it's useful. A ⭐ is always appreciated.

<div align="center">

Built by **[Mahbod BemaniCham](https://github.com/Mahbodbe)** · Tehran · 2026
[nomoreidea.ir](https://nomoreidea.ir) · [LinkedIn](https://www.linkedin.com/in/mahbod-bemanicham-048b252ab) · [Telegram](https://t.me/Mb_Mb84) · [Email](mailto:mahbod2023@gmail.com)

</div>
