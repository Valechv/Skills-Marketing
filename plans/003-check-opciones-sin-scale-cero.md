# 003 — El check de las opciones no debe aparecer desde scale(0)

- **Status**: TODO
- **Commit**: e5a7f4f
- **Severity**: HIGH
- **Category**: Physicality & origin
- **Estimated scope**: 1 file (`sitios/mente-efectiva/index.html`), 2 CSS lines

## Problem

In step 1 of the questionnaire ("¿Para quién buscas ayuda?"), each option has a round marker that shows a white check when selected. The check grows from nothing:

```css
/* sitios/mente-efectiva/index.html:371 — current */
.opcion .marca svg { width: 14px; height: 14px; color: #fff; transform: scale(0); transition: transform 300ms var(--ease-salida); }
```

and the selected state (search for it) is:

```css
/* sitios/mente-efectiva/index.html — current, a few lines below 371 */
.opcion input:checked + label .marca svg { transform: scale(1); }
```

Nothing in the real world appears from a single point. `scale(0)` makes the check pop out of nowhere, and at 300ms it lags the tap. This is the selection feedback of the first question everyone answers.

## Target

Start from a visible, smaller check that is transparent, and resolve quickly with the strong ease-out:

```css
/* target — replaces line 371 */
.opcion .marca svg { width: 14px; height: 14px; color: #fff; opacity: 0; transform: scale(.6); transition: transform 160ms var(--ease-out), opacity 160ms var(--ease-out); }
```

```css
/* target — replaces the :checked rule */
.opcion input:checked + label .marca svg { opacity: 1; transform: scale(1); }
```

`var(--ease-out)` is `cubic-bezier(0.23, 1, 0.32, 1)`, already defined at `index.html:66`. 160ms is within the 100-160ms press-feedback budget.

## Repo conventions to follow

- Use the `var(--ease-out)` token, not `--ease-salida` and not a literal cubic-bezier.
- Exemplar of the same pattern (scale + opacity, never from zero): `.estrellas.esperando svg { opacity: .25; transform: scale(.7); }` (`index.html:275`).

## Steps

1. In `sitios/mente-efectiva/index.html`, replace the line `.opcion .marca svg { width: 14px; height: 14px; color: #fff; transform: scale(0); transition: transform 300ms var(--ease-salida); }` with the first target line, exactly.
2. Find the line `.opcion input:checked + label .marca svg { transform: scale(1); }` and replace it with the second target line, exactly.

## Boundaries

- Do NOT change `.opcion .marca` (the circle itself), `.opcion .ico`, or the label styles.
- Do NOT touch other `scale(` uses in the file.
- If either quoted line does not match (drift since commit `e5a7f4f`), STOP and report.

## Verification

- **Mechanical**: `grep -n "scale(0)" sitios/mente-efectiva/index.html` returns nothing. No console errors.
- **Feel check**: open `#encuentra` and tap each of the three options in step 1 (use "Volver" to come back).
  - The check appears immediately on tap and settles with no visible "growing from a dot".
  - DevTools Animations panel at 10%: the check starts at 60% size and transparent, and is fully visible by 160ms.
- **Done when**: no `scale(0)` remains and the check reads as instant, physical feedback.
