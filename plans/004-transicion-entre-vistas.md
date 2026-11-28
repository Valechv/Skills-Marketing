# 004 — Transición entre vistas más corta y sin blur de pantalla completa

- **Status**: TODO
- **Commit**: e5a7f4f
- **Severity**: MEDIUM
- **Category**: Easing & duration / Performance
- **Estimated scope**: 1 file (`sitios/mente-efectiva/index.html`), 5 CSS lines

## Problem

The site switches between views (Inicio, Cómo empezar, Equipo, Sedes) with the View Transitions API, plus a class-based fallback for browsers without it. A visitor does this several times per visit, so it is a repeated UI action, not a one-time marketing moment.

```css
/* sitios/mente-efectiva/index.html:300-304 — current */
.vista.entrando-vista { animation: vistaEntra 560ms var(--ease-salida) both; }
::view-transition-old(root) { animation: 200ms var(--ease-out) both vtSale; }
::view-transition-new(root) { animation: 420ms var(--ease-out) both vtEntra; }
@keyframes vtSale { to { opacity: 0; transform: scale(.985); filter: blur(3px); } }
@keyframes vtEntra { from { opacity: 0; transform: translateY(14px); filter: blur(4px); } }
```

Issues:
- The new view takes 420ms (560ms in the fallback), over the 300ms UI budget, so every navigation feels slightly slow.
- `filter: blur()` is applied to a full-viewport snapshot (`root`) on both the old and the new view. Blur on a full-screen layer is expensive, especially in Safari and on phones, and can drop frames right when the user is watching.

## Target

- Old view: **150ms**, fade + tiny scale, no blur.
- New view: **260ms**, fade + **8px** rise, no blur.
- Fallback (`.entrando-vista`): **260ms**, `var(--ease-out)`, 8px rise.
- Curve: `var(--ease-out)` = `cubic-bezier(0.23, 1, 0.32, 1)` (defined at `index.html:66`).

```css
/* target — replaces index.html:300-304 */
.vista.entrando-vista { animation: vistaEntra 260ms var(--ease-out) both; }
::view-transition-old(root) { animation: 150ms var(--ease-out) both vtSale; }
::view-transition-new(root) { animation: 260ms var(--ease-out) both vtEntra; }
@keyframes vtSale { to { opacity: 0; transform: scale(.99); } }
@keyframes vtEntra { from { opacity: 0; transform: translateY(8px); } }
```

Also shorten the fallback keyframe travel to match (it is defined two lines below, around `index.html:306`):

```css
/* current */
@keyframes vistaEntra { from { opacity: 0; transform: translateY(18px); } to { opacity: 1; transform: none; } }
/* target */
@keyframes vistaEntra { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
```

## Repo conventions to follow

- Curves are tokens on `:root` (`index.html:65-69`); use `var(--ease-out)`.
- Leave `.cabecera { view-transition-name: cabecera; }` (`index.html:305`) as it is: it keeps the header still during view changes, which is correct.

## Steps

1. In `sitios/mente-efectiva/index.html`, replace the five lines quoted in Problem (around lines 300-304) with the five target lines, exactly.
2. Replace the `@keyframes vistaEntra` line (around line 306) with the target version, exactly.

## Boundaries

- Do NOT change `::view-transition-group(*)` (around line 535). It belongs to the team filter and is out of scope.
- Do NOT change the JS router (`function mostrarVista`).
- Do NOT add dependencies.
- If the quoted lines do not match (drift since commit `e5a7f4f`), STOP and report.

## Verification

- **Mechanical**: `grep -n "blur(" sitios/mente-efectiva/index.html` no longer lists `vtSale` or `vtEntra`. No console errors.
- **Feel check** in Chrome (View Transitions supported) and in Firefox or Safari (fallback path):
  - Click Inicio → Equipo → Sedes → Cómo empezar quickly: each view is readable almost immediately; nothing feels like it is waiting.
  - The header and menu stay perfectly still; only the content area changes.
  - DevTools Animations panel at 10%: the old view is gone by 150ms, the new one is fully in by 260ms, and there is no blur at any frame.
  - On a phone, or with 4x CPU throttling: no stutter during the swap.
  - Rendering panel → `prefers-reduced-motion: reduce`: views swap instantly.
- **Done when**: no blur in the view-transition keyframes, and the durations match the target.
