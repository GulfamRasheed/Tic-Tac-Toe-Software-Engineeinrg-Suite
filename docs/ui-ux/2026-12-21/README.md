# UI/UX Prototypes — 2026-12-21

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
| `2026-12-18` | `prototype-01` — comic book pop art (halftone, speech bubble, 3×3); `prototype-02` — Moroccan tile mosaic (arched plaque, jewel tones, 4×4) |

Neither of the two styles below repeats anything already used, and the two new styles are mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Blueprint / technical engineering drawing (cyanotype grid, line-work marks, title block, rubber-stamp result) | 3×3 |
| `prototype-02.html` | Origami paper fold (two-tone paper facets, folded corners, hard paper shadows) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Blueprint / technical drawing (3×3)

- **Layout choices:** A single "drawing sheet" card centered on a cyanotype grid page, framed by a double keyline with corner registration ticks. Top-to-bottom: a header pairing the tracked title with a dashed "Drawing no. TTT-001 · Rev A" tag and a bordered mode chip; a NOTE-style turn bar (status tag + text + player letter chip); the 3×3 board drawn as a bordered drafting panel with crosshair marks on empty cells; a legend row; a Restart + keyboard-hint action row; and a classic engineering **title block** (Drawn / Date / Scale / Sheet / Title / Status) as the footer. Win/draw feedback is a rotated rubber-stamp dialog over the board only.
- **Color palette:** Blueprint blue page `#0b2c4d` with two-tier cyan grid lines (`rgba(127,216,247,.16/.07)`); sheet `rgba(9,38,68,.86)` with cyan keylines `#7fd8f7`; ink `#e9f6ff`, dim `#a9cde6`; X amber `#ffb454`, O cyan `#7ef0ff`; focus/warning yellow `#ffe066`; win cells amber tint `#ffd45e`; stamp red-orange `#ff6b57` (≈ 5:1 on the stamp plate); button ink `#062038` on cyan.
- **Typography:** Monospace stack (`ui-monospace, Cascadia Mono, Consolas, SF Mono, Menlo, Courier New`) throughout — uppercase with wide letter-spacing (`.14em–.3em`) on headings, status, tags and buttons reinforces the drafting-document tone. Marks are CSS line-work (rotated bars + ring), not glyphs; all sizes use `clamp()`.
- **Interaction states:** *Normal* — dark inset cell with a cyan hairline border and a faint drafting crosshair. *Hover* — cell fills with a cyan wash, border brightens, and a 30%-opacity ghost of the **current player's mark** previews the move (crosshair hides). *Focus* — 3px yellow `:focus-visible` ring with 2px offset; ghost preview also appears for keyboard users. *Selected/occupied* — cell takes a light cyan tint, crosshair and ghost disappear, mark rendered as amber/cyan line-work, cell set `aria-disabled` so focus is never dropped. *Disabled* — after game end every cell is `aria-disabled` with default cursor and hover suppressed (crosshairs hidden to read as "locked"); the NOTE bar switches to a gold result state; winning three cells get an amber fill with a reduced-motion-safe blink; the stamp's **New game** button keeps full hover/active states.
- **Accessibility:** NOTE bar is `role="status"` + `aria-live="polite"` and announces every turn change and the final result. Cells are native `<button>`s in `role="grid"` / `role="row"` with coordinate labels ("Row 2, column 3, empty/X"); decorative crosshair, ghost and mark spans are `aria-hidden`. Amber `#ffb454` and cyan `#7ef0ff` on the blue sheet exceed 4.5:1 (marks are large line-work ≥ 3:1); ink on sheet ≈ 12:1; `#062038` on the cyan button ≈ 10:1; yellow focus ring is high-contrast on every dark surface. The stamp is `role="dialog" aria-modal="true"`, moves focus to **New game**, traps Tab, and Escape restarts with focus landing on the first cell. `prefers-reduced-motion` disables the win blink and all transitions. The decorative title block is `aria-hidden` (pure visual flavor; the same info is in the page copy).
- **Responsive behavior:** Sheet is `max-width: 470px` with fluid page padding; board cells use `aspect-ratio: 1/1` with a 56px floor and `clamp()` type, so the board stays square at any width. At ≤400px the corner ticks hide, outline offset tightens, grid gaps drop to 5px, the NOTE bar shrinks, the title block reflows to 2 columns, and the keyboard hint centers on its own line. Works down to 320px width.
- **Question for the team:** Is the ghost-of-your-mark hover preview a helpful move affordance, or does it add visual noise to an otherwise quiet drafting grid — and should it also appear for keyboard focus, as it does now?

---

## prototype-02.html — Origami paper fold (4×4 variation)

- **Layout choices:** A single ivory "paper sheet" card (with a folded top-right corner) floating on a deep slate page decorated with three static folded-paper shapes. Top-to-bottom: a paper-fold tag chip, title, and one-line lede; a turn strip pairing a 45°-rotated diamond player chip with a two-line status (label + value); the 4×4 board of two-tone folded facets separated by fold lines; a legend row; a **New game** button + keyboard hint; and a dashed-rule footnote. The board uses **four-in-a-row** win logic as the size variation. Win/draw feedback is a slightly rotated paper note (with its own folded corner) on a slate scrim over the card.
- **Color palette:** Page slate `#22304a → #1a2438` gradient with facet decorations `#3a4a6b/#2e3c59`; paper `#f4eee2`; fold facets `#faf6ee` / `#e7ddcc` (hover `#efe6d6`) with fold line `rgba(43,52,74,.16)`; ink `#2b3346`, dim `#5d6579`; X vermillion `#c2453a` (≈ 5:1 on paper), O teal `#1f7a6e` (≈ 5.2:1); gold result tint `#d9a441` / `#f6e9c8`; focus ring ink `#2b3346`.
- **Typography:** Humanist stack (`Optima, Gill Sans, Gill Sans MT, Candara, Segoe UI, system-ui`) — deliberately soft and craft-like, no web fonts. Title at `clamp(1.6rem, 7vw, 2.2rem)` 700 weight; bold uppercase micro-labels (tag, status label, legend, buttons, footnote) at 0.6–0.78rem with `.12em–.3em` tracking; marks are heavy 800-weight **X/O letters** with a 2px paper-drop text-shadow, sized `clamp(1.25rem, 6.5vw, 2rem)`.
- **Interaction states:** *Normal* — folded paper tile: light facet top-left, darker facet bottom-right, hairline fold line, soft drop shadow. *Hover* — the dark facet lightens, the tile lifts `-3px` with a ~0.5° tilt (an unfolding feel) and a deeper shadow, plus a 30%-opacity ghost of the current player's letter. *Focus* — 3px ink `:focus-visible` ring with 2px offset (high contrast on the ivory tile) and the same ghost preview. *Active* — tile presses to `scale(.97)` with the shadow collapsing. *Selected/occupied* — tile keeps its facets, mark rendered in vermillion/teal with paper drop shadow, cell set `aria-disabled` (stays focusable, clicks ignored). *Disabled* — after game end all cells are `aria-disabled`, hover lift and ghost are suppressed; the status strip flips to a gold "Result" state; winning four tiles become gold-foil facets with a gold shadow; buttons keep full hover/active press behavior.
- **Accessibility:** Status strip is `role="status"` + `aria-live="polite"` with a visible label ("Current turn" → "Result") and value; the diamond chip and ambient paper shapes are `aria-hidden` / `pointer-events: none`. Cells are keyboard-reachable native `<button>`s in `role="grid"` / `role="row"` with coordinate labels ("Row 3, column 2, empty/X"). Ink on ivory ≈ 12:1; vermillion and teal on paper ≈ 5:1 (marks are large 800-weight glyphs ≥ 3:1); white on the chip colors ≈ 5:1; the ink focus ring is high-contrast on every paper surface. The dialog is `role="dialog" aria-modal="true"`, moves focus to **Play again**, traps Tab, and Escape restarts with focus landing on the first cell. `prefers-reduced-motion` disables lift/press transitions.
- **Responsive behavior:** Card is `max-width: 480px` with fluid page padding; 4-column board uses `aspect-ratio: 1/1` cells with `clamp()` mark size so every tile stays square and tappable. At ≤420px the diamond decoration hides; at ≤400px card padding and radius shrink, the folded corner tightens, grid gaps drop to 6px, the status chip shrinks to 28px, the lede loses its right padding, and the hint centers on its own line. Works down to 320px width.
- **Question for the team:** Does the 45°-rotated diamond turn chip plus two-line status read clearly as "whose turn is it" at a glance, or should the strip collapse to a single stronger line (e.g. a large "X TO MOVE") to compete less with the board?
