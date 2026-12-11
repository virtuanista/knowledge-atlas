<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

<a href="https://virtuanista.github.io/knowledge-atlas/">
  <img src="docs/hero.webp" width="100%" alt="Knowledge Atlas: the OSINT graph with 3,500 sources, 21 clusters and 100 subclusters">
</a>

<h1 align="center">Knowledge Atlas</h1>

<p align="center">Six fractal graphs with 5,958 sources, on a single website.</p>

<p align="center">
  <a href="https://virtuanista.github.io/knowledge-atlas/"><img src="https://img.shields.io/badge/demo-live-2ea44f?style=flat-square" alt="Live demo"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Python-scripts-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-Canvas%202D-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript, Canvas 2D">
</p>

## What it is

Six fractal graphs with 5,958 sources, on a single website. It opens with **OSINT** and a selector switches graphs: clusters → subclusters → points, with previews as you zoom in.

**Demo:** https://virtuanista.github.io/knowledge-atlas/

| OSINT | Zoom: previews | AI and LLM |
|:--:|:--:|:--:|
| ![OSINT](docs/img/osint-overview.jpg) | ![Previews](docs/img/osint-previews-zoom.jpg) | ![AI](docs/img/ia.jpg) |

## Features

| Graph | Sources | Origin |
|:--|--:|:--|
| OSINT (default) | 3,500 | ~430 OSINT lists; see [osint/](osint/README.md) (in Spanish) |
| AI and LLM | 590 | awesome lists on LLM, ML, agents and RAG |
| Algorithms and data structures | 490 | awesome lists on algorithms, CS and interview prep |
| Web standards | 380 | awesome lists on web standards and the web platform |
| Open datasets | 500 | awesome lists on datasets and open data |
| Games and game dev | 498 | awesome lists on game dev, engines and games |

Controls:

- Selector at the top left to switch graphs (`?g=osint`, `?g=ia`, `?g=algoritmos`, …).
- Wheel / pinch: zoom anchored to the cursor. Double click: zoom in. `+` / `-` / `0`.
- Click on a point: pins its card, and the «abrir fuente» (open the source) button is a native link.
- `Esc`: clears the selection. `/`: search. `D` (or the DOF button): toggles depth of field.

## Getting started

Nothing to install to use it: open the [demo](https://virtuanista.github.io/knowledge-atlas/). The site is static and lives in [`docs/`](docs/) (`index.html`, `app.js`, `style.css` and the data in `docs/data/`).

To rebuild the data (requires an authenticated `gh` and Python; the scripts only use the standard library):

```bash
bash scripts/discover.sh && python scripts/extract.py
python scripts/select_crawl.py
python scripts/build_topics.py && python scripts/make_credits.py
```

The OSINT graph has its own pipeline, described in [osint/README.md](osint/README.md) (in Spanish).

## How it works

1. `scripts/discover.sh`: finds awesome lists by topic with `gh search repos`.
2. `scripts/extract.py`: downloads the READMEs, extracts links, dedupes and ranks by the number of lists that cite them. Excludes off-topic lists by name (security, CSS, etc.).
3. `scripts/select_crawl.py`: takes the top per topic and reads the `<title>` and meta description of each URL.
4. `scripts/build_topics.py`: TF-IDF + deterministic k-means. Groups of more than 110 nodes are reclustered with their own TF-IDF (fractal division, up to 3 levels). Writes `docs/data/<topic>.json`.
5. `scripts/make_credits.py`: generates CREDITS.md with only the lists that contributed sources.

### Limitations

- The sources come from community lists: they may contain outdated or off-topic links. They are filtered by keyword (offensive security, CSS/UI), but the filter is not perfect.
- Cluster names come from the most frequent words in each group (TF-IDF). They are indicative, not curated labels: some are noisy (e.g. «Julia · Python» in AI).
- There are only sources from GitHub awesome lists. There is no web search and no direct CSV/JSON datasets.
- Dead links are marked, not removed.
- The metadata (title, description) is read once, at build time.

## License

Code under [MIT](LICENSE) © 2026 Pepe Alvar; third-party content under its authors' licenses. Credits in [CREDITS.md](CREDITS.md) and [osint/CREDITS.md](osint/CREDITS.md) (both in Spanish).

---

<p align="center">Made by <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/en/">Portfolio</a> · <a href="https://virtuanista.github.io/en/p/atlas/">Project page</a></p>
