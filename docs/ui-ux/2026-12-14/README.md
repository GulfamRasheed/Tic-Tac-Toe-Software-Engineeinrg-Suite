# UI/UX Prototypes — 2026-12-14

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

Neither of the two styles below repeats anything already used, and the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Bauhaus geometric modernist (primary color blocks, sharp shapes, structured grid) | 3×3 |
| `prototype-02.html` | Y2K chrome (glossy metallic gradient, bubble pills, sparkle motifs) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Bauhaus (3×3)

- **Layout choices:** A poster-like white card with a 4px black frame, a full-bleed black header band (title + yellow style tag), and a red/blue/yellow tri-color rule strip beneath it. Below that: a bordered turn bar with a square color chip, a compact X/O legend, the 3×3 board as separated bordered tiles (10px gutters of page color), a two-button action row (New game + Clear focus), and an uppercase footnote. Win/draw feedback is a flat bordered dialog card with a tri-color top strip, centered over the board only. Fixed flat shapes (red circle, blue rotated square, yellow triangle) frame the page without competing with the board.
- **Color palette:** Page `#f7f5ef`, surface `#ffffff`, ink `#111111` for all borders/type; Bauhaus primaries — red `#e63329` (deco circle, accent) with `#d7263d` for text-bearing red surfaces (white on it ≈ 4.96:1), blue `#0057b8` (marks, chip), yellow `#ffd400` (tag, hover, win fill); player hover tints `#fdeae7` (X) / `#e7eefc` (O); muted `#5c5a54`.
- **Typography:** Geometric sans stack (`Century Gothic, Futura, Avenir Next, Avenir, Segoe UI, system-ui`). Heavy uppercase with wide letter-spacing on headings, status, buttons and footnote; 700-weight marks sized with `clamp(2rem, 13vw, 3.1rem)`. No web fonts — the file stays dependency-free.
- **Interaction states:** *Normal* — white tile, 3px black border, default cursor. *Hover* — tile lifts `-3px` and fills with the **current player's tint** (red for X's turn, blue for O's turn) as a move preview. *Focus* — 4px black `:focus-visible` ring with 2px offset. *Active* — press `scale(.96)`. *Selected/occupied* — mark rendered in red/blue, cell disabled, further clicks ignored. *Disabled* — after game end all cells lock, empty tiles drop to 45% opacity; buttons drop to 45% with `not-allowed` cursor; winning three tiles fill yellow with black marks and a gentle scale pulse.
- **Accessibility:** Turn bar is `role="status"` + `aria-live="polite"` and switches to a "Result" reading on game end; a sr-only live region also announces the final result and new games. Cells are native `<button>`s in a `role="grid"` with coordinate labels ("Row 2, column 3, empty/X"). Black-on-white, white-on-ink, white-on-`#d7263d`, white-on-`#0057b8` and black-on-yellow all exceed 4.5:1; large marks clear 3:1 comfortably. Focus is visible on every control; the overlay is `role="dialog" aria-modal="true"`, moves focus to **New game**, and Escape restarts. `prefers-reduced-motion` disables the win pulse and transitions. Decorative shapes are `aria-hidden` with `pointer-events: none`.
- **Responsive behavior:** Card is `max-width: 460px` with 16px page padding; the board uses `aspect-ratio: 1/1` with `clamp()` type so tiles stay square. At ≤420px the blue square and yellow triangle decorations hide and the circle shrinks; at ≤380px shell padding, grid gap, cell border width, status/button padding and mark size all step down. Works down to ~320px width.
- **Question for the team:** Should the winning line be highlighted with the current yellow fill, or would a single thick black "strike-through" bar across the three tiles read more clearly as a completed line (and feel more authentically Bauhaus)?

---

## prototype-02.html — Y2K chrome (4×4 variation)

- **Layout choices:** Centered glossy panel (28px radius, white border, soft violet drop shadow) on a shimmering lavender-pink-silver gradient page with twinkling starburst sparkles. Top row pairs a chrome-gradient italic title with a glossy pink pill tag; below: a rounded-glass turn pill with a bubble-letter player chip, a legend line stating four-in-a-row, the 4×4 board of plastic-gloss tiles, a pill-button action row (New game + Clear focus), and a dashed-rule footnote. Win/draw feedback is a rounded dialog with a magenta gradient header over the board. Uses **four-in-a-row** win logic as the size variation.
- **Color palette:** Page gradient `#e9e7f8 → #f6eaf6 → #e3f3fb` with a diagonal white sheen; panel `#ffffff → #f4f5fd`; ink `#1c1b2e`, muted `#5d5b7a`, chrome line `#c9cdea`; X hot pink `#e01888` (white text on its gradient ≈ 4.5–4.9:1), O blue `#2438c9`; tile pastels `#ffe3f1` / `#e6ebff`; win highlight lime `#b7f000` (marks on lime ≥ 3.3:1 as large glyphs); focus `#1414c8`.
- **Typography:** `Segoe UI, system-ui, -apple-system` for UI text; the title uses a heavy italic 900 weight with a silver `background-clip: text` chrome gradient plus a pink `drop-shadow` (solid `#5b6185` fallback via `@supports` for browsers without text clipping). Bold uppercase pill labels and a 900-weight mark sized `clamp(1.4rem, 9vw, 2.3rem)` keep the bubbly early-2000s tone without web fonts.
- **Interaction states:** *Normal* — plastic tile: light gradient, inset white top highlight, soft drop shadow, 16px radius. *Hover* — tile lifts `-4px` with a player-colored glow ring (pink for X's turn, blue for O's turn) and pastel tint. *Focus* — 3px deep-blue `:focus-visible` ring with 3px offset (sits in the gap, so it stays visible over hover tints). *Active* — press `translateY(-1px) scale(.96)`. *Selected/occupied* — tile takes a pink/blue pastel gradient, mark in pink/blue with a glossy white text-shadow, cell disabled, clicks ignored. *Disabled* — after game end empty tiles dim to 50% and lock; buttons dim to 45%; winning four tiles fill lime with a black ring and a scale pulse. Buttons lift `-3px` on hover; the chrome secondary button lifts with a deeper violet shadow.
- **Accessibility:** Turn pill is `role="status"` + `aria-live="polite"` and flips to a "Result" reading on game end; a sr-only live region announces the result and new games. Cells are keyboard-reachable native buttons in a `role="grid"` with coordinate labels ("Row 3, column 2, empty"). White on the pink gradient, dark ink on chrome/white, and pink/blue marks on pale tile fills all meet or clear their required ratios (body ≥ 4.5:1, large marks ≥ 3:1); the blue focus ring is high-contrast on every light surface. The overlay is `aria-modal="true"` with focus management (lands on **Play again**, Escape restarts). Decorative sparkles are `aria-hidden` with `pointer-events: none`. `prefers-reduced-motion` disables the twinkle and win pulse.
- **Responsive behavior:** Panel is `max-width: 480px` with 16px page padding; the 4-column board uses `aspect-ratio: 1/1` cells with `clamp()` mark sizing so each square stays tappable. At ≤420px two sparkles hide; at ≤380px panel padding/radius, grid gap, tile radius, status pill, chip size and button padding shrink. Usable at 320px width.
- **Question for the team:** The chrome title intentionally has light metallic bands that dip toward 3:1 contrast — is that acceptable for a decorative display heading, or should it switch to a solid high-contrast fill with the chrome treatment reserved for non-text decoration?
