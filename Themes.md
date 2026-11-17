# Themes

Press `T` to open the theme picker, or pick one under Settings → Display. There
are 51 built-in themes in 23 families (Catppuccin, Tokyo Night, Rosé Pine,
Gruvbox, Nord, Solarized, Nightfox, Kanagawa, GitHub and others, plus the retro
`vt100` and `vt52` and three original palettes), grouped by family in the
picker. `↑`/`↓` preview a theme across the whole app, `Enter` keeps it and saves
it, and `Esc` puts the previous one back. Press `/` and type to search: every
word must match the family, the variant, the theme's name, or `light` / `dark`
(`rose dawn`, `light`, `night`). Each row has a swatch of the theme's accent,
success, warning, error and tag colors, and a sample below the list shows how
selection, text, links, quotes and status colors look in the highlighted theme.

![TideMail theme picker with theme families, palette swatches and a preview sample](https://raw.githubusercontent.com/wiki/allisonhere/tidemail/images/themes.png)

*The theme picker groups variants by family and previews their colors across TideMail. The sample beneath the list shows text, links, quotes, status colors, and tags.*

Every theme paints a solid background, the same color the picker shows, even when
your terminal has background opacity set (kitty, Ghostty and others). To let that
opacity show through instead, turn on **Settings → Display → Transparent
background** (`transparent = true` under `[display]`). Only the theme background
becomes see-through; selected rows, overlays and other surfaces stay solid.

Alert colors are the same in every built-in theme: green for OK, yellow for
cautions and warnings, and red for failures. Status bar pills use a fixed fill and
text color pair for each on every theme. Plain alert text uses the brighter color
on dark themes and the deeper one on light themes; for that text, the retro
`vt100` and `vt52` themes and `match-omarchy` keep their own. The values are listed in
[themes.md](https://github.com/allisonhere/tidemail/blob/main/docs/themes.md#alert-colors).

Every built-in theme is checked against WCAG-style contrast minimums by
automated tests. The full list of themes and variants, with where each palette
comes from and its license, is in
[themes.md](https://github.com/allisonhere/tidemail/blob/main/docs/themes.md).
Saved theme names from earlier versions keep working.

`match-omarchy` is a special entry for [Omarchy](https://omarchy.org) users: it
follows your current Omarchy desktop theme, remapped and contrast-corrected so
TideMail stays readable whatever palette Omarchy is on. It reads the palette
from `omarchy-theme-color` (falling back to
`~/.local/state/omarchy/current/theme/colors.toml`), works for both light and
dark Omarchy themes, applies the palette to both styled UI and terminal-default
text at startup, and repaints within a couple of seconds when you switch your
desktop theme — no restart. If Omarchy isn't installed it falls back to
`catppuccin-mocha`.

---

[Source in TideMail at `5f0c5d2`](https://github.com/allisonhere/tidemail/blob/5f0c5d28154ee971300eec9aa5422e61ae0278ce/docs/guide.md)
