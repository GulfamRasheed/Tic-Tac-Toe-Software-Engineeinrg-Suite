# UI/UX Prototypes — 2026-12-18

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
| `2026-12-07` | `prototype-01` — Memphis (bold geometry, confetti shapes, 3×3); `prototype-02` — neumorphism / soft UI (extruded monochrome shadows, 4×4) |
| `2026-12-11` | `prototype-01` — hand-drawn sketchbook (wobbly ink, sticky notes, 3×3); `prototype-02` — retrowave sunset (sunset gradient, neon glow, 4×4) |
| `2026-12-14` | `prototype-01` — Bauhaus geometric modernist (primary color blocks, 3×3); `prototype-02` — Y2K chrome (glossy metallic gradient, 4×4) |

Neither of the two styles below repeats anything already used, and the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Comic book / pop art (halftone dots, outlined display type, speech bubble, starburst) | 3×3 |
| `prototype-02.html` | Moroccan tile mosaic (arched plaque, grout grid, jewel tones, gold filigree) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Comic book pop art (3×3)

- **Layout choices:** A single white comic panel (5px ink border, hard offset shadow) centered on a halftone-dot page. Top-to-bottom: a tilted pink "Pop-art edition" tag, an outlined display title, a speech-bubble turn indicator with a tail and a player chip, the 3×3 board drawn as black-guttered panels, a three-part legend row, a centered **Restart** button, and a footnote. A rotated "3×3" sticker breaks the panel corner (hidden on small screens). Win/draw feedback is a modal overlay on the card with a yellow starburst behind a slightly rotated result card.
- **Color palette:** Paper `#fffdf6` with black halftone dots; ink `#111111` for all borders, outlines and hard shadows; comic red `#e8112d` (X, title fill), comic blue `#0f4bd8` (O, focus ring), signal yellow `#ffd400` (buttons, hover, win cells), hot pink `#ff2e88` (tag, kicker badge, draw title); white surfaces; muted `#444444`/`#555555` for secondary text.
- **Typography:** Display stack `Impact, "Arial Black", "Franklin Gothic Heavy"` for title, marks, status and buttons (uppercase, tight tracking); UI stack `"Trebuchet MS", "Segoe UI", system-ui` for legend/footnote. Title uses layered ink text-shadows to fake a comic outline with a yellow drop; marks get a 2px ink offset shadow; fluid `clamp()` sizing throughout.
- **Interaction states:** *Normal* — white panel cell, default cursor. *Hover* — yellow fill + 3px inset ink frame + slight scale. *Focus* — 4px blue `:focus-visible` ring drawn inside the cell (`outline-offset: -5px`) so the grid frame stays intact; buttons get a 4px blue ring with offset. *Active* — cell compresses to `.96`; button presses into its hard shadow. *Selected/occupied* — mark rendered in red/blue with ink shadow, cell marked `aria-disabled` (stays focusable, clicks ignored). *Disabled* — after game end every cell is `aria-disabled` (cursor default, hover suppressed); the yellow status band flips to a "result" reading; winning three cells fill yellow and pulse.
- **Accessibility:** Status uses `role="status"` + `aria-live="polite"` for turn changes and results; cells are native `<button>`s inside `role="grid"` / `role="row"` with coordinate labels ("Row 2, column 3, empty/X"). Red on white ≈ 4.6:1 and blue on white ≈ 7:1 (large bold marks clear 3:1); ink-on-white and black-on-yellow pairings exceed 4.5:1; pink badges use ink text (≈ 5.4:1). Occupied cells use `aria-disabled` rather than the `disabled` attribute so keyboard focus is never dropped mid-move. The result overlay is `role="dialog" aria-modal="true"`, moves focus to **Play again**, traps Tab, and Escape restarts. `prefers-reduced-motion` disables the pop pulse and transitions.
- **Responsive behavior:** Card is `max-width: 460px` with fluid page padding; board rows are flex rows with `aspect-ratio: 1/1` cells so the board stays square; all type uses `clamp()`. At ≤430px the corner sticker hides; at ≤400px card/board shadows and gaps shrink, status and button padding step down, and the legend centers. Works down to 320px width.
- **Question for the team:** Does the full-card starburst overlay (dramatic, blocks the final board) beat a lighter in-board result panel, or should the celebration shrink so the completed line stays visible behind it?

---

## prototype-02.html — Moroccan tile mosaic (4×4 variation)

- **Layout choices:** An arched cream plaque (large top radii, 4px ink border, inner gold keyline) floating on a teal lattice-tiled page. Top-to-bottom: a centered kicker with gold diamond ornaments, a tracked serif title, a diamond rule separator, a bordered turn band with a rotated diamond player chip, the 4×4 board rendered as grout-separated tiles (empty tiles show a faint diamond motif), a centered legend, a pill **New game** button, and a footnote. The board uses **four-in-a-row** win logic as the size variation. Win/draw feedback is a gold starburst-backed dialog on a deep-teal scrim over the plaque.
- **Color palette:** Page teal `#0d3540` with white/gold diagonal lattice tiles; cream surface `#faf3e6`; ink `#12333b` for borders, type and focus; grout `#e7d8bd`; gold `#e8a33d` / `#f6c453` (keyline, ornaments, buttons, win tiles); X terracotta `#b23a2e` (≈ 5.4:1 on cream), O cobalt `#1d5fa8` (≈ 5.9:1 on cream); muted teal-gray `#4a6a73` (≈ 5.3:1 on cream).
- **Typography:** Serif display stack `Georgia, "Times New Roman"` for title, marks, dialog heading (uppercase, wide `letter-spacing`); UI stack `"Segoe UI", system-ui` for status, legend and buttons (bold, tracked uppercase micro-labels). No web fonts — the file stays dependency-free; fluid `clamp()` sizing throughout.
- **Interaction states:** *Normal* — raised cream tile with bevel highlights and a faint diamond ornament when empty. *Hover* — warmer tile gradient, 2px gold inset ring, lift `-2px`. *Focus* — 3px ink `:focus-visible` ring drawn inside the tile (`outline-offset: -5px`); buttons get an ink ring with offset. *Active* — tile presses down 1px; button presses into its hard bottom shadow. *Selected/occupied* — mark in terracotta/cobalt, `aria-disabled` (stays focusable, clicks ignored). *Disabled* — after game end all tiles are `aria-disabled`, hover is suppressed, the status band inverts to ink/cream with a gold inset, and winning four tiles fill gold with ink marks and a reduced-motion-safe glow.
- **Accessibility:** Turn band is `role="status"` + `aria-live="polite"`; the decorative diamond chip and ornaments are `aria-hidden`. Cells are keyboard-reachable native buttons in `role="grid"` / `role="row"` with coordinate labels ("Row 3, column 2, empty/X"). All text pairings clear 4.5:1 (marks clear 3:1 as large glyphs); the ink focus ring is high-contrast on cream tiles, on the gold button, and inside the dialog. Occupied cells use `aria-disabled` so focus is never dropped mid-move. The overlay is `role="dialog" aria-modal="true"`, moves focus to **Play again**, traps Tab, and Escape restarts. `prefers-reduced-motion` disables the win glow and transitions.
- **Responsive behavior:** Plaque is `max-width: 480px` with fluid page padding; arch radius and top padding scale with `clamp()` so the curve never covers content. The 4-column board uses flex rows with `aspect-ratio: 1/1` cells and `clamp()` mark size, so every tile stays square and tappable. At ≤400px border width, inner keyline offset, grout gaps, status/button padding and dialog padding shrink. Works down to 320px width.
- **Question for the team:** Does the arched plaque + gold keyline frame read as intentional cultural ornament at mobile size, or does it cost too much vertical space — would a plain rounded card keep the mosaic tile style while giving the 4×4 board more room?
