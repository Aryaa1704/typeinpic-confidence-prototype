# TypeInPic — "Confidence-First" Studio Guardrails (Task 4 Prototype)

Interactive frontend prototype demonstrating concrete fixes for three high-impact issues uncovered during the TypeInPic Product & QA Investigation:

1. **Inpaint Mask Padding (`-2px` to `+8px`) + 1-Click Spot-Clean Brush (`STUD-01`):**
   Eliminates leftover glyph edges (e.g., the un-erased `O` curve from `ESPRESSO` behind `MATCHA`) and neighbor chalk bleed without spending an extra credit.
2. **Serif/Sans-Aware Font Matching + Low-Confidence Guardrail (`STUD-03`):**
   Prevents silent `Inter 400` / `Oswald 24%` mismatches on serif headlines by running a serif/sans pre-classifier and surfacing honest fallback suggestions when confidence is `<50%`.
3. **Resilient `POST /api/share` Error Toast + Retry (`STUD-04`):**
   Replaces silent `HTTP 500` failures with an actionable toast notification and one-click retry.

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder with:

```bash
npx serve .
```
