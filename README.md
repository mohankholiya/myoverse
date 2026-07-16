# MYOVERSE — the exercise universe

A single-file, zero-build 3D web app that renders the 1,324-exercise dataset as a navigable universe:
a procedural **thermal body** whose muscles glow from real primary/secondary muscle counts, an
**instanced galaxy** of all 1,324 exercises clustered by muscle group, click-to-focus swarms with
exercise cards, live filters that physically reshape the constellation, an English instruction
panel, and a **session forge** that recomputes the body's heat from your workout and exports it
as JSON.

No backend. No build step. One HTML file + the dataset.

## Data & licensing

Exercise text data (names, categories, muscle groups, English instructions) comes from the
[exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset) repo, which is **MIT
licensed** for code and text.

The dataset's exercise **images and GIFs are Gym Visual media, explicitly excluded from the MIT
license.** This app does **not** use them — cards and the detail panel show neutral placeholders
instead. Add your own visuals separately; do not re-introduce the Gym Visual media without a
license of your own.

## Folder layout

```
your-site/
├── index.html          ← this app
└── data/
    └── exercises.json  ← slimmed, English-only (~1.5 MB)
```

## Run locally

Any static server works. From the folder above:

```
python3 -m http.server 8000
# → http://localhost:8000
```

(Opening index.html via file:// won't work — fetch() needs HTTP.)

## Deploy

- **Vercel** — `vercel --prod` from the folder (framework: Other, no build command)
- **GitHub Pages** — push to a repo, enable Pages on the main branch
- **Netlify** — drag the folder onto https://app.netlify.com/drop
- **Cloudflare Pages** — direct upload, no build settings needed

The whole site is a few MB — trivially within every free tier.

## Controls

- **Drag** to orbit, **scroll/pinch** to zoom
- **Click a muscle** on the body → its exercises swarm into a ring + card rail
- **Click a node** or card → full detail panel (steps, muscles, equipment)
- **Filters** (left rail) physically dim/reshape the galaxy with live counts
- **LIBRARY / SESSION** toggle → what the body's heatmap shows
- **FORGE SESSION** → assemble a workout, watch cumulative activation, export JSON

## Notes

- Requires WebGL; if unavailable, the app falls back to a flat filterable card grid.
- Respects `prefers-reduced-motion`.
- The galaxy is a single InstancedMesh (1,324 nodes) for performance.
- Three.js r160 is loaded from unpkg CDN; for a fully offline deploy, vendor the
  `three` package locally and update the import map at the top of index.html.
- SEO: `<title>` and `<meta name="description">` are in place; add Open Graph tags,
  a sitemap, and per-exercise prerendered pages later as needed.
