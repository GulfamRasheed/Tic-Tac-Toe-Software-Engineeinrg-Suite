# UI/UX Prototypes — 2026-12-22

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
| `2026-12-07` | `prototype-01` — Memphis (bold geometry, confetti, 3×3); `prototype-02` — neumorphism / soft UI (extruded monochrome shadows, 4×4) |
| `2026-12-11` | `prototype-01` — hand-drawn sketchbook (wobbly ink, sticky notes, 3×3); `prototype-02` — retrowave sunset (sunset gradient, neon glow, 4×4) |
| `2026-12-14` | `prototype-01` — Bauhaus geometric modernist (primary color blocks, 3×3); `prototype-02` — Y2K chrome (glossy metallic gradient, 4×4) |
| `2026-12-18` | `prototype-01` — comic book pop art (halftone, speech bubble, 3×3); `prototype-02` — Moroccan tile mosaic (arched plaque, jewel tones, 4×4) |
| `2026-12-21` | `prototype-01` — blueprint / technical drawing (cyanotype grid, title block, 3×3); `prototype-02` — origami paper fold (folded facets, 4×4) |

Neither of the two styles below repeats anything already used, and the two new styles are mutually distinct:

| Prototype | Style | Board |
|---|---|---|
| `prototype-01.html` | Duotone risograph print (two-ink overprint, misregistration offsets, paper grain, crop marks) | 3×3 |
| `prototype-02.html` | Isometric voxel blocks (extruded cubes, ink outlines, baseplate dot grid) | 4×4 variation (four-in-a-row) |

Both files are self-contained single-file HTML with inline CSS and JS, no external dependencies, no images.

---

## prototype-01.html — Duotone risograph print (3×3)

- **Layout choices:** A single "print sheet" card floating on speckled paper, framed by four blue/pink registration (crop) marks just outside its corners. Top-to-bottom: a header pairing a dashed job-ticket tag with a two-ink title and an inverted "2 inks" mode chip; a bordered turn bar (label + value + square ink chip); the 3×3 board as an inked grid panel where empty cells show a faint printer's dot; a monospace legend; an actions row (**Restart** + keyboard hint); and a dashed-rule footer pairing the prototype footnote with a four-swatch printer's ink strip. Win/draw feedback is a slightly rotated "press proof" card on an ink scrim over the board area only, so the turn bar stays visible.
- **Color palette:** Paper `#f7f2e5` speckled with three low-opacity ink dots; sheet `#fdfaf1`; ink `#17140f` for all borders, type and focus; muted `#6d6558` for labels; riso blue `#2740c8` (X marks, title, primary button) ≈ 6.9:1 on sheet, white on it ≈ 7.9:1; fluoro pink `#ff4fa3` for offset shadows with text-safe pink `#d61f74` for O marks (≈ 4.2:1 on sheet, white on it ≈ 4.8:1); overprint purple `#6a2fb0` (win cells, result state) with paper text ≈ 8:1; disabled paper `#d9d2c2` with `#57503f` text ≈ 5.4:1.
- **Typography:** Display stack `"Arial Black", "Helvetica Neue", Arial` at 900 weight, uppercase, with a 3px pink misregistration `text-shadow` on the title and result headline — the signature two-ink offset. UI text uses `"Helvetica Neue", Helvetica, Arial`; every micro-label (tag, turn label, legend, buttons, footnote) is monospace uppercase with 0.1–0.28em tracking for a print job-ticket tone. Marks are 900-weight glyphs at `clamp(1.4rem, 8vw, 2.2rem)` with a 2px offset in the *other* ink (blue X over pink, pink O over blue).
- **Interaction states:** *Normal* — paper cell, 2.5px ink border, faint dot marker, default cursor. *Hover (empty)* — cell fills with the **current player's** blue/pink tint as a move preview, shifts 2px up-left (misregistration) and drops a 4px colored offset shadow. *Focus* — 3px ink ring drawn inside the cell (`outline-offset: -7px`) plus the same turn tint, so keyboard users get the preview too. *Active* — presses flat (shift returns to 0, shadow removed). *Selected/occupied* — tinted cell with the dual-ink mark, `aria-disabled`, further clicks ignored. *Disabled* — after game end every cell is `aria-disabled` with hover suppressed; the **Restart** button is genuinely `disabled` (gray paper fill, reduced shadow) while the result dialog is open and re-enables on reset; winning three cells fill overprint purple with paper-colored marks and a reduced-motion-safe pulse.
- **Accessibility:** Turn bar is `role="status"` + `aria-live="polite"` and switches to a result reading on game end. Cells are native `<button>`s in `role="grid"` / `role="row"` with coordinate labels ("Row 2, column 3, empty/X"). Ink-on-sheet ≈ 15:1, blue/pink marks on their tints are large 900-weight glyphs (≥ 3:1), white-on-ink and paper-on-overprint exceed 4.5:1; the ink focus ring is high-contrast on paper, on both tints and inside the dialog. The result card is `role="dialog" aria-modal="true"`, moves focus to **New game**, traps Tab, and Escape restarts with focus landing on the first cell. Registration marks, ink strip and cell dots are decorative (`aria-hidden` / pure CSS). `prefers-reduced-motion` disables the win pulse and all transitions.
- **Responsive behavior:** Sheet is `max-width: 460px` with fluid padding; the board uses `aspect-ratio: 1/1` cells and `clamp()` type, so cells stay square at any width. At ≤430px the registration marks hide; at ≤400px sheet padding, grid gap (to 6px), turn-bar padding and result padding shrink, and the hint/legend/footnote center on their own lines. Works down to 320px width.
- **Question for the team:** Is the misregistration offset (pink shadow behind the blue title and marks) legible enough at mobile size, or should the offset be reduced below ~400px so the type stays crisp while only the board keeps the print effect?

---

## prototype-02.html — Isometric voxel blocks (4×4 variation)

- **Layout choices:** All content sits on a "giant block" card — a white sheet whose own shadow is a three-layer extrusion ending in a hard ink outline — over a baseplate dot-grid page. Top-to-bottom: header with a hard-shadow pill tag, an extruded three-layer title, and a gold "4 in a row" pill; a turn bar with a mini 3D block chip; the 4×4 board recessed into a light-blue tray where **every cell is an extruded cube** (layered `box-shadow` slabs + ink outline); a legend of mini block swatches; a **New game** block button + keyboard hint; and a mono footnote. The board uses **four-in-a-row** win logic as the size variation. Win/draw feedback is a white dialog card with an 8px ink extrusion on a navy scrim over the tray.
- **Color palette:** Page `#e7ecfa → #f4f7ff` gradient with a 22px `rgba(26,31,61,.08)` dot grid (baseplate); sheet `#ffffff`, tray `#dfe7fb`; ink `#1a1f3d` / deep `#0b0e22` for outlines and extrusions; muted `#5b6285`; X red `#e8402f` (side `#a82519`, hover tint `#ffdbd5`, white mark ≈ 4.0:1); O blue `#2563eb` (side `#1743b8`, tint `#d8e6ff`, white mark ≈ 5.1:1); empty ice `#eef1fb` on side `#b9c3e4`; win gold `#ffd23f` / side `#d99a00` with ink marks ≈ 11:1; focus ink ring; disabled `#dfe3f4` with `#5b6285` text ≈ 4.6:1.
- **Typography:** `Verdana, "Segoe UI", Geneva, Tahoma` — chunky and block-friendly, no web fonts. Title is 700-weight uppercase with a three-layer diagonal extrusion (`#ffffff` → periwinkle `#9fb0e8` → translucent ink) that echoes the block shadows. Micro-labels (tag, mode, turn label, legend, buttons, footnote) are monospace uppercase with wide tracking. Marks are 700-weight X/O letters embossed with `text-shadow: 0 2px 0 rgba(11,14,34,.45)`, sized `clamp(1.25rem, 7vw, 2rem)`.
- **Interaction states:** *Normal* — ice cube: light top face, 4-layer extrusion, 2px ink outline. *Hover (empty)* — the block **lifts** (`translate(-1px,-3px)`) while its extrusion deepens 6px → 9px and the top face tints to the current player's color as a move preview. *Focus* — 3px ink ring drawn inside the top face (`outline-offset: -7px`), ≥ 3:1 against every face color, plus the same tint preview. *Active* — the block presses down (depth collapses to 2px). *Selected/occupied* — solid red/blue cube with a white embossed mark, `aria-disabled`, clicks ignored. *Disabled* — cells lock after game end (hover lift suppressed); the **New game** button is `disabled` while the dialog is open (gray face, 2px stub extrusion, `not-allowed` cursor) and re-enables on reset; winning four blocks turn gold with navy marks and hop in a loop.
- **Accessibility:** Turn bar is `role="status"` + `aria-live="polite"`; the mini chip is decorative (`aria-hidden`). Cells are keyboard-reachable native `<button>`s in `role="grid"` / `role="row"` with coordinate labels ("Row 3, column 2, empty/X"). White on the red/blue faces is 4.0–5.1:1 (large 700-weight marks), ink on gold ≈ 11:1, disabled text ≥ 4.6:1; the ink focus ring clears 3:1 on ice, red, blue and gold faces. The dialog is `role="dialog" aria-modal="true"`, moves focus to **Play again**, traps Tab, and Escape restarts with focus landing on the first block. Legend swatches are `aria-hidden`. `prefers-reduced-motion` disables the hop and all transitions.
- **Responsive behavior:** Sheet is `max-width: 480px` with fluid padding; the 4-column board uses `aspect-ratio: 1/1` cells (≥ 48px) with `clamp()` gaps so every cube stays square and tappable. At ≤430px the sheet's full three-layer shadow flattens to two layers; at ≤400px extrusion depth drops 6px → 4px, tray padding, grid gap (8px), turn-bar padding and result padding shrink, and the hint centers on its own line. Works down to 320px width.
- **Question for the team:** Is the full 6px cube extrusion worth the screen space it costs on a 4×4 board at 320px, or should depth flatten further on small phones (≈3px) so the grid gets the room instead?
