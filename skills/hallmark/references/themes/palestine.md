---
name: Palestine
slug: palestine
genre: editorial
paper: dark 17 60
display: geometric-sans Reem Kufi
accent: warm 26
posture: committed
keywords: palestine, palestinian, gaza, west bank, jerusalem, al-quds, ramallah, nablus, hebron, bethlehem, jaffa, tatreez, embroidery, olive oil, olive harvest, za'atar, keffiyeh, diaspora, solidarity, relief, fundraiser, cultural centre, levant, arabic, bilingual
material: black cotton cloth like a festive dress, warm ivory ink, Reem Kufi heads over IBM Plex Sans Arabic in both scripts, rules worked as a line of cross stitches, square corners, one madder red thread with olive green as its second
pictured: Bento Grid, Ledge hero
photo: warm con=4 sat=-6
---

# Palestine

The black cloth of a festive dress with red silk worked into it: a deep warm black ground, ivory type, and one madder red that arrives the way tatreez does, as a line of small crosses along a seam or a dense block where the chest panel would be, never as a wash. Reem Kufi sets the heads with the plain geometry of a carved Kufic line, and the body face carries Arabic and Latin at one size and weight, so a page is bilingual without a second system. It feels proud, handworked and warm. It is not a flag pasted across a hero, not a keffiyeh pattern as wallpaper, not a sepia page of ruins.

## Tokens

```css
:root {
  --color-paper: oklch(17% 0.012 60); --color-paper-2: oklch(21% 0.013 60); --color-paper-3: oklch(26% 0.014 60);
  --color-ink: oklch(95% 0.014 85); --color-ink-2: oklch(87% 0.016 82); --color-muted: oklch(74% 0.02 78);
  --color-rule: oklch(33% 0.014 60); --color-rule-2: oklch(27% 0.013 60);
  --color-accent: oklch(52% 0.19 26); --color-accent-hi: oklch(58% 0.2 27); --color-accent-ink: oklch(97% 0.012 85); --color-accent-soft: oklch(30% 0.07 26); --color-focus: oklch(76% 0.14 32);
  --color-olive: oklch(64% 0.1 122); --color-olive-deep: oklch(36% 0.06 122);
  --color-slot: oklch(36% 0.06 122);
  --font-display: "Reem Kufi", "IBM Plex Sans Arabic", ui-sans-serif, system-ui, sans-serif; --font-body: "IBM Plex Sans Arabic", ui-sans-serif, system-ui, sans-serif;
  --radius-card: 2px; --radius-inner: 2px; --radius-pill: 3px; --rule-hair: 1px; --stitch: 8px;
  --shadow-card: none;
  --tracking-display: -0.012em; --display-weight: 500;
}
```

Two colourways, stated in the stamp (`palestine: thobe`).

| Colourway | Ground, ink, thread |
| --- | --- |
| `thobe` (default) | the block above: black cloth, ivory ink, madder red with olive second |
| `linen` | paper `oklch(94% 0.018 82)`, paper-2 `oklch(90% 0.024 80)`, ink `oklch(19% 0.012 60)`, ink-2 `oklch(30% 0.012 60)`, muted `oklch(43% 0.016 62)`, rule `oklch(82% 0.024 80)`; the red and the olive keep their values, the olive deepened to `oklch(44% 0.08 122)` where it carries text |

## Type

- **Display:** Reem Kufi 500 for every head, `--tracking-display`, line-height 1.08, sentence case, one colour (the ink, or ivory on a red block). 600 only for a figure at statement size. Arabic heads take the same face with tracking 0 and line-height 1.3; never letter-space Arabic, it breaks the joins.
- **Body:** IBM Plex Sans Arabic 400 at 17px, line-height 1.6 (1.8 when the run is Arabic), `--color-ink-2`; the lead a step up in `--color-muted`.
- **Labels, captions, table heads, prices:** IBM Plex Sans Arabic 500 a step smaller, sentence case, untracked, `tabular-nums` on figures. Arabic-Indic or Western digits by the copy's language, never mixed in one row.
- **Direction:** a run in Arabic sets `dir="rtl"` and `lang="ar"` on its own element; the stitched rules and the red block mirror with it.

## Surfaces

- **The stitch:** the one texture. A rule worked as a row of small crosses in the red, `--stitch` apart, a CSS mask over a red fill, never an image. It runs under the nav, along one edge of a band, or above a list's first row; two stitched lines a screen at most. Plain hairlines in `--color-rule` do every other division.
- **Square:** corners at 2px everywhere; cross stitch has no curve. Flat: depth is a cloth step, `--color-paper-2` for a well and `--color-paper-3` for a deeper one; nothing casts a shadow.
- **Bands:** paper-2 bands, and one solid red block a page (accent ground, accent-ink text), set like the chest panel: an appeal or a form. An olive-deep band may stand in for it, never both.
- **Photographs:** people and the land in warm daylight: an olive harvest, a kitchen, a market, a stitched panel close up. Real and dignified; never rubble as decoration, never a face in grief used as a hook. Square, an inset hairline of ivory at 10%, captions beneath carrying the place and the year. Type sits on a photograph only over an ink scrim at its calmest edge.
- **The flag's four colours** are already the palette; the flag itself appears only where the copy names it, as a photograph or a small real mark, never redrawn as a stripe or a corner wedge.

## Range

- **A figure in Kufi:** one number at statement size in Reem Kufi 600 with a stitched rule under it and its source in one muted line.
- **Rows like a pattern book:** a list or a menu as ruled rows, the name in display, the Arabic beside it in the body face mirrored to the far edge, price or date at the end in tabular figures.
- **The red block:** an appeal or a form held on the solid red, ivory type, the inputs as darker red wells.
- **Two scripts as one line:** a line set as a specimen in Latin and Arabic, one above the other, the same face and weight, with a stitched rule between.

## Controls

- Primary: a square-cornered button in `--color-accent` under `--color-accent-ink`, 48px, hover to `--color-accent-hi`. Secondary: ivory hairline on the cloth, hover fills paper-2.
- Inputs are paper-2 wells with a `--color-rule` hairline, focus ring in `--color-focus`. Links in the ink, underlined in the red.
- The red sits on the primary, the stitch, the red block and the focus; the olive on a status, a map pin or a chart's second series.

## Motion

Slow: fades and short rises at `--dur-short` with `--ease-out`. A stitched rule may draw itself left to right (right to left in Arabic) once, as it enters. Nothing loops. Reduced motion: every stitch already complete.

## Voice

Warm and specific: the village, the season, the family name, what the money does. Testimony, not slogans.

## Do-nots

- Never the flag as a stripe, wedge or gradient behind type, and never a map silhouette as decoration.
- Never a keffiyeh or tatreez image as a background behind running text; the stitch is a rule, not a wallpaper.
- Never letter-spacing, italics or a synthetic bold on Arabic, and never Arabic set in a Latin-only fallback face.
- Never suffering as a stock image; every photograph is captioned with who, where and when.

## Build hint

```html
<link href="https://fonts.googleapis.com/css2?family=Reem+Kufi:wght@400;500;600&family=IBM+Plex+Sans+Arabic:wght@400;500&display=swap" rel="stylesheet">
```

```css
h1, h2, h3 { font-family: var(--font-display); font-weight: var(--display-weight); letter-spacing: var(--tracking-display); line-height: 1.08; }
:lang(ar) h1, :lang(ar) h2, :lang(ar) h3, [lang="ar"] { letter-spacing: 0; line-height: 1.3; }
.stitch { --x: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='8' height='8'%3E%3Cpath d='M1 1l6 6M7 1L1 7' stroke='%23000' stroke-width='1.6'/%3E%3C/svg%3E") 0 0 / var(--stitch) repeat-x; height: var(--stitch); background: var(--color-accent); -webkit-mask: var(--x); mask: var(--x); }
.btn { min-height: 48px; padding: 0 var(--space-lg); border: 0; border-radius: var(--radius-pill); background: var(--color-accent); color: var(--color-accent-ink); font: 500 var(--text-md)/1 var(--font-body); transition: background var(--dur-short) var(--ease-out); }
.btn:hover { background: var(--color-accent-hi); }
.btn--line { background: transparent; color: var(--color-ink); box-shadow: inset 0 0 0 var(--rule-hair) var(--color-ink); }
.block-red { background: var(--color-accent); color: var(--color-accent-ink); }
```
