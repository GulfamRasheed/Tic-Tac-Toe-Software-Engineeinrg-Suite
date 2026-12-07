# UI/UX Prototypes — 2026-12-07

**Author:** Gulfam Rasheed, UI/UX Designer
**Status:** Ready for team review

## Prior style survey

Dated folders existing under `docs/ui-ux/` before today:

| Folder | Prototype styles used |
|---|---|
| `2026-11-25` | `prototype-01` — glassmorphism (frosted glass, dark gradient, 3×3); `prototype-02` — retro pixel / arcade (chunky ink borders, 4×4) |
| `2026-11-29` | `prototype-01` — Material Design (elevation, ripples, 3×3); `prototype-02` — pastel cute (soft rounded shapes, 4×4) |
| `2026-12-01` | `prototype-01` — dark neon (glow effects, monospace, 3×3); `prototype-02` — minimalist flat (white space, hairline rules, 4×4) |
| `2026-12-03` | `prototype-01` — brutalist (raw borders, hard offset shadows, 3×3); `prototype-02` — Art Deco (gold/navy geometry, 4×4) |

Neither of the two styles below repeats anything already used; the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Memphis (bold geometry, confetti shapes, hard outlines) | 3×3 |
| `prototype-02.html` | Neumorphism / soft UI (extruded shadows, monochrome surfaces) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Memphis (3×3)

- **Layout choices:** Single white card with a thick ink border and stacked hard offset shadows (blue under yellow). Top bar pairs a rotated yellow “Tic” chip title with a pink rotated style tag. Below: an ink-black turn banner with a red hard shadow and a bordered turn chip, a compact X/O legend, then the 3×3 board on a yellow diagonal-striped stage with ink-guttered cells. Actions row has Restart + Clear focus; a dashed rule separates the footnote. Win/draw feedback is a slightly rotated overlay card over the board only.
- **Color palette:** Cream page `#fdf6e3` with pure-CSS confetti dots/triangles (yellow `#ffd23f`, blue `#2ec4ff`, red `#ff3366`, pink `#ff8fab`, green `#3ddc84`); ink `#1a1a2e` for all outlines and hard shadows; white surfaces. X marks darkened cyan `#0077aa` with ink text-shadow; O marks deep pink-red `#d10040`; win cells fill yellow.
- **Typography:** Rounded-ish system stack (`"Trebuchet MS", "Arial Black", "Segoe UI", system-ui`). Heavy 900-weight uppercase for title, status, buttons and marks; 700-weight micro-labels with wide tracking; fluid `clamp()` sizing throughout. Playful rotated chips reinforce the Memphis tone.
- **Interaction states:** *Normal* — white cell with 4px ink border and hard offset shadow. *Hover* — green fill, lift `-3px` with deeper shadow. *Focus* — 4px red `:focus-visible` ring with offset, pink cell tint. *Active* — press into the surface (shadow collapses). *Selected/occupied* — mark in cyan/rose with ink text-shadow, cell disabled, clicks ignored. *Disabled* — all cells lock after game end; buttons drop to 45% opacity with `not-allowed` cursor; winning cells get a soft scale pulse.
- **Accessibility:** `role="status"` + `aria-live="polite"` on the turn banner plus a dedicated sr-only live region for turn/result announcements. Cells are native `<button>`s in a `role="grid"` with coordinate labels ("Row 2, column 3, empty/X"). Darkened X/O on tinted fills and ink-on-white exceed 4.5:1; yellow/red focus rings are high-contrast on white and ink. Overlay is `role="dialog" aria-modal="true"` and moves focus to **New game**; Escape restarts. Focus is visible on every control. `prefers-reduced-motion` disables pulse and transitions.
- **Responsive behavior:** Shell `max-width: 460px` with 16px page padding; board uses `aspect-ratio: 1/1` and `clamp()` type so cells stay square. At ≤380px shell/board padding, grid gaps, cell border width, button padding and shadow offsets shrink. Works down to ~320px width.
- **Question for the team:** Does the Memphis confetti background and rotated chips add enough personality without competing with the board for attention, or should the page ornaments be quieter so the grid stays the clear focal point?

---

## prototype-02.html — Neumorphism / Soft UI (4×4 variation)

- **Layout choices:** Centered soft-UI panel on a matching gray field (surface equals page background so only shadows define edges). Top-to-bottom: centered title with an inset pill tag, an inset turn-status bar with a raised player chip, a centered legend that states four-in-a-row, a recessed 4×4 board stage holding raised cells, a two-button raised actions row, and a muted footnote. Result feedback is a raised dialog card on a soft scrim over the board. Uses **four-in-a-row** win logic as the size variation.
- **Color palette:** Monochrome soft gray `#e4e9f0` for page and all surfaces; dual shadows — light `rgba(255,255,255,.85)` and dark `rgba(155,165,185,.7)` — create extrusion and inset states. Ink `#2b3442`, muted `#5a6575`; X indigo `#3555d9`, O rose `#c73050`, win mint `#0f7a60` on `#d9f5ec`. No borders and no saturated page background — depth comes only from shadow direction.
- **Typography:** Neutral system sans (`"Segoe UI", "Helvetica Neue", Arial, system-ui`). 700–800 weights for title, status and marks; uppercase tracked micro-labels (0.68–0.74rem) for tag, status label, legend and buttons; fluid `clamp()` sizing. Calm, product-UI tone.
- **Interaction states:** *Normal* — raised cell (outward dual shadow). *Hover* — indigo tint on empty cells, slight lift `-2px`, deeper shadow. *Focus* — 3px indigo `:focus-visible` ring with 3px offset on every control. *Active* — scale `.97` and flip to inset (pressed-into-surface) shadow. *Selected/occupied* — mark in indigo/rose, cell switches to inset (pressed) shadow, disabled, clicks ignored. *Disabled* — cells lock after game end; buttons drop to 45% opacity; winning four cells take mint fill with a reduced-motion-safe soft pulse. Overlay dialog receives focus on **Play again**; Escape restarts.
- **Accessibility:** Turn bar is `role="status"` + `aria-live="polite"` with a visible player chip and an sr-only live region also announcing turns/results. Decorative chip/legend marks are `aria-hidden`. Cells are keyboard-reachable native buttons in a `role="grid"` with coordinate labels ("Row 3, column 2, empty"). Ink `#2b3442` on `#e4e9f0` and indigo/rose marks on the same surface exceed 4.5:1 (large bold marks also clear 3:1); the indigo focus ring is high-contrast on the gray field. Dialog is `aria-modal="true"` with focus management. `prefers-reduced-motion` disables the win pulse and transitions.
- **Responsive behavior:** Shell `max-width: 480px` with 16px page padding; 4-column grid with `aspect-ratio: 1/1` cells and `clamp()` mark size. At ≤380px card padding, grid gap (to 7px), cell radius, status padding and button padding shrink; legend wraps. Usable at 320px width.
- **Question for the team:** Is the borderless monochrome soft-UI depth readable enough on low-quality or high-glare mobile screens, or do the extruded shadows need a subtle hairline border as a fallback definition?
