# UI/UX Prototypes — 2026-12-01

**Author:** Gulfam Rasheed, UI/UX Designer
**Status:** Ready for team review

## Prior style survey

Dated folders existing under `docs/ui-ux/` before today:

| Folder | Prototype styles used |
|---|---|
| `2026-11-25` | `prototype-01` — glassmorphism (frosted glass, dark gradient, 3×3); `prototype-02` — retro pixel / arcade (chunky ink borders, 4×4) |
| `2026-11-29` | `prototype-01` — Material Design (elevation, ripples, 3×3); `prototype-02` — pastel cute (soft rounded shapes, 4×4) |

Neither of the two styles below repeats anything already used; the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Dark neon (glow effects, monospace, near-black background) | 3×3 |
| `prototype-02.html` | Minimalist flat (white space, hairline rules, no shadows) | 4×4 variation |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Dark Neon (3×3)

- **Layout choices:** Centered single-column shell: glowing title block, one glass-dark panel holding a pill-style turn indicator, the 3×3 grid, a **Restart** button row, and an X/O legend. The result overlay is absolutely positioned over the board only, so the status pill and legend remain visible behind it.
- **Color palette:** Near-black background `#06060f` → `#0c0c1d` with radial cyan `rgba(0,245,255,.12)` and magenta `rgba(255,61,242,.12)` glows; panel `rgba(14,16,34,.85)`; hairline borders `#1e2240`; X neon cyan `#00f5ff`, O neon magenta `#ff3df2`, win highlight neon yellow `#ffe066`; muted text `#9aa3d0`.
- **Typography:** Monospace stack (`Consolas, "SF Mono", ui-monospace, Menlo`). Uppercase, wide letter-spacing (`.18em–.32em`) for headings, status and buttons reinforces the terminal/neon tone; marks are 700-weight and fluidly sized with `clamp(1.8rem, 11vw, 3rem)`.
- **Interaction states:** *Normal* — dark inset cell with hairline border. *Hover* — cyan tint fill, cyan border, `translateY(-2px)`. *Focus* — 3px yellow `:focus-visible` ring with 3px offset. *Active* — press-in `scale(.97)`. *Selected* — mark rendered in cyan/magenta with matching glow, cell disabled, further clicks ignored. *Disabled* — all cells locked after game end (default cursor); Restart stays enabled; winning three cells get an amber glow and a reduced-motion-safe brightness pulse.
- **Accessibility:** `role="status"` + `aria-live="polite"` announces every turn change and the final result. Cells are native `<button>`s in a `role="grid"` with coordinate labels ("Row 2, column 3, empty"). Cyan/magenta/yellow on near-black all exceed 4.5:1; the overlay moves focus to its **New Game** button and focus returns to the first cell after restart. `prefers-reduced-motion` disables pulse and transitions.
- **Responsive behavior:** Shell `max-width: 440px` with 16px page padding; grid cells use `aspect-ratio: 1/1` and `clamp()` type, so the board stays square at any width. At ≤380px panel padding, grid gaps and button padding shrink. Usable down to 320px width.
- **Question for the team:** Do the neon glows feel energetic or distracting during normal play — would a calmer "glow only on the winning line" rule read better?

---

## prototype-02.html — Minimalist Flat (4×4 variation)

- **Layout choices:** Editorial column: full-width header separated by a solid black rule, then a white card with a plain-text turn line (no pill or chip), the 4×4 board rendered as a hairline grid, a single solid **New Game** button, and a text legend. The board uses **four-in-a-row** win logic as the size variation. The result appears in a bordered flat overlay centered on the board.
- **Color palette:** Paper `#fafafa`, surface `#ffffff`, ink `#111111`, muted `#6b6b6b`, hairlines `#e6e6e6`; X rose `#d6336c`, O teal `#0b7285`, win cell amber tint `#fff3bf` with `#f59f00` inset rule, focus teal `#0b7285`. No gradients, no shadows — contrast and rules do all the work.
- **Typography:** Neutral grotesque stack (`"Helvetica Neue", Helvetica, Arial, "Segoe UI", system-ui`). Light-weight (300) title with a bold (700) "4×4" accent, 700-weight marks, uppercase micro-labels at 0.68–0.78rem with wide tracking for status, buttons and footer.
- **Interaction states:** *Normal* — white cell, no border (the grid gap forms the rule). *Hover* — subtle `#f0f0f0` fill. *Focus* — 3px teal ring drawn *inside* the cell (`outline-offset: -3px`) so the grid rhythm is never broken. *Active* — `scale(.96)`. *Selected* — mark in rose/teal, bold, cell disabled, clicks ignored. *Disabled* — all cells locked after game end; winning four cells get the amber tint + inset rule; Restart buttons keep full hover states.
- **Accessibility:** `role="status"` + `aria-live="polite"` for turn/result announcements; cells are keyboard-reachable native buttons in a `role="grid"` with coordinate labels ("Row 3, column 2, empty"). Rose/teal on white are ≥ 4.5:1 and marks are large-bold (≥3:1); ink-on-white is maximum contrast. Overlay focuses **New Game**, focus returns to the first cell after restart, and `prefers-reduced-motion` disables transitions.
- **Responsive behavior:** Shell `max-width: 460px` with 16px padding; 4-column grid with `aspect-ratio` cells and `clamp()` type keeps cells square at any width. At ≤380px card padding, grid gap (down to 4px) and button padding shrink. Works at 320px width.
- **Question for the team:** Is the deliberately restrained flat style (no color outside the marks and win state) enough to guide the eye, or does the board need a stronger accent to signal whose turn it is?
