# 002 — Hacer rápidos e interrumpibles los pasos del cuestionario

- **Status**: TODO
- **Commit**: e5a7f4f
- **Severity**: HIGH
- **Category**: Purpose & frequency / Easing & duration / Interruptibility
- **Estimated scope**: 1 file (`sitios/mente-efectiva/index.html`), 4 CSS lines + 1 JS value

## Problem

The questionnaire ("Encuentra a tu psicólogo/a") is the conversion flow. A person goes through 4-5 step changes in one sitting, and can go back and forth with "Volver" and "Cambiar". Each step change currently costs almost a second:

1. After choosing a single-answer option, the code waits **380ms** before advancing:
   ```js
   /* sitios/mente-efectiva/index.html:1478 — current */
   setTimeout(() => irA(actual + 1), reducido ? 0 : 380);
   ```
2. The new step then enters over **480ms** with a 32px slide, via keyframes:
   ```css
   /* sitios/mente-efectiva/index.html:352-355 — current */
   .paso.entrando { animation: pasoEntra 480ms var(--ease-salida) both; }
   .paso.entrando-atras { animation: pasoEntraAtras 480ms var(--ease-salida) both; }
   @keyframes pasoEntra { from { opacity: 0; transform: translateX(32px); } to { opacity: 1; transform: none; } }
   @keyframes pasoEntraAtras { from { opacity: 0; transform: translateX(-32px); } to { opacity: 1; transform: none; } }
   ```

That is about 860ms per step, well over the 300ms UI budget for a repeated action, and the 32px travel makes the panel feel heavy. The same `pasoEntra` keyframe is reused by the summary rows (`index.html:421`) and the map side panel (`index.html:584`), which also repeat within a visit.

## Target

- Step enter: **240ms**, curve `var(--ease-out)` (already defined as `cubic-bezier(0.23, 1, 0.32, 1)` at `index.html:66`), travel **16px**. Direction still follows the action (forward from the right, back from the left).
- Auto-advance delay: **200ms**. That is long enough to see the selected state confirm, short enough not to feel like waiting.

```css
/* target — replaces index.html:352-355 */
.paso.entrando { animation: pasoEntra 240ms var(--ease-out) both; }
.paso.entrando-atras { animation: pasoEntraAtras 240ms var(--ease-out) both; }
@keyframes pasoEntra { from { opacity: 0; transform: translateX(16px); } to { opacity: 1; transform: none; } }
@keyframes pasoEntraAtras { from { opacity: 0; transform: translateX(-16px); } to { opacity: 1; transform: none; } }
```

```js
/* target — replaces index.html:1478 */
setTimeout(() => irA(actual + 1), reducido ? 0 : 200);
```

Keyframes are acceptable here: `irA()` hides the previous step (`hidden`) and restarts the class on the new one (`void visible.offsetWidth` at `index.html` inside `function irA`), so there is never a half-finished step to retarget. The interruption problem was the long duration; at 240ms a fast double-tap simply shows the next step quickly.

## Repo conventions to follow

- Curves are tokens on `:root` (`index.html:65-69`). Use `var(--ease-out)`, not a literal cubic-bezier and not `--ease-salida`.
- Exemplar of the target curve in use: `.listo .entra { transition: opacity 600ms var(--ease-out), … }` (`index.html:182`).

## Steps

1. In `sitios/mente-efectiva/index.html`, replace the four lines quoted in Problem point 2 (around lines 352-355) with the four target CSS lines above, exactly.
2. Find the line `setTimeout(() => irA(actual + 1), reducido ? 0 : 380);` (around line 1478) and change `380` to `200`. Change nothing else on that line.

## Boundaries

- Do NOT change `function irA`, the summary rendering, or the map panel code. The summary rows and map panel use `pasoEntra` too; they will become faster as well, which is intended.
- Do NOT change the progress bar transition (`.barra span`, `index.html:346`).
- Do NOT add dependencies.
- If the quoted lines do not match (drift since commit `e5a7f4f`), STOP and report.

## Verification

- **Mechanical**: no console errors. `grep -n "pasoEntra 240ms" sitios/mente-efectiva/index.html` returns one line and `grep -n "reducido ? 0 : 200" sitios/mente-efectiva/index.html` returns one line.
- **Feel check**: open `#encuentra`.
  - Tap "Para mí": the selection lights up, and the next step appears in about 0.2s. It should feel like it "keeps up" with you.
  - Tap "Volver" and "Siguiente" quickly 5 times: no visible lag or stacking, and the slide direction always matches the button.
  - Finish to the summary: the rows cascade in quickly.
  - DevTools Animations panel at 10%: the step slides 16px (not 32) and is fully opaque at 240ms.
  - Rendering panel → emulate `prefers-reduced-motion: reduce`: steps change instantly with no waiting.
- **Done when**: both values are changed and a full run of the questionnaire takes noticeably less time between steps.
