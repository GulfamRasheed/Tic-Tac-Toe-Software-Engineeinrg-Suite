# UI/UX Prototypes — 2026-12-03

**Author:** Gulfam Rasheed, UI/UX Designer  
**Status:** Ready for team review

## Prior style survey

Dated folders existing under `docs/ui-ux/` before today:

| Folder | Prototype styles used |
|---|---|
| `2026-11-25` | `prototype-01` — glassmorphism (frosted glass, dark gradient, 3×3); `prototype-02` — retro pixel / arcade (chunky ink borders, 4×4) |
| `2026-11-29` | `prototype-01` — Material Design (elevation, ripples, 3×3); `prototype-02` — pastel cute (soft rounded shapes, 4×4) |
| `2026-12-01` | `prototype-01` — dark neon (glow effects, monospace, 3×3); `prototype-02` — minimalist flat (white space, hairline rules, 4×4) |

Neither of the two styles below repeats anything already used; the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Brutalist (raw borders, hard offset shadows, acid accents) | 3×3 |
| `prototype-02.html` | Art Deco (gold/navy geometry, elegant serif, deco frame) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Brutalist (3×3)

- **Layout choices:** Single hard-edged white card with a 4px black border and 8px offset drop shadow. Top-to-bottom: black title banner with acid-yellow type, a row pairing a bold turn banner (acid for X, hot pink for O) with a monospace legend, a full-bleed 3×3 board formed by black grid gutters, then a two-button action row (Restart + Clear focus) and a Courier footnote. Win/draw feedback is a bordered overlay card centered over the board only.
- **Color palette:** Paper `#f2efe6` with faint ruled lines; ink `#0a0a0a` for all borders and hard shadows; acid `#d8ff00` for X-turn banner and win cells; hot pink `#ff2e88` for O marks and O-turn banner; electric blue `#0057ff` for X marks and primary buttons; white surfaces `#ffffff`. No soft blur, no gradients on surfaces — contrast and shadow do the work.
- **Typography:** Heavy grotesque stack (`"Arial Black", "Helvetica Neue", Arial`) for title, status, buttons and marks (900 weight); `"Courier New"` for tag, legend, footnote and overlay detail. Uppercase throughout with tight-to-medium letter-spacing — loud, utilitarian tone.
- **Interaction states:** *Normal* — white cell, 1px visual separation via black gutters, default cursor. *Hover* — acid fill, hard `translate(-2px,-2px)` shift with 4px offset shadow, stepped (no-smooth) transition. *Focus* — 4px blue `:focus-visible` ring drawn inside the cell (`outline-offset: -6px`) so the grid edge stays intact. *Active* — press into the surface (`translate(2px,2px)`, shadow removed). *Selected/occupied* — mark rendered in blue (X) or pink (O), cell disabled, further clicks ignored. *Disabled* — all cells lock after game end; buttons drop to 45% opacity with `not-allowed` cursor; winning cells use a hard blink (`steps(2)`).
- **Accessibility:** `role="status"` + `aria-live="polite"` on the turn banner plus a dedicated sr-only live region for turn/result announcements. Cells are native `<button>`s in a `role="grid"` with coordinate labels ("Row 2, column 3, empty/X"). Blue `#0057ff` on white and pink `#ff2e88` on white exceed 4.5:1 for large marks; black-on-acid and white-on-ink pairings are very high contrast. Overlay is `role="dialog" aria-modal="true"` and moves focus to **New game**; Escape restarts. Focus is visible on every control. `prefers-reduced-motion` disables blink and transitions.
- **Responsive behavior:** Shell `max-width: 440px` with 16px page padding; board uses `aspect-ratio: 1/1` and `clamp()` type so cells stay square and type scales down. At ≤380px shell padding, banner padding, button padding and shadow offsets shrink. Works down to ~320px width.
- **Question for the team:** Is the stepped hover/blink (hard, no easing) true to brutalist intent and readable in play, or does it feel like a rendering glitch and should easing be softened?

---

## prototype-02.html — Art Deco (4×4 variation)

- **Layout choices:** Centered “deco plate” on a deep navy field: gold diamond rule, serif title with tracked subtitle, a status row pairing a diamond-chip turn panel with a navy meta block (mode + board size), a gold-framed 4×4 board on a navy inset stage, then a two-button actions row and a legend line. The board uses **four-in-a-row** win logic as the size variation. Result feedback sits in a gold double-frame dialog over the board.
- **Color palette:** Navy `#0b1d36` / deep navy `#071426` field and chrome; gold `#d4af37` and soft gold `#e8c96a` for rules, frames, focus and win cells; cream `#f7f1e3` surfaces and panel text; X navy `#0b1d36`, O burgundy `#8a1538`; cream-dim `#ebe2cf` for empty chip state. Subtle radial gold glow at the top of the page background only.
- **Typography:** Classical serif stack (`"Palatino Linotype", Palatino, "Book Antiqua", Georgia`) throughout. Title in 600 weight with 0.22em tracking (uppercase); micro-labels at 0.62–0.72rem with 0.16–0.28em tracking; buttons uppercase serif with wide tracking inside an inner gold hairline (`::after`). Marks are 700-weight serif glyphs sized with `clamp()`.
- **Interaction states:** *Normal* — cream gradient cell with faint gold hairline border. *Hover* — warmer gold-tinted gradient, solid gold border, lift `-2px` with a soft drop shadow. *Focus* — 3px gold `:focus-visible` ring with 2px offset on every control. *Active* — `translateY(1px)`, shadow removed. *Selected* — mark in navy (X) or burgundy (O), cell disabled, clicks ignored. *Disabled* — cells lock after game end; buttons drop to 40% opacity; winning four cells get a gold gradient fill with a repeating inset gold ring (`deco-pulse`). Overlay dialog receives focus on **Play again**; Escape restarts.
- **Accessibility:** Turn panel is `role="status"` + `aria-live="polite"` with a visible “Player X/O” value and a decorative diamond chip (`aria-hidden`); an sr-only live region also announces turns/results. Cells are keyboard-reachable native buttons in a `role="grid"` with coordinate labels ("Row 3, column 2, empty"). Navy on cream and burgundy on cream exceed 4.5:1; gold focus rings are high-contrast on navy and cream. Dialog is `aria-modal="true"` with focus management. `prefers-reduced-motion` disables the win pulse and transitions.
- **Responsive behavior:** Shell `max-width: 460px` with 14–18px page padding; 4-column grid with `aspect-ratio: 1/1` cells and `clamp()` mark size. At ≤380px card padding, grid gap (to 4px), chip size and button padding shrink; the meta block stacks full-width in a row layout. Overlay inset tightens. Usable at 320px width.
- **Question for the team:** Does the gold-on-navy deco framing (rules, diamond chip, double-frame dialog) read as premium and intentional at mobile size, or is it too ornamental next to the plainer earlier prototypes and should ornamentation be dialed back?
