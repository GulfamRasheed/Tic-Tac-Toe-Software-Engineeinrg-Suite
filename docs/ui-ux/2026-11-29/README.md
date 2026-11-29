# UI/UX Prototypes — 2026-11-29

**Author:** Gulfam Rasheed, UI/UX Designer
**Status:** Ready for team review

## Prior style survey

Dated folders existing under `docs/ui-ux/` before today:

| Folder | Prototype styles used |
|---|---|
| `2026-11-25` | `prototype-01` — glassmorphism (frosted glass, dark gradient, 3×3); `prototype-02` — retro pixel / arcade (chunky ink borders, 4×4) |

Neither of the two styles below repeats anything from `2026-11-25`; the two new styles are also mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Material Design (elevation, contained/outlined buttons, ripples) | 3×3 |
| `prototype-02.html` | Pastel cute (soft rounded shapes, bubbly motion) | 4×4 variation |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Material Design (3×3)

- **Layout choices:** Full-width top app bar (`Tic-Tac-Toe` + subtitle) sits above a single elevated white card, matching a Material "detail screen" pattern. Inside the card, top-to-bottom: a pill-shaped turn indicator with a circular avatar chip, the 3×3 grid inside a tinted board container, an outlined **Restart** button centered in an actions row, and a small X/O legend. The win/draw result is a modal dialog on a scrim covering the whole card, so it reads as a true system dialog.
- **Color palette:** Primary indigo `#3f51b5` (app bar, X marks, contained buttons), primary dark `#303f9f` (hover), secondary teal `#00897b` (O marks, win highlight), surface `#ffffff`, background `#f1f2f7`, ink `#1c1b1f`, outline `#c8c9d6`, error `#b3261e`, focus blue `#1a73e8`. Turn chip tint swaps between `#eceefb` (X) and `#e2f2ef` (O).
- **Typography:** `Roboto, "Segoe UI", system-ui` — Roboto with safe fallbacks so the file stays dependency-free. App bar 500 weight, uppercase 0.78rem labels with wide tracking for the turn label and buttons, 800-weight marks sized with `clamp(1.8rem, 9vw, 2.6rem)`.
- **Interaction states:** *Normal* — white outlined cell with 1dp elevation. *Hover* — `#f3f4ff` tint, 2dp shadow, `translateY(-2px)`. *Focus* — 3px `#1a73e8` `:focus-visible` ring with 2px offset. *Active/pressed* — scale `.98` plus a radial ripple that takes the current player's tint (indigo for X, teal for O). *Selected* — mark rendered in player color, button disabled per cell, click ignored. *Disabled* — all cells locked after game over, Restart dims to 50% opacity; winning four cells get a pulsing ring, dialog buttons keep hover/active states.
- **Accessibility:** `role="status"` + `aria-live="polite"` announces every turn change and the final result; cells are native `<button>`s in a `role="grid"` with labels like "Row 2, column 3, empty/X"; the result dialog uses `role="dialog" aria-modal="true"` and receives focus on its **New game** button, with focus also returning to the first cell after a restart (Escape or a scrim click also restarts). Indigo/teal on white and white-on-indigo are ≥ 4.5:1; marks are large bold glyphs (≥3:1 required). `prefers-reduced-motion` disables ripple, pulse and pop animations.
- **Responsive behavior:** App bar spans the viewport; card is `max-width: 420px` with 16px page margins, cells are `aspect-ratio: 1/1` with `clamp()` type. Under 380px the card padding, grid gap, turn chip and button padding shrink. Usable down to 320px width.
- **Question for the team:** Is the full-card modal dialog the right weight for announcing a win, or would a lighter inline snackbar-style message above the board feel less disruptive?

---

## prototype-02.html — Pastel cute (4×4 variation)

- **Layout choices:** Centered column: playful title, then a rounded card with a dashed "turn pill" (two player pips, the active one scales up and tints), the 4×4 board, a chunky **New game** button, and a text legend. The board uses **four-in-a-row** win logic as the size variation. Win/draw feedback is a floating rounded dialog on a soft scrim over the card.
- **Color palette:** Cream background `#fff8f4` with large blurred blush `#ffc9db` and mint `#bff0e2` blobs; white cards; ink `#3b2f4a`, soft ink `#7a6f8a`; X pink `#d13c62` on `#ffe1ea`; O teal `#177f74` on `#d8f5ef`; lavender action `#8f7bf0`; butter-yellow badge `#ffd97d`; focus violet `#6b4ff0`.
- **Typography:** Rounded system stack (`ui-rounded, "SF Pro Rounded", "Segoe UI", system-ui`) for a friendly tone — no web fonts. 800-weight rounded headings with `clamp(1.7rem, 7vw, 2.3rem)` title, 700-weight status text, uppercase micro-labels (hint, badge) at 0.72–0.74rem with letter-spacing. Marks render as ✕ / ◯ glyphs at `clamp(1.4rem, 7vw, 2rem)`.
- **Interaction states:** *Normal* — white rounded cell with a 2px pastel border and 3px bottom "stick" shadow. *Hover* — lifts 4px and scales 1.04 with a deeper violet-tinted shadow. *Focus* — 3px violet `:focus-visible` ring with offset. *Active* — compresses to `.97`; the primary button physically presses down 3px. *Selected* — cell tints pink or mint with a matching mark and a one-shot pop animation; occupied cells ignore further clicks. *Disabled* — all cells locked after game over (cursors default), buttons drop to 50% opacity; winning four cells bounce in a loop with a lavender halo.
- **Accessibility:** Turn text (`Player X's turn`) plus `role="status"` / `aria-live="polite"` live region for turn and result announcements; the decorative pips are `aria-hidden`. Cells are keyboard-reachable native buttons with coordinate labels ("Row 3, column 2, empty"). Ink on white and the pink/teal marks on white are ≥ 4.5:1 (marks are also large-bold, ≥3:1 by WCAG). Violet focus ring is high-contrast on every control; the result dialog receives focus on **Play again**, and Escape/scrim click restarts. `prefers-reduced-motion` turns off bounce, pop and float animations.
- **Responsive behavior:** Shell maxes at 460px with 16px padding; 4-column grid with `aspect-ratio` cells and fluid `clamp()` type, so cells stay square at any width. At ≤380px the card padding, grid gap, cell radius and pip sizes shrink and the "4 in a row" hint hides. Works at 320px width.
- **Question for the team:** Does the 4×4 board with four-in-a-row feel like a fun variation worth keeping, or should this pastel style be re-run on standard 3×3 so style alone can be compared against the other prototypes?
