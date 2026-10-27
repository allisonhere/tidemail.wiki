# Themes

Press `T` to open the theme picker, or pick one under Settings → Display. There
are 52 built-in themes in 24 families (Catppuccin, Tokyo Night, Rosé Pine,
Gruvbox, Nord, Solarized, Nightfox, Kanagawa, GitHub and others, plus the retro
`vt100` and `vt52` and three original palettes), grouped by family in the
picker. `↑`/`↓` preview a theme across the whole app, `Enter` keeps it and saves
it, and `Esc` puts the previous one back. Press `/` and type to search: every
word must match the family, the variant, the theme's name, or `light` / `dark`
(`rose dawn`, `light`, `night`). Each row has a swatch of the theme's accent,
success, warning, error and tag colors, and a sample below the list shows how
selection, text, links, quotes and status colors look in the highlighted theme.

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

[Source in TideMail at `1f049cb`](https://github.com/allisonhere/tidemail/blob/1f049cb08938743ddf1148df554d2065fc5c84c7/docs/guide.md)
