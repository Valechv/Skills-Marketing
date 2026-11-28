# 001 — Quitar el doble suavizado de la inclinación 3D de las tarjetas

- **Status**: TODO
- **Commit**: e5a7f4f
- **Severity**: HIGH
- **Category**: Performance / Interruptibility
- **Estimated scope**: 1 file (`sitios/mente-efectiva/index.html`), ~3 CSS lines

## Problem

The team cards (`.terapeuta`) and the home entry cards (`.acceso`) get a JS-driven 3D tilt. The JS already smooths every frame with a lerp (factor `.12`) inside `requestAnimationFrame` and writes `card.style.transform` each frame:

```js
/* sitios/mente-efectiva/index.html:1639-1645 — current */
card.classList.add("inclina");
…
card.style.transform = `perspective(900px) rotateX(${ax.toFixed(2)}deg) rotateY(${ay.toFixed(2)}deg) translateY(${(-alift).toFixed(2)}px)`;
…
else { activo = false; if (!lift) card.style.transform = ""; }
```

But both card types also declare a CSS transition on `transform`:

```css
/* sitios/mente-efectiva/index.html:481-484 — current */
.terapeuta {
  background: var(--blanco); border-radius: var(--radio-s); padding: 26px; display: flex; flex-direction: column; gap: 16px;
  box-shadow: 0 0 0 1px rgba(15,69,83,.07); transition: transform var(--t-medio) var(--ease-salida), box-shadow var(--t-medio);
}

/* sitios/mente-efectiva/index.html:314 — current (end of the rule) */
.acceso { … box-shadow: 0 0 0 1px rgba(15,69,83,.07); transition: transform var(--t-medio) var(--ease-salida), box-shadow var(--t-medio); }
```

`--t-medio` is `420ms`. Every frame the JS writes a new transform, the CSS transition retargets and starts a fresh 420ms tween, so the card trails the cursor by roughly half a second. The tilt feels rubbery and disconnected from the pointer, which defeats its purpose. Two smoothing layers on one property is the bug.

The class `.inclina` is only added by JS when the device has a fine pointer and reduced motion is off (`index.html:1616` defines `conMouse`; the class is added at line 1639). On touch devices and under reduced motion, the CSS hover lift (`index.html:485`, gated by `@media (hover: hover) and (pointer: fine)`) and the transition remain the only motion, and they are fine.

## Target

When a card has the `.inclina` class, the CSS must not transition `transform`; only `box-shadow` keeps its transition. The JS lerp remains the single source of smoothing.

```css
/* target — add right after the existing `.inclina > * { … }` rule (index.html:269) */
.terapeuta.inclina, .acceso.inclina { transition: box-shadow var(--t-medio); }
```

Specificity check: `.terapeuta.inclina` (two classes) beats `.terapeuta` (one class) regardless of source order, so this override wins over lines 481-484 and line 314.

## Repo conventions to follow

- All CSS lives in the single `<style>` block of `sitios/mente-efectiva/index.html`. Motion tokens are CSS custom properties on `:root` (`index.html:65-72`), e.g. `--t-medio: 420ms;`.
- The tilt block's existing CSS is at `index.html:266-271` (comment `/* Tarjetas con inclinación 3D y brillo que sigue al cursor (solo mouse) */`). Put the new rule there.

## Steps

1. In `sitios/mente-efectiva/index.html`, find the line `.inclina > * { position: relative; z-index: 1; }` (around line 269).
2. Insert directly below it:
   ```css
   .terapeuta.inclina, .acceso.inclina { transition: box-shadow var(--t-medio); }
   ```
3. Do not change anything else.

## Boundaries

- Do NOT touch the JS tilt code (`index.html` around lines 1630-1660).
- Do NOT change `.terapeuta` or `.acceso` base rules, the hover rule at line 485, or any other selector.
- Do NOT add dependencies.
- If the lines quoted above do not match what you find (drift since commit `e5a7f4f`), STOP and report.

## Verification

- **Mechanical**: open the file in a browser with no console errors. In DevTools, select a `.terapeuta` card on a desktop viewport and confirm its computed `transition` is `box-shadow 0.42s ease` (the `transform` part is gone). On a 390px mobile emulation (no `.inclina` class), confirm the computed transition still includes `transform`.
- **Feel check**: open `#equipo` on a desktop with a mouse.
  - Move the cursor quickly across a card: the tilt follows the cursor with a short, springy catch-up (about 150-250ms), not a half-second lag.
  - Move the cursor out: the card settles back flat smoothly, without a jump.
  - Repeat on the home "Conócenos con calma" cards (`.acceso`).
  - In DevTools, Animations panel at 10%: no CSS transition entries appear for `transform` on the card while hovering.
- **Done when**: the override rule exists, the computed transition on `.inclina` cards excludes `transform`, and the tilt visibly tracks the cursor.
