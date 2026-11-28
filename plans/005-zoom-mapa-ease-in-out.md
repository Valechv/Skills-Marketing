# 005 — Zoom del mapa de sedes con curva de movimiento y duración más corta

- **Status**: TODO
- **Commit**: e5a7f4f
- **Severity**: MEDIUM
- **Category**: Easing & duration
- **Estimated scope**: 1 file (`sitios/mente-efectiva/index.html`), 2 CSS lines

## Problem

In the Sedes view, tapping a pin or a tab pans and zooms the illustrated map to that sede. JS sets the transform on the map canvas and a CSS variable `--inv` that counter-scales the pins so they keep their size:

```js
/* sitios/mente-efectiva/index.html:1553-1557 — current (context only, do not change) */
const z = 1.6;
…
lienzo.style.transform = `translate(${tx * 100}%, ${ty * 100}%) scale(${z})`;
lienzo.style.setProperty("--inv", (1 / z).toFixed(3));
```

The CSS that animates it:

```css
/* sitios/mente-efectiva/index.html:548 — current */
.mapa-lienzo { position: relative; aspect-ratio: 600 / 620; transform-origin: 0 0; transition: transform 900ms var(--ease-salida); }

/* sitios/mente-efectiva/index.html:556-561 — current (inside the .pin-sede rule) */
  scale: var(--inv, 1); transform-origin: 50% 100%; transition: scale 900ms var(--ease-salida);
```

Issues:
- This is on-screen movement (the map travels from one place to another while staying visible), so it should use an ease-in-out curve. `--ease-salida` is an ease-out, which makes the pan lurch at the start and crawl at the end.
- 900ms is long for an action repeated several times per visit (people compare sedes). The pin labels and the side panel feel out of sync with the map.

## Target

Both transitions: **500ms**, `var(--ease-in-out)` = `cubic-bezier(0.77, 0, 0.175, 1)` (defined at `index.html:67`). The map and the pin counter-scale must share the exact same timing so the pins never visibly grow or shrink during the move.

```css
/* target — line 548 */
.mapa-lienzo { position: relative; aspect-ratio: 600 / 620; transform-origin: 0 0; transition: transform 500ms var(--ease-in-out); }

/* target — inside .pin-sede */
  scale: var(--inv, 1); transform-origin: 50% 100%; transition: scale 500ms var(--ease-in-out);
```

## Repo conventions to follow

- Curves are tokens on `:root` (`index.html:65-69`). `--ease-in-out` already exists and is used by the myth flip cards: `.giro .caras { … transition: transform 640ms var(--ease-in-out); }` (`index.html:462`). That is the exemplar for on-screen movement.

## Steps

1. In `sitios/mente-efectiva/index.html`, in the `.mapa-lienzo { … }` rule (around line 548), change `transition: transform 900ms var(--ease-salida);` to `transition: transform 500ms var(--ease-in-out);`.
2. In the `.pin-sede { … }` multi-line rule (around lines 556-561), change `transition: scale 900ms var(--ease-salida);` to `transition: scale 500ms var(--ease-in-out);`.

## Boundaries

- Do NOT change the zoom factor `z = 1.6`, the JS, the pin drop animation (`cae-pin`), or `.pin-sede .gota`.
- Do NOT add dependencies.
- If the quoted lines do not match (drift since commit `e5a7f4f`), STOP and report.

## Verification

- **Mechanical**: `grep -n "900ms var(--ease-salida)" sitios/mente-efectiva/index.html` no longer lists `.mapa-lienzo` or `.pin-sede`. No console errors.
- **Feel check**: open `#sedes`.
  - Tap Barranco → San Borja → Jesús María → Virtual using the tabs: the map glides with a soft start and a soft landing, in about half a second.
  - The pin labels keep the same size during the whole move (no breathing or pulsing).
  - Tap two tabs quickly in a row: the map retargets smoothly mid-move, with no jump back to the start (it is a CSS transition, so it should retarget).
  - DevTools Animations panel at 10%: the map and pin `scale` transitions start and end on the same frames.
- **Done when**: both transitions read `500ms var(--ease-in-out)` and the pan feels like one continuous glide.
