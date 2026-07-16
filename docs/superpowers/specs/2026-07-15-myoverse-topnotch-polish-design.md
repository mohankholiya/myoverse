# MYOVERSE — Top-Notch Polish (Design Spec)

**Date:** 2026-07-15
**Status:** Approved design, pending spec review
**Approach:** A — Token foundation + systematic polish pass
**Scope decision:** Polish in place (keep single-file, zero-build, 3D-galaxy architecture)

---

## 1. Context

MYOVERSE is a single-file (`index.html`, ~48 KB), zero-build, no-backend 3D web app
that renders a 1,324-exercise dataset as a navigable "universe": a Three.js instanced
galaxy clustered by muscle group, a procedural thermal body, click-to-focus swarms with
lazy-loaded media cards, live filters, a 9-language instruction switcher, and a session
forge that exports JSON. Media (`image`, `gif_url`) is loaded from the exercises-dataset
GitHub raw URLs; `data/exercises.json` sits beside the app.

The app already has a cohesive "observatory / aerospace-HUD" identity: dark `--void` base,
amber accent, a font trio (Michroma display / Instrument Sans body / IBM Plex Mono
readouts), glassmorphic HUD panels, cubic-bezier transitions, a 760px breakpoint, and
partial reduced-motion support.

**Goal:** take it from *good* to *exceptional* by applying Open Design's design-system
rigor — without a runtime dependency on the Open Design tool.

## 2. Non-goals / constraints (preserve)

- Single file, zero build step, no new runtime dependencies (Three.js + Google Fonts CDNs
  unchanged).
- No changes to the 3D galaxy logic, data model, filtering behavior, session forge logic,
  or the fetch/media pipeline. This is visual / UX / accessibility polish over the existing
  structure.
- Visual identity is **preserved and elevated, not replaced.** Amber-on-void observatory
  aesthetic stays.
- No performance regressions: CSS-only enhancements where possible; no heavy assets; the
  InstancedMesh galaxy is untouched.

## 3. Design

### 3.1 Token architecture (primitive → semantic)
Add a full token layer to `:root`, keeping existing color tokens and replacing current
magic numbers with named scales:

- **Space:** 4px base scale — `--s-1:4px` … `--s-12:48px`.
- **Type:** named modular scale — `--fs-2xs` (9.5px) → `--fs-display` (clamp(22px,4vw,34px)),
  replacing one-off `12.5px`/`10.5px`/`9.5px`.
- **Radius:** `--r-xs:3px`, `--r-sm:4px`, `--r-md:6px`, `--r-lg:8px`, `--r-pill:999px`.
- **Shadow:** layered `--sh-1`/`--sh-2`/`--sh-3` + `--sh-glow-amber`.
- **Z-index:** named scale for existing layers — canvas 0, hud 10, rail-toggle 11,
  detail 20, tip 30, fallback 50, loader 100.
- **Motion:** `--dur-fast:.15s`, `--dur-base:.25s`, `--dur-slow:.4s`, `--dur-slower:.6s`;
  `--ease-out:cubic-bezier(.22,1,.36,1)` (today's value), `--ease-standard`, `--ease-in-out`.
- **Letter-spacing:** `--ls-mono`, `--ls-caps`, `--ls-brand`.
- **Semantic aliases:** `--surface`, `--surface-solid`, `--border`, `--border-strong`,
  `--accent`, `--accent-weak`, `--on-accent`, `--text-1/2/3` mapped onto the primitives.

A `@media (prefers-reduced-motion: reduce)` block sets all `--dur-*` to `0s` globally so
motion is disabled by token, not per-rule.

### 3.2 Typography system
Apply the type scale across every component; `font-variant-numeric: tabular-nums` on all
numeric readouts; consistent uppercase + letter-spacing for display labels; tuned
line-heights; `text-rendering: optimizeLegibility`.

### 3.3 Color & material refinement
"Frosted observatory glass" panel material: backdrop blur + inner top-highlight hairline
(inset box-shadow) + refined border + shadow token, for genuine depth. Soft radial
vignette over `--void`. Disciplined accent use — amber reserved for active/primary states;
verify AA contrast (on-accent text stays `#0B0E14`).

### 3.4 Motion choreography
Cinematic loader → scene handoff (fade + slight scale). Staggered entrance of HUD chrome on
`ready` (topbar, rail, cue) via `--ease-out` with small delays. Refined hover/active
micro-interactions (button border glow, card image subtle zoom-on-hover). All non-essential
motion gated behind reduced-motion.

### 3.5 Accessibility
- Global `:focus-visible` ring (amber, offset) on every interactive element: buttons,
  chips, selects, cards, links.
- Keyboard: `Escape` closes detail / session / focus panels; detail panel gets
  `role="dialog"` + `aria-modal`, focus trap while open, and return-focus on close;
  roving `tabindex` for arrow-key nav across the focus-card rail.
- ARIA: landmark roles/labels on HUD regions; `aria-live="polite"` on the count readout and
  load status; `aria-pressed` on the session/heat-source toggles; `aria-expanded` on the
  rail toggle.
- Touch targets ≥ 40px.

### 3.6 State design
- **Load error:** replace bare red text with a designed error card — icon, message, retry
  affordance, and a hint about the dataset folder layout.
- **Empty filter results:** when active filters exclude everything, show a tasteful
  "no exercises match — clear filters" state in the focus rail / fallback grid.
- **Card skeletons:** shimmer placeholders while remote GIF/JPG lazy-loads.
- **Broken media:** graceful placeholder glyph instead of a broken `<img>`.

### 3.7 Responsive pass
Add ~1024px (tablet) and ~480px (small phone) breakpoints alongside 760px. Rail becomes a
slide-over drawer with a scrim on mobile; detail panel goes full-width with
`env(safe-area-inset-*)` on notched phones; topbar condenses to brand + essential controls;
touch targets enlarge.

### 3.8 Detail panel & 2D fallback
Detail: stronger media frame; chips grouped (hot primary muscle vs equipment/category);
keep and refine the numbered-steps timeline; add a primary/secondary muscle mini-legend.
Elevate the no-WebGL fallback grid to the new tokens so the fallback path is also top-notch.

## 4. Components touched (isolation map)

Each maps to an existing HUD region; edits are scoped to that region's CSS block plus
minimal JS for a11y wiring. No cross-region coupling introduced.

| Unit | What changes | Depends on |
|------|--------------|------------|
| `:root` tokens | New primitive + semantic token layer | none |
| `#loader` | Cinematic sequence + handoff | tokens, motion |
| `#topbar` / `.tb-btn` / `#lang-sel` | Type, focus states, condense on mobile | tokens |
| `#rail` / `.chip` / `#rail-toggle` | Drawer + scrim on mobile, focus states, empty state | tokens, motion |
| `#detail` | Dialog semantics, focus trap, chip grouping, muscle legend | tokens, a11y |
| `#focusbar` / `.fcard` | Roving tabindex, skeletons, hover polish | tokens, a11y |
| `#session` / `.s-item` | Touch targets, focus states, `aria-pressed` | tokens, a11y |
| `#tip`, `#cue`, `#heat-src` | Material + motion refinement | tokens |
| load/empty/error states | New designed states | tokens |
| `#fallback` / `#fb-grid` | Token-based responsive grid | tokens |

## 5. Success criteria

- Every interactive element is keyboard-operable with a visible focus ring.
- No magic numbers remain in CSS — everything references tokens.
- Designed error, empty, and loading (skeleton) states exist.
- Renders cleanly at 375 / 768 / 1024 / 1440 px.
- `prefers-reduced-motion` fully honored (all non-essential motion disabled).
- The 3D galaxy, data model, and app behavior are unchanged.
- Visual identity preserved and demonstrably elevated.

## 6. Verification

- Manual: serve locally (`python -m http.server`) and drive the flow at 375/768/1024/1440.
- Keyboard-only pass: tab through all controls, Escape closes panels, focus trap in detail.
- Reduced-motion pass: toggle OS setting / emulate, confirm motion is disabled.
- Error/empty/skeleton states visually confirmed (e.g., temporarily point dataset away to
  see the error card).
