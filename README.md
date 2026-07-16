# MYOVERSE — the exercise universe

A single-file, zero-build 3D web app that renders the 1,324-exercise dataset as a navigable universe:
a procedural **thermal body** whose muscles glow from real primary/secondary muscle counts, an
**instanced galaxy** of all 1,324 exercises clustered by muscle group, click-to-focus swarms with
lazy-loading GIF cards, live filters that physically reshape the constellation, a 9-language
instruction switcher, and a **session forge** that recomputes the body's heat from your workout
and exports it as JSON.

No backend. No build step. One HTML file + the dataset.

## Folder layout (required)

The app must sit next to the dataset folders from the
[exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset) repo:

```
your-site/
├── index.html          ← this app
├── data/
│   └── exercises.json
├── images/             ← 1,324 JPG thumbnails
└── videos/             ← 1,324 GIFs
```

Quickest setup: clone the dataset repo, replace its `index.html` with this one
(or drop this file in as `app.html` if you want to keep the original viewer).

## Run locally

Any static server works. From the folder above:

```
python3 -m http.server 8000
# → http://localhost:8000
```

(Opening index.html via file:// won't work — fetch() needs HTTP.)

## Deploy

- **GitHub Pages** — push the folder to a repo, enable Pages on the main branch. Done.
- **Netlify** — drag the folder onto https://app.netlify.com/drop
- **Vercel** — `vercel deploy` from the folder (framework: Other, no build command)
- **Cloudflare Pages** — direct upload, no build settings needed

Note: the full site is ~292 MB (the GIFs). All hosts above allow this on free tiers,
but Cloudflare Pages caps files at 25 MB each — individual GIFs are well under that, so it's fine.

## Controls

- **Drag** to orbit, **scroll/pinch** to zoom
- **Click a muscle** on the body → its exercises swarm into a ring + card rail
- **Click a node** or card → full detail panel (GIF, localized steps, muscles, equipment)
- **Filters** (left rail) physically dim/reshape the galaxy with live counts
- **LIBRARY / SESSION** toggle → what the body's heatmap shows
- **FORGE SESSION** → assemble a workout, watch cumulative activation, export JSON

## Notes

- Requires WebGL; if unavailable, the app falls back to a flat filterable card grid.
- Respects `prefers-reduced-motion`.
- GIFs are lazy-loaded only when cards scroll into view — the galaxy itself is one InstancedMesh.
- Three.js r160 is loaded from unpkg CDN; for a fully offline deploy, vendor the
  `three` package locally and update the import map at the top of index.html.
- SEO: `<title>` and `<meta name="description">` are in place; add Open Graph tags,
  a sitemap, and per-exercise prerendered pages later as needed.
- Exercise media © Gym Visual (attribution preserved in the detail panel per the
  dataset's NOTICE.md).
