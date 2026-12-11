# UI/UX Prototypes — 2026-12-11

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
| `2026-12-07` | `prototype-01` — Memphis (bold geometry, confetti shapes, 3×3); `prototype-02` — neumorphism / soft UI (extruded shadows, monochrome, 4×4) |

Neither of the two styles below repeats anything already used; the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Hand-drawn sketchbook (wobbly ink borders, sticky notes, ruled-paper page) | 3×3 |
| `prototype-02.html` | Retrowave sunset (sunset gradient, perspective grid, neon glow, chrome title) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Hand-drawn sketchbook (3×3)

- **Layout choices:** A single "sketchbook page" card with irregular hand-drawn borders (asymmetric `border-radius` ink outlines and a soft pencil shadow) on a faint ruled-paper background. Top row pairs a wavy-underlined title with a rotated blue "sketchbook / 3×3" tag. Below: a yellow sticky-note turn indicator (with a tape strip detail) rotated half a degree, an X/O ink legend, then the 3×3 board on a slightly darker paper stage where every cell is its own sketched box with tiny random rotations. Actions row has New game + Clear focus; a dashed pencil rule separates the footnote. Win/draw feedback is a taped sticky-note dialog over the board only.
- **Color palette:** Ruled paper `#fdfbf3` with stage `#f6f1e3`; ink `#2b2a26` for all outlines, pencil gray `#6f6a5e` for secondary text; sticky yellow `#fff3a8`, sticky blue `#cdeffd`; highlighter yellow `#ffe680` for hover/win; X blue ink `#2a5db0`, O red ink `#d64541`; focus blue `#1a73e8`.
- **Typography:** Handwriting system stack (`"Segoe Print", "Comic Sans MS", "Bradley Hand", "Chalkboard SE", cursive`) with 700 weights, wavy/dotted `text-decoration` for headings and micro-labels, and fluid `clamp()` sizing. Casual notebook tone without any web fonts.
- **Interaction states:** *Normal* — paper cell with 3px ink sketch border and a ±0.5° wobble. *Hover* — highlighter-yellow wash, cell straightens and scales 1.03. *Focus* — 3px blue `:focus-visible` ring with 3px offset plus a light blue tint. *Active* — scale 0.96 press. *Selected/occupied* — mark in blue/red ink with a 1px offset ink text-shadow, cell disabled, clicks ignored. *Disabled* — all cells lock after game end; buttons drop to 45% opacity with `not-allowed` cursor; winning cells get a highlighter fill with a gentle ±1° "scribble" pulse.
- **Accessibility:** `role="status"` + `aria-live="polite"` on the sticky-note turn indicator plus a dedicated sr-only live region for turn/result announcements. Cells are native `<button>`s in a `role="grid"` with coordinate labels ("Row 2, column 3, empty/X"). Blue/red ink on paper exceeds 4.5:1; the blue focus ring is high-contrast on paper and on the yellow highlighter tint. Overlay is `role="dialog" aria-modal="true"` and moves focus to **Draw again**; Escape restarts. Every control has a visible focus state; `prefers-reduced-motion` disables the scribble pulse and transitions. Decorative tape/doodle elements are CSS-only and non-interactive.
- **Responsive behavior:** Shell `max-width: 460px` with 16px page padding; board uses `aspect-ratio: 1/1` and `clamp()` type so cells stay square. At ≤380px shell/board padding and grid gaps shrink, cell borders drop to 2px, mark type scales down, and the corner doodles hide. Works down to ~320px width.
- **Question for the team:** Does the wobbly hand-drawn treatment (rotated cells, irregular borders, dotted underlines) still feel precise enough for a game UI, or do the sketch imperfections need to be dialed back so the board reads as more "finished"?

---

## prototype-02.html — Retrowave sunset (4×4 variation)

- **Layout choices:** Full-bleed sunset scene (fixed gradient sky) with a striped retro sun rising behind the page and a perspective neon floor grid along the bottom. On top sits a dark translucent panel with a cyan hairline border and magenta outer glow. Top bar pairs a chrome-gradient italic title with a skewed cyan "retrowave / 4×4" tag. Below: a magenta-bordered neon status bar with a glowing turn chip, a cyan/magenta legend that states four-in-a-row, a 4×4 board rendered as a dark stage with cyan grid cells, a two-button actions row, and a uppercase footnote. Result feedback is a magenta/cyan-shadowed dialog card over the board. Uses **four-in-a-row** win logic as the size variation.
- **Color palette:** Night `#1b0b3a` / deep purple `#2d1055` in the sky gradient sinking into magenta `#b0356e`; neon accents magenta `#ff2e97`, cyan `#00e5ff`, orange `#ff9e00`, sun yellow `#ffe066`; panel `rgba(16,6,40,.82)` with cream `#fff1e0` text and muted lavender `#cbb7ee` for secondary text. X marks glowing cyan, O marks glowing pink `#ff7ac2`, win cells orange glow; focus yellow `#ffe066`.
- **Typography:** Bold italic system sans (`Verdana, "Segoe UI", Geneva, Tahoma`) — uppercase, wide tracking, skewed tag chips, and a chrome `background-clip: text` gradient title (solid `#ffe066` fallback via `@supports`). Deliberately not monospace to stay distinct from the dark-neon prototype; fluid `clamp()` sizing throughout.
- **Interaction states:** *Normal* — dark purple cell with cyan hairline border. *Hover* — cyan tint fill, bright cyan border and a cyan outer glow. *Focus* — 3px yellow `:focus-visible` ring with 2px offset plus warm tint (yellow reads clearly on the dark field). *Active* — scale 0.95 press. *Selected/occupied* — mark in cyan/pink with a matching neon text-shadow, cell disabled, clicks ignored. *Disabled* — cells lock after game end; buttons drop to 45% opacity; winning four cells take an orange fill with an alternating neon glow pulse. Buttons invert to solid cyan/orange on hover.
- **Accessibility:** Turn bar is `role="status"` + `aria-live="polite"` with a visible glowing player chip and a sr-only live region also announcing turns/results. Cells are keyboard-reachable native buttons in a `role="grid"` with coordinate labels ("Row 3, column 2, empty"). Cream on the dark panel and cyan/pink marks on dark cells exceed 4.5:1 (large bold marks also clear 3:1); the yellow focus ring is high-contrast on every dark surface. Overlay dialog is `aria-modal="true"` with focus management (focus lands on **Play again**, Escape restarts). Decorative sun/grid are pure CSS with `pointer-events: none`. `prefers-reduced-motion` disables the win glow pulse and transitions.
- **Responsive behavior:** Shell `max-width: 470px` with 16px page padding; 4-column grid with `aspect-ratio: 1/1` cells and `clamp()` mark size so each square stays tappable. At ≤380px shell padding, grid gap (to 5px), cell borders, status padding and button padding shrink; glow shadows reduce to keep text crisp. Sun opacity drops slightly behind the panel. Usable at 320px width.
- **Question for the team:** Is the decorative scene (striped sun + perspective floor grid + glow effects) worth the visual noise on small screens, or should the background ornaments be simplified/removed below a certain width so the 4×4 board stays the clear focus?
