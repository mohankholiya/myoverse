# MYOVERSE Top-Notch Polish — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Elevate MYOVERSE (`index.html`) from good to top-notch via a design-token foundation plus systematic polish — typography, material, motion, accessibility, state design, and responsive — without changing 3D/data behavior.

**Architecture:** All work is in the single file `index.html`: the `<style>` block (lines ~11–292) and the module `<script>` (lines ~410–1118). We introduce a token layer in `:root`, refactor component CSS onto tokens, then layer accessibility and state/behavior enhancements onto existing functions (`openDetail`, `openFocusBar`, `gifObserver`, `initFallback`, etc.). No 3D scene math, data model, or filter logic changes.

**Tech Stack:** Hand-written HTML/CSS/JS. Three.js r160 via CDN import map (unchanged). Google Fonts (unchanged). No build, no bundler, no framework.

## Global Constraints

- Single file, zero build step, **no new runtime dependencies** (Three.js + Google Fonts CDNs unchanged).
- **No changes** to 3D galaxy logic, data model, filter/session behavior, or the fetch/media pipeline — visual/UX/a11y polish only.
- Visual identity preserved and elevated, not replaced (amber-on-void observatory aesthetic stays).
- No performance regressions: CSS-only where possible; the InstancedMesh galaxy is untouched.
- `--on-accent` text on amber stays `#0B0E14` (AA contrast).
- Renders cleanly at 375 / 768 / 1024 / 1440 px.
- `prefers-reduced-motion` fully honored (all non-essential motion disabled by token).

## Verification model (read first)

This project has **no test runner and is not a git repo.** So:
- Each task's "test" is a **manual verification step**: serve locally and observe a specific, named behavior.
- Serve with: `cd "C:/Users/mohan/OneDrive/Desktop/My Move" && python -m http.server 8000` → open `http://localhost:8000/`.
- "Commit" steps are written as **optional**. If you first run `git init`, use them; otherwise skip. Commit messages are provided regardless.
- Regression guard for every task: the 3D galaxy still loads, the loader completes, filters still work, a node still opens the detail panel.

---

### Task 1: Token architecture (`:root`)

**Files:**
- Modify: `index.html` `:root` block (lines 12–29) and add a reduced-motion `:root` override near the existing `@media (prefers-reduced-motion)` (lines 289–291).

**Interfaces:**
- Produces: CSS custom properties consumed by every later task —
  space `--s-1..--s-12`, type `--fs-2xs..--fs-display`, radius `--r-xs..--r-pill`,
  letter-spacing `--ls-mono/--ls-caps/--ls-brand/--ls-wide`, shadow `--sh-1..--sh-3/--sh-inset/--sh-glow-amber`,
  z `--z-canvas..--z-loader`, motion `--dur-fast/base/slow/slower` + `--ease-out/--ease-standard/--ease-in-out`,
  semantic `--surface/--surface-solid/--border/--border-strong/--accent/--accent-weak/--on-accent/--text-1/2/3`,
  and `--focus-ring`.

- [ ] **Step 1: Replace the `:root` block** (lines 12–29) with the existing palette plus the new token layer:

```css
:root{
  /* palette (unchanged) */
  --void:#060A12; --panel:rgba(12,18,30,.86); --panel-solid:#0C121E;
  --line:#1E2A3E; --line-hi:#31445F; --text:#E9EEF6; --mute:#8A97AC; --dim:#5A6880;
  --amber:#FFA43C; --amber-soft:rgba(255,164,60,.14); --ember:#E86A2B;
  --cold:#22334F; --hot:#FFEDCB;
  --display:'Michroma',sans-serif; --body:'Instrument Sans',sans-serif; --mono:'IBM Plex Mono',monospace;
  /* space (4px base) */
  --s-1:4px; --s-2:8px; --s-3:12px; --s-4:16px; --s-5:20px; --s-6:24px; --s-8:32px; --s-10:40px; --s-12:48px;
  /* type scale */
  --fs-2xs:9.5px; --fs-xs:10.5px; --fs-sm:11px; --fs-md:12.5px; --fs-base:13px;
  --fs-lg:14px; --fs-xl:19px; --fs-2xl:clamp(20px,3vw,26px); --fs-display:clamp(22px,4vw,34px);
  /* radius */
  --r-xs:3px; --r-sm:4px; --r-md:6px; --r-lg:8px; --r-pill:999px;
  /* letter-spacing */
  --ls-mono:.12em; --ls-caps:.28em; --ls-brand:.34em; --ls-wide:.2em;
  /* shadow */
  --sh-1:0 2px 8px rgba(0,0,0,.35); --sh-2:0 8px 30px rgba(0,0,0,.5); --sh-3:0 18px 60px rgba(0,0,0,.6);
  --sh-inset:inset 0 1px 0 rgba(255,255,255,.05);
  --sh-glow-amber:0 0 0 1px rgba(255,164,60,.35),0 4px 20px rgba(255,164,60,.12);
  /* z-index */
  --z-canvas:0; --z-hud:10; --z-rail-toggle:11; --z-detail:20; --z-tip:30; --z-fallback:50; --z-loader:100;
  /* motion */
  --dur-fast:.15s; --dur-base:.25s; --dur-slow:.4s; --dur-slower:.6s;
  --ease-out:cubic-bezier(.22,1,.36,1); --ease-standard:cubic-bezier(.4,0,.2,1); --ease-in-out:cubic-bezier(.4,0,.6,1);
  /* semantic */
  --surface:var(--panel); --surface-solid:var(--panel-solid); --border:var(--line); --border-strong:var(--line-hi);
  --accent:var(--amber); --accent-weak:var(--amber-soft); --on-accent:#0B0E14;
  --text-1:var(--text); --text-2:var(--mute); --text-3:var(--dim);
  /* focus ring */
  --focus-ring:0 0 0 2px var(--void),0 0 0 4px var(--amber);
}
```

- [ ] **Step 2: Add a reduced-motion token override.** Immediately after the closing `}` of the existing `@media (prefers-reduced-motion:reduce){ #cue{animation:none} }` block (lines 289–291), append:

```css
@media (prefers-reduced-motion:reduce){
  :root{--dur-fast:0s;--dur-base:0s;--dur-slow:0s;--dur-slower:0s}
}
```

- [ ] **Step 3: Verify no visual regression.** Serve and open the app. Expected: the app looks **identical** to before (tokens are defined but not yet referenced), galaxy loads, loader completes.

- [ ] **Step 4 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): add design-token layer to :root"
```

---

### Task 2: Typography system

**Files:**
- Modify: `index.html` `<style>` type declarations across the loader, topbar, rail, tooltip, focus, detail, session, cue blocks (lines ~55–271).

**Interfaces:**
- Consumes: Task 1 type + letter-spacing tokens.
- Produces: no new tokens; standardizes `font-size`/`letter-spacing`/numeric rendering.

- [ ] **Step 1: Map font-sizes to type tokens.** Replace each literal `font-size` with its token by value: `9px`→`var(--fs-2xs)` for display micro-labels, `9.5px`→`var(--fs-2xs)`, `10px`/`10.5px`→`var(--fs-xs)`, `11px`/`11.5px`→`var(--fs-sm)`, `12px`/`12.5px`→`var(--fs-md)`, `13px`→`var(--fs-base)`, `14px`→`var(--fs-lg)`, `15px`→`var(--fs-sm)` for `#brand` (keep brand tracking via `--ls-brand`), `19px`→`var(--fs-xl)`. Leave the `clamp(...)` loader word as `var(--fs-display)`.

- [ ] **Step 2: Tokenize letter-spacing** on display/mono labels: `#brand`→`letter-spacing:var(--ls-brand)`; `.rail-h`, `.d-sec-h`, `#focus-title`, `#heat-label`→`var(--ls-caps)`; mono readouts (`.tb-btn`, `#lang-sel`, `.chip .n`, `#count-readout`, `#tip .t-meta`, `#detail-id`, `#session-*`)→`var(--ls-mono)`; `#cue`→`var(--ls-wide)`.

- [ ] **Step 3: Add tabular numerals globally for mono readouts.** In the base `body` rule (line 32–38) add nothing; instead add a new rule after it:

```css
.mono-num,#count-readout,#focus-count,#session-count,.chip .n,#detail-id{font-variant-numeric:tabular-nums}
body{text-rendering:optimizeLegibility}
```

- [ ] **Step 4: Verify.** Serve and open. Expected: type hierarchy visually consistent; numeric readouts (count, focus count) use even-width digits (watch the "N / 1324" counter not jitter as it changes). Galaxy + filters still work.

- [ ] **Step 5 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): apply modular type scale + tabular numerals"
```

---

### Task 3: Color & material refinement

**Files:**
- Modify: `index.html` panel rules (`#rail` 89–96, `#detail` 177–183, `#session` 229–235, `#tip` 141–146, `#heat-src` 127–130, `#cue` 263–271, `.fcard` 165–169) and `body`/`#stage` (32–46).

**Interfaces:**
- Consumes: Task 1 shadow/radius/surface tokens.

- [ ] **Step 1: Add a shared frosted-glass helper.** After the `.hud` rules (line 64), add:

```css
.glass{background:var(--surface);border:1px solid var(--border);backdrop-filter:blur(12px);box-shadow:var(--sh-2),var(--sh-inset)}
```

- [ ] **Step 2: Route panels through tokens.** In `#rail`, `#detail`, `#session`, `#tip`: replace hard-coded `background`/`border`/`box-shadow`/`border-radius` with `var(--surface)` / `1px solid var(--border)` / `var(--sh-2)` (append `,var(--sh-inset)`) / `var(--r-md)` (rail/detail) and `var(--r-lg)` (session). Keep their existing `backdrop-filter`.

- [ ] **Step 3: Add void depth vignette.** Change the `body` background (line 33) to:

```css
background:radial-gradient(120% 120% at 50% 0%,#0A1120 0%,var(--void) 60%) fixed;
```

- [ ] **Step 4: Radius tokens everywhere.** Replace remaining literal `border-radius` values: `3px`→`var(--r-xs)`, `4px`→`var(--r-sm)`, `5px`/`6px`→`var(--r-md)`, `8px`→`var(--r-lg)`.

- [ ] **Step 5: Verify.** Serve. Expected: panels read as layered frosted glass (subtle top inner-highlight, softer shadow); background has a faint top-center glow; no layout shift. Galaxy still visible through panels.

- [ ] **Step 6 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): frosted-glass panels, vignette, radius tokens"
```

---

### Task 4: Motion choreography + tokens

**Files:**
- Modify: transition declarations across `<style>` (loader 52–58, rail 95–97, focusbar 155–157, detail 180–183, session 233–235, buttons 78–81, chips 111–114, fcard 168–170, cue 269).
- Modify: `index.html` boot sequence — the `(async ()=>{ ... })()` IIFE (lines 449–469) to add a staged reveal class.

**Interfaces:**
- Consumes: Task 1 `--dur-*` / `--ease-*` tokens.

- [ ] **Step 1: Tokenize transitions.** Replace easing literals `cubic-bezier(.22,1,.36,1)`→`var(--ease-out)`; durations `.15s`→`var(--dur-fast)`, `.2s`/`.25s`→`var(--dur-base)`, `.35s`/`.4s`/`.45s`→`var(--dur-slow)`, `.6s`/`.8s`→`var(--dur-slower)`.

- [ ] **Step 2: Add HUD entrance choreography.** After the `.hud` rules add:

```css
.hud > *{opacity:0;transform:translateY(6px);transition:opacity var(--dur-slow) var(--ease-out),transform var(--dur-slow) var(--ease-out)}
body.ready .hud > *{opacity:1;transform:none}
body.ready #topbar{transition-delay:.05s} body.ready #rail{transition-delay:.12s} body.ready #cue{transition-delay:.22s}
```

- [ ] **Step 3: Trigger it.** In the boot IIFE, immediately after `buildLangSelector(); buildFilters(); wireUI(); renderSession();` (line 456) add:

```js
requestAnimationFrame(()=>document.body.classList.add('ready'));
```

- [ ] **Step 4: Card hover zoom.** In `.fcard .thumb img` (line 172) append `transition:transform var(--dur-slow) var(--ease-out)` and add:

```css
.fcard:hover .thumb img{transform:scale(1.05)}
```

- [ ] **Step 5: Verify (incl. reduced-motion).** Serve. Expected: on load, topbar/rail/cue fade+rise in sequence; hovering a focus card zooms its image slightly. Then enable OS "reduce motion" (or DevTools → Rendering → Emulate `prefers-reduced-motion`) and reload — HUD appears instantly, no zoom animation, galaxy still interactive.

- [ ] **Step 6 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): motion tokens + choreographed HUD entrance"
```

---

### Task 5: Accessibility

**Files:**
- Modify: `<style>` — add focus + a11y rules after `.hud` helpers.
- Modify: `index.html` markup for HUD landmarks (topbar/rail/detail/focusbar/session, lines 304–345+).
- Modify: `openDetail(x)` (551), `openFocusBar(indices)` (907), `releaseFocus()` (925), `wireUI()` (636).

**Interfaces:**
- Consumes: Task 1 `--focus-ring`.
- Produces: `trapFocus(container)` / `releaseTrap()` helpers used by the detail dialog; a global `keydown` Escape handler.

- [ ] **Step 1: Global focus-visible ring.** Add:

```css
:focus{outline:none}
button:focus-visible,select:focus-visible,a:focus-visible,[tabindex]:focus-visible,.fcard:focus-visible,.chip:focus-visible{outline:none;box-shadow:var(--focus-ring);border-radius:var(--r-xs)}
.fcard:focus-visible{border-color:var(--accent)}
```

- [ ] **Step 2: Landmark + state ARIA in markup.** Set `role="dialog" aria-modal="true" aria-label="Exercise detail"` on `#detail`; `role="region" aria-label="Filters"` on `#rail`; `aria-expanded="true"` on `#rail-toggle`; `aria-live="polite"` on `#count-readout` and `#loadstat`; `aria-pressed="false"` on `#hs-lib`/`#hs-ses` and the session/library `#session-toggle`. Give the focus rail `#focus-scroll` `role="list"` and cards `role="listitem" tabindex="-1"`.

- [ ] **Step 3: Focus trap helper.** In the script, before `openDetail` (line 551), add:

```js
let _trapEls=[],_trapReturn=null,_trapKeydown=null;
function trapFocus(container){
  _trapReturn=document.activeElement;
  const sel='button,select,a[href],input,[tabindex]:not([tabindex="-1"])';
  _trapEls=[...container.querySelectorAll(sel)].filter(el=>!el.disabled&&el.offsetParent!==null);
  (_trapEls[0]||container).focus();
  _trapKeydown=(e)=>{
    if(e.key!=='Tab'||!_trapEls.length)return;
    const first=_trapEls[0],last=_trapEls[_trapEls.length-1];
    if(e.shiftKey&&document.activeElement===first){e.preventDefault();last.focus();}
    else if(!e.shiftKey&&document.activeElement===last){e.preventDefault();first.focus();}
  };
  document.addEventListener('keydown',_trapKeydown);
}
function releaseTrap(){ if(_trapKeydown)document.removeEventListener('keydown',_trapKeydown); _trapKeydown=null; if(_trapReturn&&_trapReturn.focus)_trapReturn.focus(); _trapReturn=null; }
```

- [ ] **Step 4: Wire the dialog.** At the end of `openDetail(x)` (after the panel gets `.open`), add `requestAnimationFrame(()=>trapFocus($('#detail')));`. Find the detail-close handler (the click that removes `.open` from `#detail`) and add `releaseTrap();` right after removing the class.

- [ ] **Step 5: Global Escape + roving tabindex.** Inside `wireUI()` (636), add:

```js
document.addEventListener('keydown',(e)=>{
  if(e.key!=='Escape')return;
  const d=$('#detail'); if(d.classList.contains('open')){ d.classList.remove('open'); releaseTrap(); return; }
  const f=$('#focusbar'); if(f.classList.contains('open')){ $('#focus-close').click(); return; }
  const s=$('#session'); if(s.classList.contains('open')){ $('#session-toggle').click(); }
});
$('#focus-scroll').addEventListener('keydown',(e)=>{
  if(e.key!=='ArrowRight'&&e.key!=='ArrowLeft')return;
  const cards=[...$('#focus-scroll').querySelectorAll('.fcard')]; if(!cards.length)return;
  const i=cards.indexOf(document.activeElement); const n=e.key==='ArrowRight'?Math.min(i+1,cards.length-1):Math.max(i-1,0);
  cards.forEach(c=>c.tabIndex=-1); cards[n].tabIndex=0; cards[n].focus(); e.preventDefault();
});
```

- [ ] **Step 6: First card focusable.** In `openFocusBar(indices)` (907), after cards are inserted into `#focus-scroll`, set the first card's `tabIndex=0` (leave others `-1`). Toggle `#rail-toggle` `aria-expanded` wherever the rail `.hidden` class flips.

- [ ] **Step 7: Verify (keyboard-only).** Serve. Tab through topbar → rail chips → controls: each shows a visible amber focus ring. Open a detail panel: focus lands inside, Tab cycles within it, Escape closes and returns focus to the trigger. In a focus swarm, arrow keys move between cards. Confirm `aria-pressed` flips in DevTools when toggling library/session.

- [ ] **Step 8 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): focus rings, dialog focus trap, keyboard nav, ARIA"
```

---

### Task 6: State design (error / empty / skeleton / broken media)

**Files:**
- Modify: `<style>` (add state rules), the `#loader` markup (298–302), the boot `catch` block (452–455), `openDetail` (551–557), the `gifObserver` (893–905), and the filter-count update path (the site that sets `#cr-vis` text — search `cr-vis`).

**Interfaces:**
- Consumes: Task 1 tokens.
- Produces: CSS classes `.skeleton`, `#loader.error`, `.empty-state`.

- [ ] **Step 1: State styles.** Add:

```css
.skeleton{background:linear-gradient(100deg,#0A0F19 30%,#16202F 50%,#0A0F19 70%);background-size:200% 100%;animation:shimmer 1.3s var(--ease-in-out) infinite}
@keyframes shimmer{from{background-position:200% 0}to{background-position:-200% 0}}
@media (prefers-reduced-motion:reduce){.skeleton{animation:none}}
#loader.error .bar{display:none}
.err-card{max-width:340px;text-align:center;border:1px solid var(--border-strong);background:var(--surface-solid);border-radius:var(--r-md);padding:var(--s-6);box-shadow:var(--sh-2);display:none}
#loader.error .err-card{display:block}
.err-card h3{font-family:var(--display);font-size:var(--fs-sm);letter-spacing:var(--ls-caps);color:var(--accent);margin-bottom:var(--s-3)}
.err-card p{font-size:var(--fs-md);color:var(--text-2);line-height:1.5;margin-bottom:var(--s-4)}
.err-card button{font-family:var(--mono);font-size:var(--fs-sm);letter-spacing:var(--ls-mono);color:var(--on-accent);background:linear-gradient(180deg,var(--amber),var(--ember));padding:var(--s-3) var(--s-5);border-radius:var(--r-sm)}
.empty-state{font-size:var(--fs-md);color:var(--text-3);font-style:italic;padding:var(--s-4) var(--s-2)}
.thumb.broken::after,#detail-media.broken::after{content:"◇";position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:var(--text-3);font-size:24px}
```

- [ ] **Step 2: Error-card markup.** Inside `#loader` (after the `.stat` div, ~line 302) add:

```html
<div class="err-card">
  <h3>Dataset not found</h3>
  <p id="err-msg">Couldn't load <code>data/exercises.json</code>. Deploy the app next to the dataset folders.</p>
  <button id="err-retry" type="button">Retry</button>
</div>
```

- [ ] **Step 3: Wire the error state.** Replace the boot `catch` body (lines 453–454) with:

```js
$('#loader').classList.add('error');
$('#loadstat').textContent='LOAD FAILED';
$('#err-retry').onclick=()=>location.reload();
return;
```

- [ ] **Step 4: Card skeletons.** In `openFocusBar`/card build, give each `.thumb` the class `skeleton` initially. In the `gifObserver` load handler where the `<img>` `src` is assigned, add `img.addEventListener('load',()=>img.parentElement.classList.remove('skeleton'),{once:true})` and `img.addEventListener('error',()=>{img.remove?img.remove():0;img.parentElement.classList.remove('skeleton');img.parentElement.classList.add('broken')},{once:true})`.

- [ ] **Step 5: Detail broken-media fallback.** In `openDetail` (line 556), extend the existing `img.onerror` to also mark broken: after `img.src = x.image;` set a second fallback `img.onerror=()=>{img.style.display='none';$('#detail-media').classList.add('broken')}`.

- [ ] **Step 6: Empty filter state.** Locate the code that writes the visible count to `#cr-vis` (search `cr-vis`). Right after it, add: if visible count is `0`, show an empty-state message — inject `<div class="empty-state">No exercises match — clear filters.</div>` into `#focus-scroll` (or the fallback `#fb-grid`) and hide it when count `> 0`.

- [ ] **Step 7: Verify.** (a) Temporarily rename `data/exercises.json` → reload → designed error card with working Retry; restore the file. (b) Watch a focus swarm: thumbs show shimmer then resolve to images; kill network for one and confirm the ◇ broken glyph. (c) Turn on filters that exclude everything → empty-state copy appears.

- [ ] **Step 8 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): designed error, empty, skeleton, broken-media states"
```

---

### Task 7: Responsive pass

**Files:**
- Modify: `<style>` media queries (existing block 281–291) — extend and add 1024px + 480px; add a rail scrim element + rule.
- Modify: markup — add `<div id="scrim"></div>` after `#rail` (line ~325); handler in `wireUI()`.

**Interfaces:**
- Consumes: Task 1 tokens; Task 5 `aria-expanded` toggling.

- [ ] **Step 1: Scrim element + style.** Add markup `<div id="scrim" hidden></div>` after the rail toggle, and CSS:

```css
#scrim{position:fixed;inset:0;z-index:var(--z-rail-toggle);background:rgba(3,6,12,.55);backdrop-filter:blur(2px);opacity:0;transition:opacity var(--dur-base) var(--ease-out)}
#scrim.on{opacity:1}
```

- [ ] **Step 2: Tablet breakpoint.** Add:

```css
@media (max-width:1024px){ #detail{width:min(360px,92vw)} #session{width:min(680px,calc(100vw - 32px))} }
```

- [ ] **Step 3: Mobile drawer (≤760).** Extend the existing `@media (max-width:760px)` block: keep current rules; add `#rail{z-index:var(--z-detail)} #rail:not(.hidden) ~ #scrim{display:block}`. In `wireUI()`, where the rail toggle flips `.hidden`, also toggle `#scrim` `.on`/`hidden` and add a `#scrim` click handler that hides the rail (adds `.hidden`) and updates `aria-expanded="false"`.

- [ ] **Step 4: Small-phone breakpoint + safe areas.** Add:

```css
@media (max-width:480px){
  #detail{width:100vw;border-left:none;padding-right:env(safe-area-inset-right)}
  #detail-scroll{padding-bottom:calc(var(--s-5) + env(safe-area-inset-bottom))}
  #session{bottom:calc(var(--s-4) + env(safe-area-inset-bottom))}
  #brand{font-size:var(--fs-xs)}
  .tb-btn{padding:var(--s-2) var(--s-3)}
}
```

- [ ] **Step 5: Touch targets.** Ensure interactive controls are ≥40px tall on coarse pointers:

```css
@media (pointer:coarse){ .chip{padding:var(--s-3) var(--s-2)} .tb-btn,#heat-src button,#focus-close,#session-export,#session-clear{min-height:40px} }
```

- [ ] **Step 6: Verify.** Serve and use DevTools device toolbar at 375, 768, 1024, 1440. Expected: at ≤760 the rail is a slide-over with a dimming scrim (tap scrim closes it, `aria-expanded` flips); at ≤480 the detail panel is full-width with bottom padding clear of the home indicator; nothing overlaps; galaxy interactive at all sizes.

- [ ] **Step 7 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): responsive drawer, 1024/480 breakpoints, safe areas"
```

---

### Task 8: Detail panel & 2D fallback polish

**Files:**
- Modify: `<style>` `#detail-media`, `.d-chips`/`.d-chip` (189–200), `#fallback`/`#fb-grid` (275–279).
- Modify: `openDetail` chip build (559–563) to group chips; `initFallback` `render()` (1105) card markup.

**Interfaces:**
- Consumes: Task 1 tokens, Task 6 `.skeleton`.

- [ ] **Step 1: Media frame.** In `#detail-media` (189) add `box-shadow:var(--sh-inset)` and give it the `skeleton` class on open, removed on media load (reuse Task 6 handler).

- [ ] **Step 2: Group chips + muscle legend.** In `openDetail` chip array (559–563), keep the hot primary-muscle chip first, then a thin divider, then equipment/category. Below `.d-chips`, inject a mini-legend:

```html
<div class="d-legend"><span class="lg hot">■ primary</span><span class="lg">■ secondary</span></div>
```
with CSS:

```css
.d-legend{display:flex;gap:var(--s-4);margin-bottom:var(--s-4);font-family:var(--mono);font-size:var(--fs-2xs);color:var(--text-3);letter-spacing:var(--ls-mono)}
.d-legend .lg.hot{color:var(--accent)}
```

- [ ] **Step 3: Fallback grid to tokens.** Replace `#fallback` padding and `#fb-grid` with token-based values, and give fallback cards the same `.fcard` visual language (border `var(--border)`, radius `var(--r-md)`, hover lift). Add a `.fcard:focus-visible` reachable path (cards are buttons/links already per Task 5).

```css
#fallback{padding:calc(56px + var(--s-6)) var(--s-6) var(--s-10)}
#fb-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:var(--s-3);max-width:1200px;margin:0 auto}
```

- [ ] **Step 4: Verify.** Open a detail panel: media frame has inset highlight + skeleton-until-loaded; chips are grouped (amber primary first) with a legend beneath. Then force the fallback (DevTools → disable WebGL, or set `initFallback()` temporarily) and confirm the grid matches the new token styling and is keyboard-navigable.

- [ ] **Step 5 (optional): Commit**

```bash
git add index.html && git commit -m "feat(myoverse): detail media frame, chip grouping, tokenized fallback grid"
```

---

## Final verification (all tasks)

- [ ] Serve and run the full flow at 375 / 768 / 1024 / 1440.
- [ ] Keyboard-only pass: every control reachable with a visible focus ring; Escape closes panels; detail traps + returns focus.
- [ ] Reduced-motion pass: emulate `prefers-reduced-motion` — no non-essential motion; app fully usable.
- [ ] State pass: error card (rename dataset), skeleton→image, broken-media glyph, empty-filter copy.
- [ ] Regression: galaxy renders, loader completes, filters reshape the constellation, session forge + JSON export still work, 9-language switcher still works.
- [ ] Grep `index.html` for stray literal `px` font-sizes / `cubic-bezier(` outside `:root` — none should remain in component rules.

## Self-review notes

- **Spec coverage:** §3.1 tokens→T1; §3.2 type→T2; §3.3 material→T3; §3.4 motion→T4; §3.5 a11y→T5; §3.6 states→T6; §3.7 responsive→T7; §3.8 detail/fallback→T8. All covered.
- **Placeholders:** none — every code step shows concrete CSS/JS.
- **Type/name consistency:** `trapFocus`/`releaseTrap` defined in T5-Step3 and consumed in T5-Step4/5; `.skeleton` defined in T6-Step1 and reused in T6-Step4 and T8-Step1; `#scrim` defined in T7-Step1 and used in T7-Step3.
